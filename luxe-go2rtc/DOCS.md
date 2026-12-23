# Luxe go2rtc — 1.11.0-luxe.1-rc.1 (acceptance candidate)

**Pre-release for controlled in-place HA testing. Not the final stable release.**
Use the existing repository and existing installed Add-on. Do not add another repository or install a duplicate Add-on. Disable automatic updates and make a verified downloadable Add-on backup before manual upgrade. If pending recordings exist, save them first. Keep the existing `/config/go2rtc.yaml`, existing full slug `fee2ccf4_luxe_go2rtc`, and persistent `/data` unchanged. Do not change the `recording_addon_slug`. Previous rollback images (`1.9.15-luxe.3`, `latest`, and `1.10.0-luxe.1-rc.1`) remain unchanged.

- Source: `fc2763438f7964b49fbad2323fe16461c2c3c1c2` (`luxe/upstream-1.11.0`)
- RC manifest (`1.11.0-luxe.1-rc.1`): `sha256:f442d18a38c14d0d5c49153e825118fb35460dd1847a6b7d0af7fa29fce32e8b`
- Previous RC rollback (`1.10.0-luxe.1-rc.1`): `sha256:05f7f18f6a5d6f6571b76394d15b3a786be57b14d2aba8e9890af2db5e91c81f`
- Stable rollback (`1.9.15-luxe.3`): `sha256:e8f78cbbd0cefcce959c1a27cd215f4db4d8160bc61f3e0cf7cdbbc393558bca`

Refresh the HA Add-on store and manually upgrade the installed Add-on to `1.11.0-luxe.1-rc.1`. Check the Add-on log for `1.11.0+dev.fc27634` and Luxe recorder enabled if configured. Update `/config/www/luxe/luxe-camera-wall.js` to `v1.2.0` and refresh browser cache to enable API-driven two-way microphone talk alongside video playback and recording.

If an issue occurs, stop the Add-on and restore its pre-upgrade backup including Add-on data using HA Backup restore. Verify 1.9.15-luxe.3 is running, restore the original start-on-boot/watchdog settings, and check all streams and recording. Do not uninstall or delete persistent data as a rollback shortcut. A verified pullable old image is not itself proof of a successful HA restore. Report logs and rollback results before stable release.
