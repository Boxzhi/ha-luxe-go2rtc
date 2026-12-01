# Luxe go2rtc 1.10.0-luxe.1-rc.1 — isolated HA acceptance only

This is NOT the production upgrade. Keep the installed 1.9.15-luxe.3 add-on, its data, the original repository and the existing frontend files. Do not replace either JS file with the older version in the source repository.

## Verified image

- Registry: ghcr.io/boxzhi/ha-luxe-go2rtc-amd64:1.10.0-luxe.1-rc.1
- Manifest: sha256:05f7f18f6a5d6f6571b76394d15b3a786be57b14d2aba8e9890af2db5e91c81f
- Source: 31d9b948d82271976bbc96ee5f0a25e9cf0fa3cc
- Build: https://github.com/Boxzhi/ha-luxe-go2rtc/actions/runs/46591677907
- Publication: https://github.com/Boxzhi/ha-luxe-go2rtc/actions/runs/46592527854

## Install without starting

Add the independent repository URL:
`https://github.com/Boxzhi/ha-luxe-go2rtc#candidate/1.10.0-luxe.1-rc.1`

Identify the app by version 1.10.0-luxe.1-rc.1. Its expected full slug is `81301af6_luxe_go2rtc` for this exact URL; verify it with Supervisor before switching. Install only. Do not start it and disable start on boot and watchdog on the candidate. The old full slug is `fee2ccf4_luxe_go2rtc`.

## Controlled test window (only after confirmed backup and rollback readiness)

A separate test HA instance is preferred if available; avoid duplicated automations or integrations controlling real devices. On the same HA host, both add-ons use host networking and 1984, 8554 and 8555. Never run them concurrently. Save or discard pending videos first; keep a backup of the old add-on and configuration. The two add-ons share /config/go2rtc.yaml but have separate persistent /data directories. No change to stream names or existing config is needed. Disable production watchdog and start-on-boot temporarily, stop the old add-on, confirm stopped, then start the candidate. Check startup log and verify stream availability.

Use the existing v1.1.7-test1 JS and DOM Sync unchanged. For a temporary test card configuration only, set `recording_addon_slug: 81301af6_luxe_go2rtc` after verifying the actual candidate full slug. Leave the production resource URLs untouched. This selects the candidate Ingress for the recording API; playback configuration remains the same if it targets the same HA host ports. Verify actual player source configuration before testing. Do not expose the recording endpoint or bypass Ingress.

## Restore production

Stop the candidate and verify stopped. Restore original card configuration (remove the temporary recording_addon_slug or set it to fee2ccf4_luxe_go2rtc). Start the original 1.9.15-luxe.3 add-on; restore its original start-on-boot/watchdog settings. Check all three streams, audio, and recording through the original Ingress. Leave the candidate stopped. Do not uninstall the production add-on or delete any production storage. Candidate data is separate. A complete rollback rehearsal and real HA acceptance are required before stable publication.

## Acceptance

Validate three real Xiaomi streams; WebRTC/MSE/HLS; audio, fullscreen, PTZ, reconnect, snapshots; independent MP4 recording, manual stop, download, simultaneous recordings, background cancellation, and 15-minute expiration; authenticated Ingress and direct-access rejection; CPU/memory and stability; and rollback. Passing CI does not establish real HA playback or recording compatibility.
