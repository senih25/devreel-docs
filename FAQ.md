# FAQ & Troubleshooting / SSS ve Sorun Giderme

## Frequently Asked Questions

**Q: Do my screenshots or videos get uploaded to the cloud when I use DevReel manually?**  
A: No. Standalone screenshots and local WebM/MP4 recordings are processed locally in your browser and saved directly to your machine.

**Q: Can an AI agent record my screen without me noticing?**  
A: No. DevReel's MCP bridge is **fail-closed** (`armed: false` by default). Every MCP capture request requires your explicit approval in the Chrome side panel.

**Q: Why is `MediaRecorder` WebM seekable in DevReel?**  
A: DevReel repairs WebM duration/seek metadata locally before export so you can scrub the timeline in any browser or player.

**Q: What is the difference between Free and Pro?**  
A: Both plans include unlimited manual local screenshots and video recordings (`0` tokens). Free includes **25 MCP tokens** (no card required). Pro is **$9.99/month + applicable tax** for **500 MCP tokens/month** (1,000-token cap).

**Q: Is this the same product as `devreel.dev`?**  
A: No. `DevReel — DevTools Screenshot & Video MCP` (`https://devreel.pbtguard.tech/`) is built by **PBT-G** (Senih Bayankulu) and is unrelated to `devreel.dev`.

---

## Troubleshooting

- **Extension icon not visible:** Open Chrome/Edge Extensions menu (`puzzle` icon) and pin **DevReel**.
- **Microphone not captured in video:** Check browser site/extension microphone permission and select the active mic device in the DevReel studio controls before starting recording.
- **MCP approval prompt timed out:** Re-run the agent request and approve within the side panel prompt window.
