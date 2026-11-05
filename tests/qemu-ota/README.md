# QEMU OTA Tests

These tests update a QEMU device running a CI image of this layer. A local
Foundries Update Server serves the updates. They automate the update
exercises of the UNO Q guide, from
[standalone-docs pull request #2](https://github.com/foundriesio/standalone-docs/pull/2).

## What Is Tested

A QEMU device registers with `fio-device-register`, then goes through these
tests in order:

1. `shellhttpd` on OS version 1, with no reboot.
2. OS version 2 with `shellhttpd`. The device reboots, aktualizr-lite
   finalizes the update, and the version 1 deployment stays for rollback.
3. OS version 1 with an App that cannot start. The install fails before the
   reboot, and aktualizr-lite rolls back to version 2 without rebooting.
   `shellhttpd` runs again, the failed Target is not retried, and the client
   log shows no TLS error.
4. An OS that never completes a boot. The boot loader runs out of tries and
   boots version 2 again. aktualizr-lite reports the failure and does not
   retry the update. This test runs on qemux86-64 only, see
   [Boot Counting](#boot-counting).
5. A second App on the running OS, then a new version of it. Both install
   without a reboot or an OS change, and `shellhttpd` keeps running.
6. A device config naming only `shellhttpd`. The device stops the second App.
7. A reboot with no update pending. The same version and Apps come back, and
   nothing is downloaded again.

The update and reboot checks also fail when a Target is downloaded more than
once. That is how an install redone after the reboot shows up. One cause is
a client looking for its deployments under the wrong ostree OS name.

The server runs with test-mode authentication. Registration and `fiocli`
take a token in place of the browser approval the guide uses.

## Results in CI

The `build qemux86-64` and `build qemuarm64-secureboot` jobs of
`.github/workflows/kas-build.yml` run the tests after building their
machine, in the `qemu OTA tests` step. They reuse the job's build tree.
They run on pushes to main, on manual runs of the workflow, and on pull
requests that change recipes, classes, `conf/`, `ci/`, the tests, or their
workflow.

The step output lists each test with its result. The tests share one device,
so the run stops at the first failure. A failure prints the server log, the
console tail, and the aktualizr-lite journal of the device.

Each job uploads its JUnit report as the `qemu-ota-<machine>` artifact. On
failure, the `qemu-ota-<machine>-logs` artifact holds the full logs:

- `console.log`: the serial console of the device.
- `qemu.log`: the messages of QEMU itself.
- `server.log`: the Update Server log.

The `.github/actions/qemu-ota-tests` action runs the step. It builds the
server and CLI from a pinned update-server commit. It also installs the host
tools a runner lacks, through passwordless sudo.

## Running Locally

`OTA_TEST_MACHINE` selects the machine for both the build and the tests:
`qemuarm64-secureboot`, the default, or `qemux86-64`.

### Requirements

- `kas-container`, `ostree`, and room for an image build.
- `qemu-img`, and `qemu-system-aarch64` or `qemu-system-x86_64`. On Ubuntu,
  install `qemu-utils`, and `qemu-system-arm` or `qemu-system-x86`.
  qemux86-64 uses the Kernel-based Virtual Machine (KVM) when `/dev/kvm` is
  accessible.
- `sshpass`, and Python 3 with `pip install -r requirements.txt`.
- `fioserver`, `fiocli`, and `composectl`. `make -C contrib/e2e build` in an
  update-server checkout provisions them. The checkout needs Git Large File
  Storage (LFS) for the web UI assets the binaries embed. Set
  `OTA_TEST_TOOLS` to its `contrib/e2e/.cache` when the checkout is not a
  sibling of meta-foundries.
- Docker and `openssl`, for a temporary local registry. The failing App and
  the second App, both running `busybox` from Docker Hub, are published
  there. The registry serves TLS on the Docker bridge address. composectl
  uses plain HTTP for any registry on a loopback address, yet pulls only over
  HTTPS. The Apps are cached under `.cache` after the first run.
- No fixed host ports: update-server, the registry, and the ssh forward to
  the device use free ones. `OTA_TEST_SSH_PORT` sets the ssh one.

### Build

From the repository root, with `KAS_WORK_DIR`, `DL_DIR`, and `SSTATE_DIR`
set as in `AGENTS.md`:

```sh
tests/qemu-ota/build.sh
```

It builds `ci/<machine>.yml` as OS version 1, with `kas/<machine>.yml` when
there is one. It stages the `ostree_repo`, disk, and firmware of that build
under `tests/qemu-ota/.cache/<machine>`. The other versions are commits
derived from version 1 with `ostree`, in seconds. Version 2 changes
`BUILD_ID` in `os-release`. `OTA_TEST_KAS_EXTRA` appends more kas overlays,
colon-separated, such as `ci/include/ci.yml` on a CI runner.

### Run

```sh
cd tests/qemu-ota
pytest -s -v -x
```

`OTA_TEST_TIMEOUT`, in seconds, bounds each wait and defaults to 1800. On
failure, the run directory under `.cache` keeps the logs listed above.

## Boot Counting

`kas/qemux86-64.yml` boots the qemux86-64 images through systemd-boot with
the boot counting of OSTree, as the UNO Q does. The CI image uses grub. The
kernel arguments of the overlay make a failed boot reboot. On machines with
such an overlay, `build.sh` also derives a broken OS, whose `/sbin/init`
exits at once.

OSTree keeps the existing boot entries when an update matches the deployment
it replaces in kernel, kernel arguments and commit version. The new
deployment then boots without a counted entry, and a failed boot never falls
back. `build.sh` therefore gives every derived commit its own version.

The qemuarm64-secureboot image has no such overlay, and its fourth test is
skipped.

## Not Covered Yet

- Rollback after a failed boot on qemuarm64-secureboot.
- A downgrade chosen by the operator, interrupted downloads, and running out
  of storage.
