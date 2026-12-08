# BitGraph: the source that receipts can be checked against

Every BitGraph receipt carries an attestation signed by AWS Nitro hardware. Inside it is the PCR0 of the enclave image that made the receipt: a measurement of exactly what that enclave was running. The measurement means something because anyone can rebuild the image from its source and get the same PCR0.

This repository holds that source, and nothing else from BitGraph:

| Folder | What it is |
|---|---|
| `enclave/v14/` | The enclave image live since 2026-12-04. PCR0 `10273c68…c52f`. |
| `enclave/v13/` | The image from 2026-10-19 to 2026-12-04. PCR0 `adaad0be…692f`. |
| `spec/` | The receipt formats (`BITGRAPH-TOT-1.md`, `BITGRAPH-TOT-2.md`, `SPEC-v2.md`, `SPEC.md`, `CARRIER-4.md`), with test vectors. |
| `docs/` | The audit bundle format (`BUNDLE-FORMAT.md`) and how to audit a bundle (`HOW-TO-AUDIT.md`). |
| `PCR0S` | Each version's published PCR0, in full. |

Each `enclave/vN/` folder has the version's source archive, `bitgraph-enclave-vN.tar.gz` (exactly the files the image's Dockerfile copies, plus the pinned build steps in `server/commit-service/reproducible-build/`), and the same files unpacked in `source/` so they can be read here. `enclave/SHA256SUMS` gives each archive's SHA-256.

## Check a receipt's enclave

1. Find the PCR0 in the receipt (its receipt page shows it under "Signed by the hardware"), and the version it belongs to in `PCR0S`.
2. Check the archive: `cd enclave && sha256sum -c SHA256SUMS`.
3. Rebuild it on a linux/amd64 machine with Docker and git. The build must run as user 1000 with umask 0002: the build context's owner and file modes reach the image, and other settings build a different PCR0.

   ```bash
   mkdir build && tar -xzf enclave/v14/bitgraph-enclave-v14.tar.gz -C build
   cd build/bitgraph-enclave-v14
   git init -q && git add -A && git -c user.name=rebuild -c user.email=rebuild@localhost commit -qm source
   umask 0002
   bash server/commit-service/reproducible-build/build-eif.sh HEAD ../out
   cat ../out/pcr0.txt
   ```

   Run it as a user whose id is 1000. `server/commit-service/reproducible-build/PINS.md` lists every pinned input; the script checks AWS's kernel and init blobs against their pinned hashes.
4. Compare the printed PCR0 with the receipt's. If they are equal, the receipt was made by this code.

The workflow in `.github/workflows/rebuild-enclave.yml` runs the same steps on GitHub's Linux machines: in a fork, open Actions, choose "Rebuild an enclave image from its archive", pick a version, and run it. v14 was rebuilt this way from its archive on 2026-12-08 and matched.

**v13 does not rebuild from Alpine's live package servers any more.** Its Dockerfile pins `musl` and `musl-dev` at `1.2.5-r23`, and Alpine now serves only `1.2.5-r24`, so the build stops at the package install. The source here is exactly the source of that image; rebuilding it needs those r23 packages from a snapshot of Alpine's repositories. v14 pins `1.2.5-r24`.

## Check a receipt itself

The checker is on npm as [`@mikeargento/bitgraph-verify`](https://www.npmjs.com/package/@mikeargento/bitgraph-verify), with its source inside the package; so is the auditor for a whole bundle of receipts, [`@mikeargento/bitgraph-audit`](https://www.npmjs.com/package/@mikeargento/bitgraph-audit). It checks a receipt offline: the signatures, the AWS attestation, and that the PCR0 is one of the published ones above. Every receipt can also be checked on its page at [bitgraph.ing](https://bitgraph.ing).

## The rest of BitGraph

The website and the other tools are not in this repository. Each new enclave version is added here, with its archive and PCR0, before or when it goes live.

## License

See [LICENSE](LICENSE). Anyone may copy, build and run this code to verify BitGraph receipts and to reproduce and audit the published enclave measurements.
