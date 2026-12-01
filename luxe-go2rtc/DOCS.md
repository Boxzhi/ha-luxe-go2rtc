# Luxe go2rtc — 1.10.0-luxe.1-rc.1 (acceptance candidate)

**Pre-release for controlled in-place HA testing. Not the final stable release.**
Use the existing repository and existing installed Add-on. Do not add another repository or install a duplicate Add-on. Disable automatic updates and make a verified downloadable Add-on backup before manual upgrade. If pending recordings exist, save them first. Keep the existing `/config/go2rtc.yaml`, existing full slug `fee2ccf4_luxe_go2rtc`, persistent `/data`, and existing JS resources unchanged. Do not change the recording_addon_slug. The original versioned image and latest remain unchanged.

- Source: 31d9b948d82271976bbc96ee5f0a25e9cf0fa3cc
- RC manifest: sha256:05f7f18f6a5d6f6571b76394d15b3a786be57b14d2aba8e9890af2db5e91c81f
- Rollback manifest (1.9.15-luxe.3): sha256:e8f78cbbd0cefcce959c1a27cd215f4db4d8160bc61f3e0cf7cdbbc393558bca
- Build: https://github.com/Boxzhi/ha-luxe-go2rtc/actions/runs/46591677907
- RC publication: https://github.com/Boxzhi/ha-luxe-go2rtc/actions/runs/46592527854

Refresh the HA Add-on store and manually upgrade the installed Add-on to exactly 1.10.0-luxe.1-rc.1 after checking backup readiness. Check the log for 1.10.0+dev.31d9b94 and Luxe recorder enabled if already configured. Do not restart or replace the frontend resources. Verify three streams, playback protocols, audio, PTZ, screenshots, recording/download, cancellation, authorization and stability. Actual Home Assistant acceptance is pending.

If an issue occurs, stop the Add-on and restore its pre-upgrade backup including Add-on data using HA Backup restore. Verify 1.9.15-luxe.3 is running, restore the original start-on-boot/watchdog settings, and check all streams and recording. Do not uninstall or delete persistent data as a rollback shortcut. A verified pullable old image is not itself proof of a successful HA restore. Report logs and rollback results before stable release.
