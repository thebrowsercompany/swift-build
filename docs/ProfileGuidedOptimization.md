# Profile-Guided Optimization

The `swift-toolchain.yml` workflow can build the Stage2 compilers in three ways, selected with its
`pgo` input:

| `pgo` | The Stage2 compilers are |
|---|---|
| `none` (default) | built without a profile |
| `instrument` | as with `none`, except that the NoAsserts ones are instrumented and record a profile when they run |
| `use` | optimized with a profile recorded earlier, in both variants |

"Compilers" is everything the `stage2-compiler` job builds: clang, lld, the Swift frontend with its
Swift modules and swift-syntax libraries, the LLVM DLL, LLDB and the LLVM tools. The SDKs and the
developer tools (including the Swift driver) are built the same way in all three modes. So are the
Asserts compilers with `instrument`: they build the SDKs and tools of the same run, which
instrumented compilers would do slowly, writing a profile wherever they run.

## Building with a profile

With `pgo: use` each `stage2-compiler` job downloads a profile from S3 and compiles the C, C++ and
Swift code of its compilers with it (`-fprofile-use=`, `-ir-profile-use=`). It needs:

- The variable `PGO_AWS_ARN`: the ARN of an AWS role which may read the profile (`s3:GetObject`).
  The job assumes it with the workflow's OIDC token, as it does the sccache role, so no AWS key is
  stored anywhere. The role has to trust the repository's GitHub OIDC subject, and a workflow
  which calls `swift-toolchain.yml` has to grant `id-token: write`. Reading is all the workflow
  does, so the role should be allowed nothing else.
- The variable `PGO_AWS_REGION`: the region of the bucket.
- The location of the profile, as an `s3://<bucket>/<key>` URI: the `pgo_profile` input, or the
  `PGO_PROFILE_URI` variable if the input is empty. One profile can serve every job which builds
  with one. To give each its own, put `{variant}` and `{arch}` in the URI, as in
  `s3://<bucket>/main/{variant}-{arch}.profdata`: a job replaces them with the variant of the
  compilers it builds (`Asserts` or `NoAsserts`) and the architecture they run on (`amd64` or
  `arm64`).

The job logs the URI, the size and the SHA-256 of the profile it used. sccache is off for a build
with a profile (and for an instrumented one): it does not look at the profile, which changes the
objects without changing the command lines.

A profile ages as the compilers' sources change. A function whose control flow is not what it was
when the profile was recorded is compiled without its counts, with a warning (`function control
flow change detected (hash mismatch)`), not an error. Functions which are new since then have no
counts either.

A profile also belongs to the directories the compilers were built in. It names a file-local C or
C++ function by the path of its source file and a function of the compiler's own Swift sources by
the path of its object file in the build tree, and a C++ name in an anonymous namespace carries a
hash of the source path. That is about a quarter of the functions, with about an eighth of the
counts. They find their counts only if the instrumented compilers and the compilers being
optimized were built in the same source and build directories, which they are when this workflow
builds both on the same kind of runner. Where the profile was recorded does not matter.

## Recording a profile

1. Run the workflow with `pgo: instrument` and without `create_release` (the workflow refuses to
   release instrumented compilers). The `Windows-<arch>-installer-offline` artifacts of that run
   install a toolchain whose NoAsserts compilers are instrumented. They are about twice the size
   of the usual ones and slower, and add about 300 MB to the installer. With the Android SDK
   that would bring it close to 2 GB, so leave `build_android` off for this run: the installer
   is then about 1.5 GB.
2. Install it and build the training workload with the NoAsserts toolchain, on a machine of each
   host architecture (see below), with this in the environment:
   - `LLVM_PROFILE_FILE=<directory>\%m.profraw`. `%m` gives every instrumented binary (each
     executable and each DLL) a file of its own, into which all of its processes merge their
     counts. Without the variable each of them writes `default_<n>.profraw` into its current
     directory.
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
   The Asserts compilers have a profile of their own: assertions add branches, and a function
   which has them finds no counts in a recording of the NoAsserts compilers. To record it, run
   the workflow with `pgo_instrument_assertions` as well. The instrumented compilers are then
   built with assertions. They are still installed as the NoAsserts toolchain, because the
   Asserts compilers of a run build its SDKs and tools and so cannot be the instrumented ones.
   Without such a recording `pgo: use` still builds the Asserts compilers: the functions which
   differ are compiled without counts, each with the hash mismatch warning.
3. Merge the raw profiles with the `llvm-profdata` of the Asserts toolchain from the same
   installer. It is built from the same sources, so it reads their format, and it is not
   instrumented itself:

   ```
   llvm-profdata merge -o compilers.profdata <directory>\*.profraw
   ```

   Without `-sparse`, functions which never ran stay in the profile with counts of zero and are
   then optimized as cold code, for size. With `-sparse` they are left out and are optimized as
   they are without a profile. That choice matters for code which the training workload does not
   reach and users do: LLDB, or the code generators for other targets. When it was measured, the
   toolchain built with a sparse profile was about 10% larger and built the workload no faster,
   on ARM64 more slowly.
4. Merge the profiles of the host architectures and variants into one file, again with
   `llvm-profdata merge`.
5. Upload the result to the bucket and point `PGO_PROFILE_URI` (or `pgo_profile`) at it.

The same file is applied to the compilers of both host architectures, which is why it has to hold
a recording from each. A profile identifies a function by its name and a hash of its control flow,
and the x64 and ARM64 builds of the compilers differ in that hash for about 3% of the functions,
which hold about 15% of the counts. A profile recorded on one architecture alone leaves those
functions without counts on the other. The merged file holds both records of such a function, and
each build picks its own. The two variants are told apart the same way.

The alternative is a profile for each kind of compiler: skip step 4, upload them separately, and
name them with `{variant}` and `{arch}` in the URI. When it was measured, a profile merged from
the two host architectures served each as well as its own did.
