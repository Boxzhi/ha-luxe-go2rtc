# Isolated candidate 1.10.0-luxe.1-rc.1

Source: 31d9b948d82271976bbc96ee5f0a25e9cf0fa3cc (all three source CI workflows passed).

This branch is preparation only. The image is built and saved as a CI artifact; no GHCR tags, latest tags, releases, or production branch updates are permitted by this workflow. The existing production slug, host networking, Ingress, mount points, runtime packages and config path remain unchanged. Do not install from this branch before the frontend audit and deployment/rollback gates are completed. A registry image digest must be obtained from a later authorized candidate publication; the local image ID is not a registry manifest digest.

The current deployed DOM Sync source is still outstanding; historical copies do not match the production hash. Real HA playback, Ingress authentication, recording, performance and rollback are not yet verified.

## RC publication gate

The production DOM Sync and monitoring card hashes now match the baseline. A local Chromium test passed 11 DOM behavior checks. The verified archive from run 46591677907 (artifact 15460300333) is used directly for the isolated RC publication, not rebuilt. Only the RC tag is allowed. No production tags or branch changes. Real HA tests and rollback remain pending.

## Verified RC image published

Published and pull-verified manifest: sha256:05f7f18f6a5d6f6571b76394d15b3a786be57b14d2aba8e9890af2db5e91c81f. See luxe-go2rtc/DOCS.md for the controlled installation and rollback. No production deployment has occurred.
