# Docker deployment plan

Status: proposed follow-up after the dependency refresh and the 2.4.0 release.
There is no supported Dockerfile or published container image yet. The existing
CI containers test installation; they are not prebuilt deployment images.

## Delivery order

1. Refresh the foundation pins through `tools/refresh-pins.sh --write`,
   regenerate the three ML locks with the pinned uv, and verify both CPU
   architectures and the existing CUDA backend. Keep Ubuntu 24.04, Python 3.12,
   exact pins, artifact hashes and NVIDIA driver protection.
2. Complete the normal release gates and clean-container acceptance matrix.
   Publish the approved release through the existing tag workflow before using
   it as the container's source. A local build is still a release candidate.
3. Implement the Dockerfile and image checks in a separate change. Build and
   measure the images before adding a registry publication step.

## Proposed images

Use one Dockerfile with named targets that reuse the foundation:

| Target | Architectures | Contents |
| --- | --- | --- |
| `foundation` | `linux/amd64`, `linux/arm64` | The existing foundation and pinned CLI tools |
| `ml-cpu` | `linux/amd64`, `linux/arm64` | Foundation plus the committed CPU ML lock |
| `ml-cu130` | `linux/amd64` | Foundation plus the committed CUDA 13.0 ML lock |

Start with `foundation` and `ml-cpu`. Add `ml-cu130` after a real GPU runtime
test. No new CUDA backend or ARM64 CUDA support is implied by this plan.
Use native architecture builders for the ML targets where possible;
[Docker's multi-platform guidance][multi-platform] describes native builders
and emulation tradeoffs.

Build on the official Ubuntu 24.04 image pinned to its reviewed digest. Record
the base digest, bootstrap version, source commit and lock digests in image
metadata. Schedule base-image rebuilds so a fixed bootstrap version can receive
Ubuntu security updates; give those builds distinct immutable tags and digests.
Pinned bootstrap tools do not make apt repositories or the entire image build
byte-for-byte reproducible. See [Docker build practices][best-practices].

## Reuse the installer

- Consume the release archive after verifying its SHA-256 against an expected
  digest supplied by the trusted release job. Keep the existing release gates;
  do not download a floating latest archive or duplicate its package list in
  Docker instructions. The build context should contain only the selected
  verified inputs, protected by a `.dockerignore`.
- Run the foundation installer as root during the image build. Set
  `RUN_ACCEPT_TEST=0` for that build because builder hardware is not deployment
  hardware. Run hardware acceptance in the test container and at deployment,
  with documented thresholds, before any requested workload starts.
- Select the ML backend explicitly when building each ML target. `auto` on a
  builder without a GPU selects CPU; the existing installer accepts `cu130`
  by name without a usable GPU and reports skipped GPU checks. That is not GPU
  runtime validation. Run `ml-doctor` with a real GPU before publishing CUDA.
- Retain the current root runtime contract for the first image. A supported
  non-root runtime needs a separate path and ownership design and tests.

## Filesystem and startup

Set `VENV_ROOT=/opt/server-bootstrap/venvs` and
`STATE_ROOT=/opt/server-bootstrap/state` consistently at build and runtime.
This keeps the baked Python environments and matching state outside
`/workspace`: mounting a host workspace over their current defaults would hide
them. Build virtual environments in their final paths; they cannot be moved
after installation. Keep the runtime tool tree at
`/usr/local/lib/server-bootstrap` and the existing CLI prefixes under `/opt`.

Use `/workspace` for writable projects, data, models, outputs and caches.
Document separate mounts for those directories and, when requested, separate
runtime credential files. Test both an empty workspace and a reused workspace;
do not put baked environments in a persistent volume that can retain an older
image's tools. Docker documents [volume mount and copy behavior][volumes].

The entrypoint should run a lightweight acceptance check, then `exec` the
requested command, with an interactive login shell as the default command.
Startup must install no packages, refresh no pins, download no models, and
start no tunnel or notebook automatically. It must preserve command arguments,
exit status and termination signals. Keep VS Code extension installation
deferred until an actual VS Code Server is available.

Pass credentials only at runtime. Keep API keys, CLI login sessions, ngrok
tokens and SSH credentials out of the build context, build arguments, image
layers and logs. Publishing an image must not publish local configuration.

For CUDA, the host provides the NVIDIA driver and
[NVIDIA Container Toolkit][nvidia-toolkit]; the image does not install a host
driver. Document GPU access at runtime and retain the existing driver and
compute-capability requirements. Unsupported hardware must fail clearly.

## Acceptance and publication

Before image publication:

- Run the normal release preflight and independently verify the source
  archive and the installed CLI versions against the chosen release.
- Build and run foundation and CPU targets on native x86-64 and ARM64 hosts.
  Run `ml-doctor` offline for ML targets; exercise the CUDA target on supported
  NVIDIA hardware and check driver compatibility and an actual tensor operation.
- Test startup without installing packages, login-shell commands, command
  overrides, exit codes, signal handling, empty and reused workspace mounts,
  and runtime secrets. Verify that credentials and generated logs are absent
  from image layers and that no service or port opens automatically.
- Reuse BuildKit caches for apt and uv downloads, then remove build-only
  package lists and logs from final layers. Use a separate
  [registry cache][registry-cache] when building in CI.
- Measure compressed image size, cold and cached build time, pull time and
  time to a usable shell against today's full bootstrap on the same host.
  Record the results; faster deployment is a target, not an assumed outcome.

Proposed registry: `ghcr.io/evya1/server-bootstrap`, subject to the owner's
choice. Publish versioned variant tags such as `<version>-foundation`,
`<version>-ml-cpu` and `<version>-ml-cu130`, with immutable build identifiers
for base-image rebuilds. Attach provenance and an SBOM. Deploy by digest and
keep the preceding digest available for rollback. Registry permissions and
publication are configured only when the image change is ready for review.

[multi-platform]: https://docs.docker.com/build/building/multi-platform/
[best-practices]: https://docs.docker.com/build/building/best-practices/
[volumes]: https://docs.docker.com/engine/storage/volumes/
[nvidia-toolkit]: https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html
[registry-cache]: https://docs.docker.com/build/cache/backends/registry/
