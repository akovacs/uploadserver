# Change Log
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/)
and this project adheres to [Semantic Versioning](https://semver.org/).

Changelog notes for each version may be split into:

 - Breaking changes: user-visible changes which may require updates in downstream components.
 - Compatibility: which compiler and dependency versions are supported.
 - Features: new functionality, or backwards-compatible changes in existing functionality.
 - Fixes: bugfixes, security fixes, removing sharp edges.
 - Performance: performance-oriented improvements: memory-usage, cpu usage, etc.
 - Releases: ready-to-run compiled binaries which may be distributed via Github Releases
    or other distribution systems.

## [1.0.5] - 2026-12-TBD
 - Security improvements to avoid invalid user-injected content in directory listing:
    - Use PathBuf.display() which replaces invalid Unicode with replacement characters for safely printing paths that may contain non-Unicode data.

## [1.0.4] - 2026-12-28

### Licensing

 - Relicense under GNU Affero General Public License Version 3.
   The GNU Affero General Public License is based on the GNU GPL, which provides
   strong copyleft: anyone who redistributes the software, with or without
   changes, must pass along the freedom to further copy and change it. Copyleft
   guarantees that every user has freedom. The GNU Affero GPL has an additional
   term to allow users who interact with the licensed software over a network to
   receive the source for that program.

### Features
 - Notify administrator when uploads/ is not a directory, could not be created, or is read-only (9ae5fb8).

### Fixes
 - Security improvements to avoid possible directory traversal:
    - Reject uploaded filenames that are not one path component (9238659). CWE-167: Improper Handling of Additional Special Element
    - Only accept normal components (eg: disallow ".." and other special components) in path. CWE-22: Improper Limitation of a Pathname to a Restricted Directory, CWE-641: Improper Restriction of Names for Files and Other Resources
    - Canonicalize target upload path (46babfb) and verify that it is the same directory as the uploads/ directory created at server start time (f16539f). CWE-36: Absolute Path Traversal

### Compatibility: Compiled using
 - cargo 1.85.0-nightly (769f622e1 2024-12-14)
 - rustc 1.85.0-nightly (0aeaa5eb2 2024-12-14)


## [1.0.3] - 2026-10-20

### Features

 - Introduce CHANGELOG.md inspired by clap-rs/clap CHANGELOG.md (https://keepachangelog.com/).
 - `upload_server -h` shows colored help message thanks to clap upgrades.

### Fixes
 - Improvements in argument parsing due to clap upgrades.

### Compatibility: Compiled using
 - cargo 1.85.0-nightly (769f622e1 2024-12-14)
 - rustc 1.85.0-nightly (0aeaa5eb2 2024-12-14)

### Compatibility: Libraries included
 - rocket = "0.4.11": latest compiler is channel = "nightly-2024-12-15"
   https://github.com/rwf2/Rocket/issues/2965
 - Upgrading beyond nightly-2024-12-15 (channel = "1.85.0") will result in the
   following error when compiling Rocket 0.4.11:

   error[E0520]: `to_string` specializes an item from a parent `impl`, but that
   item is not marked `default`

 - clap = "3.1.18" (textwrap@0.15.2) has been pinned exactly
   clap = "3.0.13" (textwrap@0.14.2) is also okay
 - Cannot upgrade to clap v3.2.25 since it requires textwrap@0.16.4 which
   requires rustc 1.88 (channel = "nightly-2025-05-09").

## [1.0.2] - 2026-10-20

### Fixes

 - Upgrade timedependency to more secure version

### Compatibility: Compiled using
 - cargo 1.85.0-nightly (769f622e1 2024-12-14)
 - rustc 1.85.0-nightly (0aeaa5eb2 2024-12-14)

## [1.0.1] - 2026-10-17

### Features

 - Includes rudimentary password protection functionality using --password=mypassword option which enables HTTP Basic Authentication.

### Compatibility: Compiled using
 - cargo 1.85.0-nightly (769f622e1 2024-12-14)
 - rustc 1.85.0-nightly (0aeaa5eb2 2024-12-14)

## [1.0.0] - 2022-05-15

### Features

 - Initial release of server which lists `uploads/` directory with links to downloadable files. - "Select a file to upload" form which permits you to choose a file and automatically upload it to the server as an HTTP POST via in-browser Javascript/ECMAScript or commandline tools like curl.
 - Includes `--generate_sha256` option to generate SHA256 hashes for each file added to the uploads directory.

### Performance

- Reduced binary size via release mode flags such as stripping symbols, link time optimization, and only a single compilation unit to reduce the final binary size

### Releases

 - `uploadserver-x86_64-linux` (2.80 MB): statically linked using musl libc for 64-bit GNU/Linux (tested on Ubuntu 22.04)
 - `uploadserver-x86_64-osx` (2.31 MB): for 64-bit Intel Mac OS X (supports 10.7 Lion and higher, tested on 10.11 El Capitan)
 - `uploadserver-x86_64-windows.exe` (2.52 MB): for 64-bit Windows (tested on Windows 10)

```
sha256sum *
85fb867c705e5fe18b3101de845ec1697709d487f70f7a342b981dced14206e8  uploadserver-x86_64-linux
25b7c11e2cbca9d80e022dc7fad7806bafe324e2947fd9e00ac11b328e0d0a3e  uploadserver-x86_64-osx
78882cb199386130582414e567c5d6fca5a654805be8d1efc5e2b8c4afdd2264  uploadserver-x86_64-windows.exe
```

### Compatibility: Compiled using
 - cargo 1.62.0-nightly (3f052d8ee 2022-05-12)
 - rustc 1.62.0-nightly (70b3681bf 2022-05-14)
