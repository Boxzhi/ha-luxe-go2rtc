# Changelog

## 1.11.0-luxe.1-rc.1 — 2026-12-23

- Synced base to upstream go2rtc `v1.11.0` (`085d6ab`) while preserving all Luxe HLC7 HD probe/CS2 fixes, HEVC `hvc1` MP4 muxing, Supervisor Ingress server-side recording, and RTSP stale-session protection.
- Added Xiaomi `MISS` two-way audio speaker release (`StopUnusedTracks` / `cmdSpeakerStop 0x108`) and concurrent track serialization safety when a talk backchannel disconnects while live video or recording continues.
- Existing Add-on slug (`luxe_go2rtc`), configuration, persistent `/data`, and rollback images (`1.9.15-luxe.3`, `latest`, and `1.10.0-luxe.1-rc.1`) remain untouched.

## 1.10.0-luxe.1-rc.1 — 2026-12-01

- Acceptance candidate: upstream go2rtc 1.10.0 with preserved Luxe HLC7, HEVC/MP4 and server-side recording, plus RTSP stale-session correction.
- Source CI, race tests, isolated image build, and digest-verified publication passed. Real HA acceptance and rollback rehearsal remain pending.
- Existing Add-on slug, configuration, data and frontend files unchanged; no duplicate installation needed. Back up before manual upgrade. See DOCS.md.
- Stable 1.9.15-luxe.3 and latest images are retained; RC publication does not replace them.

## 1.9.15-luxe.3 — 2026-11-04

- Use Home Assistant's existing authenticated Supervisor Ingress session for recording; no additional recording secret, password, or UI dialog.
- Go recorder API, including MP4 Range downloads, is accepted **only** from the Supervisor's documented Ingress proxy peer (172.30.32.2), and explicitly denied when reached via public 1984, even if a client forges HA user headers.
- Recording module is still opt-in with `luxe_recording.enabled: true` in `go2rtc.yaml`; the old `secret` setting is no longer required and can be removed.
- Single `luxe-camera-wall.js` v1.1.1 is used by the existing `custom:luxe-camera-wall` card; no RC test resource needed.
- Previous HLC7, CS2, HEVC, video playback, 30-minute recording, 15-minute cache, multi-download, and iOS background cancellation logic preserved.

**Upgrade order:** first the official Add-on image, then replace your single camera-wall JS resource and clear its cache. `1.9.15-luxe.2` remains available as a previous image tag for rollback.


## 1.9.15-luxe.2 — 2026-11-04

- Integrated the Luxe Xiaomi Camera RC4 server-side recording module into the official go2rtc image.
- HLC7 HD video negotiation, CS2 payload fixes, and HEVC/MP4 compatibility retained.
- Up to three concurrent independent MP4 recordings, each up to 30 minutes, with separate temporary 15-minute TTL.
- Server-side status, stop, heartbeat, abort, download and presented-cache APIs; supporting native iOS downloads and multi-file Web Share.
- Official HA iOS App background behavior: abort and discard unfinished recordings with a 3-second frontend heartbeat, a 12-second server lease, and a 2-second cleanup poll.
- The production `luxe-camera-wall.js` v1.1.0 now embeds recording controls in one card (no separate `luxe-camera-wall-recording-rc.js`).
- Retains first-frame UI gating: while video says “正在连接视频...”, screenshot, recording, and native control buttons cannot be displayed or clicked.

**Setup:** Recording is opt-in. After upgrading, add a secure `luxe_recording:` block in `go2rtc.yaml` and upload the latest `luxe-camera-wall.js` to your Lovelace resource folder. See [documentation](https://github.com/Boxzhi/go2rtc/blob/luxe/hlc7/docs/luxe-camera-wall-official-upgrade-1.9.15-luxe.2.md).

## 1.9.15-luxe.1

- Initial stable Luxe fork: HLC7, CS2 and MP4 compatibility patches.
