# MultiView Web

**Watch multiple live video streams simultaneously, directly from your browser.**

MultiView Web is the browser-based version of [MultiView](https://github.com/Aeternoxx/Multiview), designed to watch multiple OBS streams side by side with low latency.

Built around WebRTC / WHEP, it works with [MediaMTX](https://github.com/bluenviron/mediamtx) and other compatible WHEP servers.

No account, no application installation, and no dedicated backend required.

<p align="center">
  <a href="https://aeternoxx.github.io/Multiview-web/">
    <strong>🚀 Open MultiView Web</strong>
  </a>
  ·
  <a href="https://github.com/Aeternoxx/Multiview-web">
    GitHub Repository
  </a>
</p>

---

## Features

### Multi-stream viewing
- Watch multiple live streams simultaneously.
- Automatic or manually adjustable video grid.
- Drag and drop to rearrange streams.
- Resize individual video tiles.
- Full-screen mode for individual streams.

### Low-latency WebRTC
- Native browser WebRTC playback using WHEP.
- Minimal video jitter buffer.
- Adaptive buffering when network jitter increases.
- Automatic playback recovery after temporary interruptions.

### Stream management
- Dedicated Library and Live views.
- Add, edit, rename and remove streams.
- Background availability monitoring.
- Group launch of multiple streams.
- Visual status indicators for stream availability.

### Audio and statistics
- Individual volume control.
- Mute and solo modes.
- Real-time statistics for each stream:
  - Bitrate
  - Frame rate
  - Resolution
  - Video buffer
  - Network jitter
  - Dropped frames

### Import and export
- Import and export stream configurations using JSON.
- Compatible with the MultiView desktop application.
- Configure STUN and TURN servers.

### Interface
- French and English languages.
- Responsive browser interface.
- No installation required.

## Screens and limitations

MultiView Web retains the core multi-stream viewing experience of the desktop application.

Some desktop-specific features are intentionally excluded:

- Floating windows and always-on-top overlays.
- Electron integrations.
- Automatic desktop application updates.

These features are not available in a standard browser environment.

---

## Requirements

MultiView Web is a static website. It does not require a backend, database, user account or server-side application.

You only need:

- A modern browser supporting WebRTC.
- A compatible WHEP endpoint.
- An HTTPS connection to the WHEP server when accessing MultiView Web online.

### MediaMTX configuration

For MediaMTX, make sure WHEP is enabled and configure the allowed origins in `mediamtx.yml`:

```yaml
webrtc: yes
webrtcAllowOrigin: "*"
```

For better security, you can replace `*` with the exact domain hosting your MultiView Web instance.

Your MediaMTX server must also be reachable by the browser.

### HTTPS and CORS

When MultiView Web is accessed through HTTPS, the WHEP endpoint must also be accessible through HTTPS with a certificate trusted by the browser.

An HTTPS page cannot normally connect to an HTTP endpoint because of browser mixed-content restrictions.

You can expose MediaMTX securely using:
- A reverse proxy with a valid TLS certificate.
- A Cloudflare Tunnel.
- Another HTTPS-accessible solution.

CORS must also allow requests from the MultiView Web domain.

### Local network access

When using a hosted HTTPS version to access MediaMTX on your local network, browser security restrictions may require additional permissions.

- **Chrome / Edge:** Allow Local Network Access for the website when prompted or through the browser's site settings.
- **Safari:** Accept the local network permission request when prompted.

Without these permissions, local streams may appear unavailable even when MediaMTX is working correctly.

### Internet access and STUN / TURN

Without STUN or TURN configuration, WebRTC may only work in environments where direct network connectivity is possible.

For streams accessed over the Internet:

- Configure a STUN server to help establish direct connections.
- Configure a TURN server when direct connectivity is not possible.
- Ensure the MediaMTX WebRTC UDP port (8189 by default) is reachable from the Internet, or configure the appropriate network routing.

---

## Getting started

1. Open [MultiView Web](https://aeternoxx.github.io/Multiview-web/).
2. Add your WHEP stream URLs in the Library.
3. Configure STUN / TURN if required.
4. Select the streams you want to watch.
5. Switch to Live and enjoy your streams.

---

## Deployment

MultiView Web is a static website and can be hosted on any static web hosting provider.

There is no compilation or build process.

### GitHub Pages (recommended)

The official version is hosted on GitHub Pages:

**https://aeternoxx.github.io/Multiview-web/**

To deploy your own version:

1. Fork or clone this repository.
2. Open your repository's **Settings → Pages**.
3. Under **Build and deployment**, select `Deploy from a branch`.
4. Select the `main` branch.
5. Select the `/ (root)` folder.
6. Click **Save**.

GitHub Pages will automatically publish your website.

Every new commit pushed to the selected branch will trigger a new deployment.

**Important:** This repository is hosted under a project subdirectory (`/Multiview-web/`). Resource references must remain relative (`./styles.css`, `./app.js`, `./favicon.png`, etc.) rather than absolute (`/styles.css`), otherwise assets will not load correctly on GitHub Pages.

### Cloudflare Pages

Cloudflare Pages is also supported.

1. Open Cloudflare Dashboard → Workers & Pages.
2. Create a new Pages project and connect your GitHub repository.
3. Select `None` as the framework preset.
4. Leave the build command empty.
5. Set the build output directory to `/` (repository root).
6. Deploy.

Every new commit will automatically trigger a deployment.

---

## Local development

No build tools or dependencies are required.

You only need Python or another simple static HTTP server.

```bash
git clone https://github.com/Aeternoxx/Multiview-web.git
cd Multiview-web

python -m http.server 8123
```

Then open:

http://localhost:8123

When testing locally, HTTP WHEP endpoints can be used to connect to a MediaMTX server on your local network.

---

## Low-latency OBS recommendations

For the best possible latency, encoder configuration is important.

Suggested OBS settings:

**x264**
- Tune: `zerolatency`
- B-frames: `0`
- Keyframe interval: `1 second`
- Scene cut: `0`
- Rate control: CBR

**NVIDIA NVENC**
- Use a low-latency preset.
- Disable look-ahead.
- Set B-frames to `0`.

**Audio**
- Opus, 48 kHz.
- 20 ms frames (10 ms if supported by your server).
- Enable FEC.
- Disable DTX.

Avoid TURN relaying when direct connectivity is available, as it can introduce additional latency.

---

## Privacy

MultiView Web does not require an account or a dedicated application backend.

Your stream list and STUN / TURN settings are stored locally in your browser using `localStorage`.

This means:
- Your configuration is not stored on a MultiView server.
- Your browser storage is separate from the desktop application's storage.
- Clearing browser data may erase your configuration.
- Exported JSON files may contain sensitive stream URLs or access tokens.

**Always check exported configuration files before sharing them.**

---

## Related project

[MultiView Desktop](https://github.com/Aeternoxx/Multiview)

The original desktop application, built with Electron, designed for multi-stream viewing in floating windows over other applications.

---

## Support the project

If you enjoy MultiView and would like to support its development:

<a href="https://ko-fi.com/aeternoxx">
  <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi" />
</a>

---

## License

See the repository for licensing information.
