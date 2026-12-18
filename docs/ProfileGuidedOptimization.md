# Profile-Guided Optimization

Every run of the `swift-toolchain.yml` workflow builds the Stage2 compilers twice:

| The compilers | are | and go into |
|---|---|---|
| which are released | optimized with a profile, when the `PGO_PROFILE_URI` variable names one | the installers of the run, as before |
| which record that profile | instrumented: they record a profile when they run | installers of their own, the `Windows-<arch>-installer-offline-instrumented-<version>` artifacts of the run, which are never released |

"Compilers" is everything the `stage2-compiler` job builds, in both variants (Asserts and
NoAsserts): clang, lld, the Swift frontend with its Swift modules and swift-syntax libraries, the
LLVM DLL, LLDB and the LLVM tools. The SDKs and the developer tools (including the Swift driver)
are built once, with the Stage1 compilers, and both kinds of installer hold them.

The instrumented compilers are built without debug information and without what a recording
never runs. Of the tools of LLVM, clang and lld, a recording runs only clang, lld, llvm-ar and
llvm-rc, so the instrumented build leaves out the other tools, clang-tools-extra, LLDB,
sourcekitd, libclang, libIndexStore, LTO, the Swift remote mirror and the Swift tools which no
package holds. Their installers take LLDB, clangd and sourcekitd with the released debugging and
IDE tools, which a recording does not run either, and their build and developer tools packages
take the rest from the released compilers. The
installers hold no Android SDK. The instrumented compilers are built and packaged by jobs of
their own (`stage2-compiler-instrumented`, `package_build_tools_instrumented`,
`package_developer_tools_instrumented` and `installer_instrumented`), which nothing released
needs. The first three run the steps of the jobs for the released compilers;
`installer_instrumented` has steps of its own, which build only the offline installer, with
no provenance attestation and no upload for release. They are allowed to fail
(`continue-on-error`): a failure there does not fail the run, the release does not wait for them,
and the next profile is recorded with the instrumented compilers of a later run.

## Building with a profile

When the `PGO_PROFILE_URI` variable is set, each `stage2-compiler` job which builds compilers for
release downloads a profile from S3 and compiles their C, C++ and Swift code with it
(`-fprofile-use=`, `-ir-profile-use=`). Without the variable they are built without a profile.
The variables are:

- `PGO_PROFILE_URI`: the location of the profile, as an `s3://<bucket>/<key>` URI. A job replaces
  three placeholders in it:
  - `{version}` with the `swift_version` input: `0.0.0` for `main`, a version such as `6.5.0` for
    a release branch;
  - `{variant}` with the variant of its compilers (`Asserts` or `NoAsserts`);
  - `{arch}` with the architecture they run on (`amd64` or `arm64`).

  `s3://<bucket>/{version}/{variant}-{arch}.profdata` thus names a profile for each version,
  variant and host architecture. Any of the three can be left out. The steps below make one
  profile for each variant, which serves both host architectures:
  `s3://<bucket>/{version}/{variant}.profdata`. A URI without placeholders names one profile for
  every job.
- `PGO_AWS_ARN`: the ARN of an AWS role which may list the bucket and read the profile
  (`s3:ListBucket`, `s3:GetObject`). The job assumes it with the workflow's OIDC token, as other
  jobs do the sccache role, so no AWS key is stored anywhere. The role has to trust the
  repository's GitHub OIDC subject, and a workflow which calls `swift-toolchain.yml` has to grant
  `id-token: write`. Reading is all the workflow does, so the role should be allowed nothing else.
- `PGO_AWS_REGION`: the region of the bucket.

The job logs the URI, the size and the SHA-256 of the profile it used. If there is no file at the
URI, it says so in a warning and builds its compilers without a profile. That is how the first
runs of a new version go, until a profile has been recorded with its instrumented compilers.

A profile ages as the compilers' sources change. A function whose control flow is not what it was
when the profile was recorded is compiled without its counts, with a warning (`function control
flow change detected (hash mismatch)`), not an error. Functions which are new since then have no
counts either.

A profile also belongs to the directories the compilers were built in. It names a file-local C or
C++ function by the path of its source file and a function of the compiler's own Swift sources by
the path of its object file in the build tree, and a C++ name in an anonymous namespace carries a
hash of the source path. That is about a quarter of the functions, with about an eighth of the
counts. They find their counts only if the instrumented compilers and the compilers being
optimized were built in the same source and build directories, which they are here: the same steps
build both, on the same kind of runner. Where the profile was recorded does not matter.

