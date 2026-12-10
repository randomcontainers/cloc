# cloc

Container images with [cloc](https://github.com/AlDanial/cloc), which counts the blank, comment and code lines of source files in directories, archives and git commits, for more than 400 languages and file formats, and compares two versions of a code base line by line. cloc is a single Perl script. The images install it from the GitHub release on Ubuntu or Alpine and run it on the distro's Perl, with git and unzip for repositories and zip files. The images are rebuilt when cloc publishes a release and when the base image changes, for `linux/amd64` and `linux/arm64`.

This is an unofficial build, not affiliated with or endorsed by Al Danial, who develops cloc. Report problems with the image in this repository and problems with cloc itself in the [cloc issue tracker](https://github.com/AlDanial/cloc/issues).

## Quick start

Count the lines in the current directory:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/cloc
```

Without arguments the image counts its working directory, `/work`. The entrypoint runs `cloc` under `tini`, so arguments go straight to cloc and file names are relative to the directory you mount. A few more commands:

```sh
# Count only the files git tracks, with one line per file
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/cloc --vcs=git --by-file

# Show the lines added, removed and changed between two release tarballs
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/cloc --diff project-1.0.tar.gz project-1.1.tar.gz

# Write the counts per file and per language to cloc.json
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/cloc --by-file-by-lang --json --out=cloc.json .
```

`--csv`, `--md`, `--xml` and `--yaml` select other formats, and `--hide-rate` leaves the timing out of the header, so the output of two runs over the same files is identical. `--exclude-dir=node_modules,vendor` skips directories by name. The [cloc README](https://github.com/AlDanial/cloc#readme) describes the other options.

cloc expands `.tar`, `.tar.gz`, `.tgz`, `.tar.bz2`, `.tar.xz`, `.gem`, `.zip` and `.whl` files given as arguments and counts what is inside. When the only argument is an archive, it also expands the archives it finds in it. `--extract-with` runs your own command for other formats.

`--vcs=git` counts the files `git ls-files` lists, and `--git` takes a commit instead of paths, as in `--git HEAD`. cloc runs git with `safe.directory` set to `*`, so both work in a mounted repository whatever UID owns it. `--processes=<n>` counts with several processes.

## What is in the image

- `cloc` in `/usr/local/bin`, the script from the release, unchanged.
- The distro's Perl, with Parallel::ForkManager for `--processes`.
- git from the distro, for `--vcs=git` and `--git`.
- unzip (Info-ZIP) for `.zip` and `.whl` files.
- On Ubuntu, xz and bzip2, which GNU tar runs for `.tar.xz` and `.tar.bz2` files. Alpine's busybox `tar` decompresses them itself.

The script contains copies of the Perl modules Regexp::Common and Algorithm::Diff, which it writes to a temporary directory in `/tmp` when it runs. It expands archives in `/tmp` too.

## Default or slim

cloc's default image adds no other tools, so `latest` and `slim` are the same image, with the contents listed above. Use `latest` to run it and the `slim` tags as a base for your own image.

## Tags

`<version>` is a cloc release such as `2.12`. `<major>` is its major version, `2`, and follows the newest release in that series. Each row lists the default tag and its `slim` twin, which point to the same image.

| Tags | Base |
|---|---|
| `latest`, `slim` | Ubuntu |
| `<version>`, `<version>-slim` | Ubuntu |
| `<major>`, `<major>-slim` | Ubuntu |
| `ubuntu`, `slim-ubuntu` | Ubuntu |
| `<version>-ubuntu`, `<version>-slim-ubuntu` | Ubuntu |
| `<major>-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04`, `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `slim-alpine` | Alpine |
| `<version>-alpine`, `<version>-slim-alpine` | Alpine |
| `<major>-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24`, `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current cloc version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Both are built natively on GitHub-hosted runners, without emulation. cloc is written in Perl, so the same script is installed on every platform.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. cloc only reads the files it counts and writes into the mount only when an option such as `--out` names a file there, so for plain counts the mount can be read-only (`-v "$PWD:/work:ro"`). It can count only the files its UID can read, so run it as your own user:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

## Untrusted code

cloc runs tar, unzip and git on what it counts. Up to version 2.10 it built shell commands from the names of archives it found inside an archive, so counting a crafted archive could run commands ([GHSA-42gx-vcf6-ggq6](https://github.com/AlDanial/cloc/security/advisories/GHSA-42gx-vcf6-ggq6)). 2.12 fixed that, and the image tests check the fix. For code and archives from unknown sources, mount them read-only and take away what the container does not need:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work:ro" \
  --network none --read-only --tmpfs /tmp --cap-drop ALL --security-opt no-new-privileges \
  --memory 1g --pids-limit 64 \
  ghcr.io/randomcontainers/cloc upload.tar.gz
```

With `--read-only`, `--tmpfs /tmp` gives cloc the writable `/tmp` it needs for its modules and for expanded archives. Mount only the directory the job needs. The images pick up a new cloc release about a day after it is published.

## Extending the slim image

Use a `slim` tag as the base for your own image. `slim`, `slim-ubuntu` and `slim-alpine` move to each new cloc release and are rebuilt when the base image changes. Switch to root to install more, then back. This adds Subversion, for `--vcs=svn`:

```dockerfile
FROM ghcr.io/randomcontainers/cloc:slim-ubuntu@sha256:...
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends subversion \
 && rm -rf /var/lib/apt/lists/*
USER 1000:1000
```

On Alpine, start from `slim-alpine` and use `apk add --no-cache subversion`. The entrypoint is `["tini", "--", "cloc"]` and the command is `["."]`; set your own `ENTRYPOINT` if your image runs a script. To pick up new cloc releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

Everything the image adds is under `/usr/local`. `/usr/local/share/randomcontainers/cloc/` holds the version, the source URL, the build details, the license files and `runtime-deps`, the list of distro packages cloc needs at run time.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/cloc:latest \
  --repo randomcontainers/cloc --signer-repo randomcontainers/ci
```

Images published since November 2026 also have a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures. Tags last built before then have only the attestation.

```sh
cosign verify ghcr.io/randomcontainers/cloc:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/cloc
```

Each platform image also carries an SPDX SBOM that lists every distro package with its version:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/cloc:latest --format '{{ json .SBOM }}'
```

The build checks the script against the SHA-256 recorded in `package.yml`, which is the digest GitHub records for the release asset, and stops unless the script compiles and reports that version.

## Updates

The project checks the releases of [AlDanial/cloc](https://github.com/AlDanial/cloc/releases) every 15 minutes. A release is picked up once it is 24 hours old. Its script is checked against the digest GitHub records for the release asset, the new version and the script's SHA-256 are committed to `package.yml`, and the images are rebuilt. Only the newest release is built; tags of older versions stay as they were last built. A release waits for a person when the script's header lists other included code than the four projects named under [Licenses](#licenses). Until then, the scheduled and base-image rebuilds of the current version wait as well.

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes and at least every 7 days, so distro security fixes reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim \
  --build-arg VERSION=<version> \
  --build-arg SOURCE_SHA256=<sha256 from package.yml> \
  -t cloc:local .
```

Use `Dockerfile.alpine` for the Alpine image.

## Licenses

cloc is licensed under the GNU General Public License, version 2 or later (GPL-2.0-or-later), and includes code from [SLOCCount](https://dwheeler.com/sloccount/) under the same license. The script also contains a copy of [Algorithm::Diff](https://metacpan.org/pod/Algorithm::Diff) and a few lines from [Win32::Autoglob](https://metacpan.org/pod/Win32::Autoglob), both under the same terms as Perl (`Artistic-1.0-Perl OR GPL-1.0-or-later`), and a copy of [Regexp::Common](https://metacpan.org/pod/Regexp::Common), which may be used under the Artistic License, the Artistic License 2.0, a BSD license or the MIT license; this image takes the MIT license. The image's license label is `GPL-2.0-or-later AND (Artistic-1.0-Perl OR GPL-1.0-or-later) AND MIT`.

The license files are in `/usr/local/share/randomcontainers/cloc/licenses/`: `NOTICE.cloc`, the copyright notice from the top of the script; `NOTICE.Regexp-Common` and `NOTICE.Algorithm-Diff`, the license sections of the two modules; `GPL-2`, cloc's `LICENSE` file; `Artistic` and `GPL-1`, the texts of the two Perl licenses; and `Regexp-Common.MIT`, the `COPYRIGHT.MIT` file of Regexp-Common 2017060201. The release has only the script, so the license texts come from [`licenses/`](licenses/) in this repository. `GPL-2` is `LICENSE` from the `v2.12` tag of AlDanial/cloc, `Artistic` and `GPL-1` are the `Artistic` and `Copying` files of the Perl 5.40.1 source, and `Regexp-Common.MIT` is from the Regexp-Common 2017060201 distribution on CPAN.

Every cloc version has a GitHub release in this repository, named `v<version>`, with the exact `cloc-<version>.pl` the image contains. cloc runs from that file unchanged. The download URL is in `/usr/local/share/randomcontainers/cloc/source`.

The Ubuntu and Alpine packages in the images, Perl, git and unzip among them, keep their own licenses. The SBOM lists them.

The files in this repository are available under the MIT license, see [LICENSE](LICENSE), except the license texts in `licenses/`, which keep their own terms.

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
