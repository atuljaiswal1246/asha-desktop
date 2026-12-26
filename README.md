# Asha

**A local-first desktop AI assistant for macOS (Apple Silicon) with on-device voice, built-in workspace tools, and bring-your-own-model flexibility.**

> **Latest Release:** [`v0.2.0`](https://github.com/atuljaiswal1246/asha/releases/tag/v0.2.0) — Public Beta (`arm64` macOS)  
> **License:** **PolyForm Noncommercial License 1.0.0** — free for **personal use, study, modification, and contributions**. Commercial use or resale is **not permitted** without written permission.

![Asha Home](docs/screenshots/qa2_01_home.png)

## Highlights

- **On-Device Voice (Parakeet TDT 0.6B v2):** Fast local speech-to-text via `parakeet-mlx` + Kokoro ONNX TTS.
  - **Dictate mic** — record straight into the composer so you can review/edit before sending.
  - **Voice Mode (`⌘⇧V`)** — hands-free two-way conversation with wake word (`"Asha"` / `"Hey Asha"`), 15s active window, background-noise gating, compound stop-phrase barge-in, and single-instance `flock` lock.
- **Unified Desktop Workspace (11 screens):**
  - **Home** — live status, specialist pulse, system heat guard, quick prompt & voice launch.
  - **Chat & Voice** — mid-run message queueing (`Queued` pill), `Chats & History` drawer, `Overview` popover, `⋮` chat actions (`Rename`, `Pin`, `Copy transcript`, `Copy session ID`), collapsible thinking blocks.
  - **Team & Memory** — dedicated specialist agents with isolated memory/rules and direct specialist chats.
  - **Tasks & Board**, **CRM & Outreach**, **Inbox & Calendar**, **Invoicing & Billing**, **Code Studio**, **Media Studio**, **Automations**, **Built-in Browser (`⌘B`)**.
- **Bring Your Own Provider:** OpenCode Go, OpenRouter, Groq, custom OpenAI-compatible endpoints, or local `llama-server` models (with strict HTTP `503` offline guard).
- **Local-First Privacy:** Conversations, workspace files, CRM contacts, and keys stay on your Mac.

## Screenshots

| Chat & Voice | Team & Memory |
|---|---|
| ![Chat & Voice](docs/screenshots/qa2_02_chats_drawer.png) | ![Team & Memory](docs/screenshots/qa_08_team.png) |

| CRM & Contact Details | Code Studio |
|---|---|
| ![CRM Drawer](docs/screenshots/qa_04_crm_drawer.png) | ![Code Studio](docs/screenshots/qa_11_code.png) |

| Media Studio | Settings |
|---|---|
| ![Media Studio](docs/screenshots/qa2_05_media.png) | ![Settings](docs/screenshots/qa2_04_settings.png) |

## Download & Install (`v0.2.0` macOS Apple Silicon)

1. Download **`Asha-0.2.0-arm64.dmg`** and **`SHA256SUMS.txt`** from [**Releases → `v0.2.0`**](https://github.com/atuljaiswal1246/asha/releases/tag/v0.2.0).
2. *(Optional)* Verify checksum:
   ```bash
   shasum -a 256 -c SHA256SUMS.txt
   ```
3. Drag **Asha.app** into **Applications**.
4. **First launch (unnotarized beta):** Because `v0.2.0` is not yet Apple-notarized, macOS Gatekeeper may warn on first open. Either **Right-click → Open**, or run:
   ```bash
   xattr -cr /Applications/Asha.app
   ```
5. Open **Settings** and connect your preferred AI provider API key (or start a local OpenAI-compatible server).

## License

Asha is licensed under the **[PolyForm Noncommercial License 1.0.0](LICENSE)** starting with `v0.2.0`.

- ✅ **Allowed:** Download, install, run for **personal / noncommercial use**, modify, and submit contributions.
- ❌ **Not allowed:** Selling Asha, bundling it in a commercial product, or other commercial use without written permission from the copyright holder.

*(Note: Prior commits/releases published before `v0.2.0` under the MIT License remain under MIT for those earlier snapshots. Third-party components retain their own licenses — see `THIRD-PARTY-NOTICES.md`.)*

## Third-Party Credits

- `parakeet-mlx` (Apache-2.0) / `mlx-community/parakeet-tdt-0.6b-v2` weights (CC-BY-4.0, NVIDIA)
- Kokoro ONNX TTS (Apache-2.0)