## Recording a profile

1. Take the `Windows-<arch>-installer-offline-instrumented-<version>` artifacts of a run of the
   workflow. Their names end in the Swift version the run built (`0.0.0` for `main`), so the
   newest ones of a version can be found by name, without knowing which run made them. They
   install the Asserts and the NoAsserts toolchain with instrumented compilers, which are about
   twice the size of the usual ones and slower.
2. Install one and build the training workload with each of the two toolchains, on a machine of
   each host architecture (see below), with this in the environment:
   - `LLVM_PROFILE_FILE=<directory>\%m.profraw`, with a directory for each toolchain. `%m` gives
     every instrumented binary (each executable and each DLL) a file of its own, into which all
     of its processes merge their counts. Without the variable each of them writes
     `default_<n>.profraw` into its current directory.
   - `LLD_IN_TEST=1`. lld otherwise ends without running its exit handlers, and records nothing.

   Let every compiler process finish: one which is ended early (`swiftc --version | Select-Object
   -First 1` is enough) leaves a file which can no longer be merged into. Afterwards the build's
   output must contain no `LLVM Profile Error`.

   Before building, look at the dates of the installed files. The installer dates them with the
   time of the build as the build machine's clock showed it, which is UTC on the runners, and the
   machine it is installed on reads that as its own local time. Where local time is behind UTC,
   a toolchain installed within that many hours of its build has files dated in the future. A
   workload which indexes while it builds then has every Swift compiler process index the SDK's
   modules again: it takes several times as long, and that is what the profile records. Set the
   dates of such files to the present first.

   Each variant has a profile of its own: assertions add branches, and a function which has
   them finds no counts in a recording of the NoAsserts compilers. With a recording of one
   variant only, leave `{variant}` out of the URI. The compilers of both variants are then built
   with that profile: in the other variant the functions which differ are compiled without
   counts, each with the hash mismatch warning.
3. Merge the raw profiles of each toolchain with its own `llvm-profdata`, which reads their
   format. It is the released one, which records nothing:

   ```
   llvm-profdata merge -o <variant>-<arch>.profdata <directory>\*.profraw
   ```

   A binary which never ran wrote no profile, so the profile has no records of its functions and
   they are optimized as they are without one. Without `-sparse`, a function of a binary which
   ran stays in the profile even if it never ran itself, with counts of zero, and is then
   optimized as cold code, for size, in every binary which has it. With `-sparse` such functions
   are left out and are optimized as they are without a profile. That choice matters for code which the
   training workload does not reach and users do: the code generators for other targets, or code
   which the compilers share with LLDB. When it was measured, the
   toolchain built with a sparse profile was about 10% larger and built the workload no faster,
   on ARM64 more slowly.
4. Merge the profiles of the two host architectures into one file for each variant, again with
   `llvm-profdata merge`: `NoAsserts.profdata` and `Asserts.profdata`. To keep a profile for each
   host architecture instead, skip this step: the four files are then `NoAsserts-amd64.profdata`
   and so on.
5. Upload them to the bucket, under the Swift version they were recorded with, and name them in
   `PGO_PROFILE_URI`: `s3://<bucket>/{version}/{variant}.profdata` for the merged files,
   `s3://<bucket>/{version}/{variant}-{arch}.profdata` for the four.

A merged file is applied to a variant's compilers of both host architectures, which is why it has
to hold a recording from each. A profile identifies a function by its name and a hash of its
control flow, and the x64 and ARM64 builds of the compilers differ in that hash for about 3% of
the functions, which hold about 15% of the counts. A profile recorded on one architecture alone
leaves those functions without counts on the other. The merged file holds both records of such a
function, and each build picks its own. When it was measured, a profile merged from the two host
architectures served each as well as its own did, so the steps merge them: there are half as many
files to keep, and code which only one of the recordings reached has its counts in the compilers
of both architectures.

The variants differ far more. A build of one with a profile of the other alone gets the hash
mismatch warning for about 90,000 functions, and when it was measured it built the workload
little or no faster than without a profile. One file merged from the recordings of both variants
does work, since each build picks its own records from it. With such a file the Asserts compilers
built the workload as fast as with their own profile, and the NoAsserts compilers about 1.5% more
slowly in one of four configurations.
