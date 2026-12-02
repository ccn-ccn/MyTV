# MyTV

<img width="1536" height="1024" alt="0MyTV" src="https://github.com/user-attachments/assets/4212fa61-4732-43a6-8bf4-f0247155c5d0" />

### The Voice-Native Intelligent Touchscreen Platform

**One Display. Every Experience.**

<img width="1672" height="941" alt="MyOS" src="https://github.com/user-attachments/assets/0a0a91e5-a15a-42c6-b9ca-15099b666ec9" />

MyTV is a premium, voice-first, interactive television and personal computing platform powered by MyOS, open-source Linux and intelligent AI agents. Designed from the ground up for privacy, communication, entertainment and productivity.

MyTV combines a commercial-grade 4K multitouch display, integrated edge AI computing, wide-angle conferencing, premium audio and hardware-backed security into a single purpose-built appliance.

No external computing boxes. No mandatory cloud account. No advertising. No telemetry.

## What Makes MyTV Different

Most smart television platforms are streaming front-ends with a voice assistant bolted on. MyTV is architected the other way around — voice control, local intelligence and personal computing are the foundation, and everything else is built on top.

- **Everything by voice** — Every supported system function is accessible through a single wake word. Common commands target sub-second responses, entirely on-device.
- **Touch-native** — A precision multitouch display enables direct interaction with applications, media, documents, games and system controls.
- **Integrated by design** — Computing, AI acceleration, camera, microphones, speakers, security hardware and connectivity are engineered into a single enclosure.
- **Truly offline-first** — Local media, retro gaming, file management and core voice control work without an internet connection or cloud account.
- **End-to-end encrypted communication** — Supported Matrix messaging and video conferencing protect communication between participating clients.
- **Privacy by architecture** — No advertising infrastructure, behavioral profiling or manufacturer-controlled cloud services.
- **One device, three environments** — Switch seamlessly between television, conference station and workstation.
- **Built to last** — A serviceable computing module and replaceable storage extend the useful life of the display.

<img width="1536" height="1024" alt="0MyTV2" src="https://github.com/user-attachments/assets/c84f0943-38eb-49aa-a00f-9cf771c3883a" />

## Product Family

MyTV is designed around a shared hardware and software architecture spanning five proposed display sizes.

| Model | Display | Primary environment |
|---|---|---|
| MyTV 43 | 43-inch 4K touchscreen | Personal workstation |
| MyTV 55 | 55-inch 4K touchscreen | Home and small office |
| MyTV 65 | 65-inch 4K touchscreen | Flagship living-room platform |
| MyTV 75 | 75-inch 4K touchscreen | Collaboration and entertainment |
| MyTV 86 | 86-inch 4K touchscreen | Large conference environments |

All models share the same MyOS applications, voice experience, privacy principles and MyCloud integration.

## Industrial Design

MyTV is designed as a unified premium appliance rather than an assembly of externally connected components.

- Precision aluminum chassis with a graphite or natural titanium finish.
- Commercial-grade 4K display with anti-glare, anti-fingerprint touchscreen glass.
- Slim, symmetrical bezels.
- Integrated wide-angle camera with physical privacy shutter.
- Concealed far-field microphone array with hardware mute.
- Integrated stereo speakers and acoustic chambers.
- Rear-accessible computing module and replaceable NVMe storage.
- Concealed internal wiring and integrated power supply.
- Standard VESA mounting.
- Optional tabletop and height-adjustable floor stands.
- Matching wireless keyboard, touchpad and voice remote.

One enclosure. One power connection. One coherent experience.

## Hardware Architecture

The following specifications represent proposed production targets, subject to engineering validation.

| Component | Target specification |
|---|---|
| Display | Commercial-grade 4K UHD, 3840 × 2160 |
| Panel technology | IPS or equivalent high-quality wide-viewing-angle panel |
| Touch | 20-point or greater multitouch; optical bonding where practical |
| Surface | Anti-glare, anti-fingerprint protective glass |
| Compute | Replaceable ARM64 MyCore system-on-module |
| Processor | Qualcomm QCS8550 candidate; alternative ARM64 platforms under evaluation |
| GPU | Integrated hardware-accelerated graphics |
| AI accelerator | Integrated NPU or onboard dedicated accelerator |
| Memory | 16GB standard / 32GB Pro |
| Storage | Replaceable 512GB / 1TB NVMe SSD |
| Security | Discrete hardware TPM 2.0; secure boot support |
| Camera | Integrated 4K wide-angle camera, approximately 110–130° field of view |
| Camera privacy | Physical shutter |
| Microphone | Integrated 6–8 microphone far-field array |
| Microphone privacy | Hardware microphone disconnect and status indicator |
| Audio | Integrated premium stereo speaker system |
| Wireless | Wi-Fi 6E or Wi-Fi 7; Bluetooth 5.x |
| Wired network | Gigabit Ethernet or greater |
| HDMI | Multiple 4K-capable inputs with CEC where supported |
| USB-C | Display, touch-data and peripheral connectivity where supported |
| USB-A | Storage and accessory connectivity |
| Broadcast | Optional region-specific tuner |
| Power | Integrated power supply and standby management |
| Cooling | Integrated low-noise thermal management |
| Accessories | Wireless keyboard, touchpad, voice remote and optional stylus |
| Mounting | VESA-compatible wall and stand mounting |

## MyCore Computing Architecture

MyCore is the proposed replaceable computing platform inside MyTV.

The module consolidates the ARM64 processor, memory, graphics, AI acceleration, hardware security and storage interfaces into a serviceable internal assembly.

A dedicated carrier board integrates MyCore with the display, touchscreen controller, camera, microphone array, audio system, power management and external connectivity.

The display and computing electronics are engineered as one system while remaining independently serviceable.

Compatible future computing modules may allow performance upgrades without replacing the entire display.

## Manufacturing Architecture

MyTV is designed for production through a qualified display OEM/ODM manufacturing partner.

The manufacturing partner is responsible for mechanical engineering, display sourcing, PCB production, hardware integration, assembly, calibration, electrical safety and factory quality assurance.

The MyTV development team retains control over:

- MyOS and its application ecosystem.
- System security architecture.
- Voice processing and AI orchestration.
- MyCloud infrastructure.
- Device provisioning authorization.
- Production firmware trust anchors.
- Firmware signing and release approval.
- Application distribution and signing.

MyTV does not depend on the manufacturer's operating system, advertising platform, account infrastructure or remote administration services.

## MyOS Software Stack

| Layer | Components |
|---|---|
| Operating system | MyOS Linux, ARM64 |
| Linux foundation | Maintained Debian-based system with hardware-specific board support |
| Compositor | Labwc / wlroots-based Wayland foundation |
| User interface | MyOS native responsive interface |
| UI framework | Qt Quick / QML candidate |
| System services | Rust and C++ |
| Input | Multitouch, remote, keyboard, mouse and voice |
| Audio | PipeWire + WebRTC acoustic echo cancellation |
| Multimedia | GStreamer / FFmpeg with hardware acceleration where supported |
| Security | PCR-bound LUKS, signed A/B OTA, nftables, AppArmor |
| Communication | Matrix Rust SDK, Conduit-compatible homeserver |
| Encryption | Matrix-supported end-to-end encryption |
| Speech recognition | Whisper Small INT8 or validated equivalent |
| Intent classification | MiniLM-L6 |
| Local language model | Gemma 2 2B IT INT4 or validated equivalent |
| Speech synthesis | Piper |
| AI acceleration | Hardware-specific inference runtime |
| Agent orchestration | Local capability-controlled MyAgent service |
| Cloud infrastructure | MyCloud |

MyOS provides a consistent interface and application experience across MyPhone, foldable tablets, convertible tablet PCs and MyTV.

Platform-specific hardware and security layers remain independently maintained.

## Voice Pipeline

All supported system functions are accessible through the **Hey MyTV** wake word.

A hybrid intent architecture targets sub-second responses for common commands, while a local language model handles more complex requests.

Core voice recognition and intent processing run on-device. Raw microphone audio is not sent to cloud services by the core voice pipeline.

Optional external AI agents operate only under configured user permissions.

    [ You   ] "Hey MyTV, play my Venice photos."
    [ MyTV  ] Finds the appropriate authorized media source and begins playback.

    [ You   ] "Hey MyTV, start retro multiplayer with Alex."
    [ MyTV  ] Creates a Netplay session and sends an encrypted invitation.

    [ You   ] "Hey MyTV, join the 2pm call."
    [ MyTV  ] Opens the scheduled conference and presents the camera and microphone controls.

    [ You   ] "Hey MyTV, switch to HDMI 2."
    [ MyTV  ] Changes the active display input.

    [ You   ] "Hey MyTV, workstation mode."
    [ MyTV  ] Opens the MyOS desktop environment.

Voice commands are subject to the user's permissions, device state and applicable security policy.

## Three Native Operating Environments

### Television

A refined ten-foot interface optimized for entertainment, local media, voice navigation and remote control.

Large application tiles, clear typography and unobtrusive controls create a focused experience without advertising or promoted content.

### Conference

A dedicated communication and collaboration environment with integrated camera, far-field audio, screen sharing and interactive touch controls.

Supports individual calls, group conferences, presentations and shared documents.

### Workstation

A complete Linux desktop environment optimized for touchscreen, keyboard and mouse interaction.

Supports resizable application windows, browser-based productivity, documents, file management and intelligent assistance.

Switch between environments without restarting the device.

## Touch Intelligence

MyTV combines touch, voice, remote and desktop controls within one operating system.

The interface adapts according to the active environment and input method.

- Remote navigation uses large focusable controls.
- Touch navigation supports direct manipulation, scrolling, zooming and supported multitouch gestures.
- Workstation mode provides precision controls, resizable windows and keyboard shortcuts.
- Voice navigation remains available throughout the operating system.
- MyPhone can act as a remote control, keyboard or supported game controller.

## Native Applications

### TV

Live television through supported broadcast tuners, HDMI sources and IPTV streams.

Designed for large-screen navigation by voice, touch or remote.

Integrated input management keeps MyOS available when switching between supported external devices. HDMI-CEC is supported where compatible.

### Media

A unified offline-first library for audio, video, photographs and documents.

Three access tiers provide a consistent experience across local and remote sources.

| Tier | Source | Function |
|---|---|---|
| 1 | USB and internal storage | Local media discovery, indexing and playback |
| 2 | Local network | Authenticated access to authorized device libraries |
| 3 | MyCloud | Client-side encrypted media synchronization |

Browse, search and play content through a single interface regardless of storage location.

### Games

Two complementary gaming modes provide local and cross-device entertainment.

| Mode | Function |
|---|---|
| Solo Retro | Local retro gaming using supported emulation platforms |
| Play Together | RetroArch Netplay multiplayer with encrypted invitations |

Each participating device renders supported multiplayer games locally, synchronizing game inputs and applicable session state.

Touch, USB, Bluetooth and compatible MyPhone controller inputs are supported where appropriate.

### Conference

Integrated video communication built around Matrix.

- End-to-end encrypted calls using supported Matrix calling implementations.
- Integrated wide-angle camera.
- Far-field microphone array and acoustic echo cancellation.
- Hardware camera and microphone privacy controls.
- Screen sharing and presentation tools.
- Calendar integration.
- Voice-operated meeting navigation.
- Supported MyPhone-to-MyTV call handoff.

Conference controls are available by voice, touchscreen, remote, keyboard and mouse.

### Browser

A hardened Chromium-based browser optimized for both television and desktop use.

Provides large-screen navigation, configurable privacy protections, DNS-over-HTTPS and hardware-accelerated video playback where supported.

The browser automatically adapts to the active MyOS operating environment.

### MyAgent

The system-wide intelligent orchestration layer.

MyAgent controls native applications, searches authorized local content, manages playback, coordinates supported device interactions and executes approved system actions.

Optional MyCloud-enabled external agents include Muse, Astra, Sonar and Opus, subject to service availability and user authorization.

Core device functions remain available without external AI services.

### Settings

A unified control center for:

- Display and touchscreen calibration.
- Audio and microphone configuration.
- Wi-Fi and network connectivity.
- External inputs.
- Paired devices and accessories.
- User and guest profiles.
- Camera and microphone privacy.
- Presence detection preferences.
- Storage management.
- MyCloud enrollment.
- Security status and software updates.

All supported settings are accessible by voice and conventional input.

## Cross-Device Continuity

MyTV participates in the wider MyOS ecosystem.

- Display photographs and videos from authorized MyPhone devices.
- Transfer supported calls between personal and shared displays.
- Use MyPhone as a remote control or wireless keyboard.
- Share documents and presentations.
- Resume supported media sessions.
- Play compatible cross-device multiplayer games.
- Synchronize eligible content and settings through MyCloud.

Local-network functionality does not require a MyCloud subscription.

Personal data is only exposed to shared displays through appropriately scoped user authorization.

## Security Model

MyTV is a shared-room device. Its security is designed for that environment.

### Hardware Root of Trust

An onboard discrete TPM 2.0 protects supported device secrets and seals disk encryption keys against the intended measured boot configuration.

Removing the SSD does not itself provide access to the protected decryption key.

### Verified Boot

Production firmware is designed around an authenticated boot chain anchored in protected hardware trust configuration.

The MyTV development team retains authority over production firmware signing and accepted trust anchors.

### Signed A/B OTA Updates

Updates are installed to a standby system partition.

The update mechanism supports rollback to the previous working system when update validation or startup fails.

### Application Sandboxing

Application confinement and system permissions restrict access to files, devices and network resources.

Production devices use default-deny inbound network policies. General-purpose remote administration services are disabled unless explicitly enabled through an authorized maintenance process.

### Physical Privacy Controls

Integrated hardware controls allow users to physically obstruct the camera and disconnect the microphone array.

Visible indicators communicate camera and microphone availability.

### Secure Manufacturing

Production requirements include controlled component sourcing, approved firmware, restricted debug interfaces, documented provisioning and independent hardware validation.

The manufacturing partner does not possess production firmware signing private keys.

### No Wallet Keys or Biometrics

MyTV is not a personal cryptographic wallet or biometric identity repository.

Personal wallet keys and biometric templates remain on designated personal devices and never become part of the shared MyTV environment.

## MyCloud Subscription

MyTV is fully functional for core local use without an account.

One optional MyCloud subscription covers supported internet-dependent services across every enrolled device.

| Feature | Without subscription | With MyCloud |
|---|---|---|
| Local media | Included | Included |
| Voice control | Included | Included |
| Touchscreen and workstation | Included | Included |
| Retro gaming | Included | Included |
| Local-network casting | Included | Included |
| Matrix communication services | — | Included |
| Encrypted media synchronization | — | Included |
| Internet Netplay relay | — | Included |
| Encrypted settings backup | — | Included |
| MyCloud App Store | — | Included |
| External agent orchestration | — | Included |
| Firmware updates | Public distribution | MyCloud CDN |

MyCloud App Store retains the 80/20 developer revenue-sharing model.

Core device functionality, local intelligence and essential security updates are not contingent on a subscription.

## Repairability and Longevity

MyTV is designed to remain useful beyond the normal lifecycle of consumer smart televisions.

Serviceable components include:

- Computing module.
- NVMe storage.
- Camera assembly.
- Audio assembly.
- Wireless connectivity module.
- Power supply.
- Supported display and touchscreen assemblies.

The objective is to extend the useful life of the product through software maintenance, hardware repairs and compatible component upgrades.

## Development Status

MyTV is a proposed integrated hardware and software platform under development.

Production specifications, processor selection, manufacturing partners, regulatory certifications and performance targets remain subject to engineering validation.

**MyTV — Entertainment. Communication. Computing. Without compromise on user control.**







<!--
**The World's First Voice Operated Agentic TV Platform**

MyTV is a cutting edge, voice first television system powered by open source Linux and AI agents. Designed for secure and intelligent control over media, communication, and productivity.

<img width="1536" height="1024" alt="MyTV3" src="https://github.com/user-attachments/assets/f581b328-6460-4de4-bac6-81a3e982b47d" />
<img width="1536" height="1024" alt="MyTV" src="https://github.com/user-attachments/assets/528d71ee-1d85-44f1-9471-999271d4f79d" />
<img width="1536" height="1024" alt="nec1" src="https://github.com/user-attachments/assets/8bf0feb4-616b-48e6-b33e-157b502dde6c" />
<img width="1536" height="1024" alt="nec2" src="https://github.com/user-attachments/assets/3b2c9893-8847-40ab-a519-5533d6376a10" />


<img width="1536" height="1024" alt="0MyTV" src="https://github.com/user-attachments/assets/4212fa61-4732-43a6-8bf4-f0247155c5d0" />
<img width="1536" height="1024" alt="0MyTV2" src="https://github.com/user-attachments/assets/c84f0943-38eb-49aa-a00f-9cf771c3883a" />
<img width="1672" height="941" alt="MyOS" src="https://github.com/user-attachments/assets/0a0a91e5-a15a-42c6-b9ca-15099b666ec9" />



## What Makes MyTV Different

Most smart TV platforms are streaming front-ends with a voice assistant bolted on. MyTV is architected the other way around — voice control and local AI are the foundation, and everything else is built on top.

- **Everything by voice** — Every function, across every app, is accessible through a single wake word. Common commands respond in under one second, entirely on-device.
- **Truly offline-first** — Local media, retro gaming, and voice control work with no internet connection and no account. The cloud unlocks additional capabilities for users who want them; it is never a requirement for core function.
- **End-to-end encrypted communication** — Video calls are encrypted client-to-client via Matrix. The server relays signalling only and cannot see call media. No third-party has access to your conversations.
- **Privacy by architecture** — No telemetry. No behavioural data collection. No advertising infrastructure. The hardware TPM seals your disk encryption key against your verified boot chain — your data stays on your device.
- **One device, three rooms** — Switch between TV, conference station, and workstation by voice. The hardware handles all three without compromise.

---

## Hardware Stack

| Component          | Specification                                                              |
|--------------------|----------------------------------------------------------------------------|
| **Compute**        | Raspberry Pi 5 (8GB)                                                       |
| **AI Accelerator** | Hailo-8L 13 TOPS NPU (USB3)                                                |
| **Storage**        | 256GB NVMe SSD                                                             |
| **Security**       | Infineon SLB9670 Hardware TPM 2.0                                          |
| **Camera**         | Leopard Imaging LI-IMX179-USB-130H-CONN · 8MP · 130° FOV · USB3 UVC        |
| **Microphone**     | Blue Yeti Nano (fixed install) · Rode Wireless ME (large room / body-worn) |
| **Displays**       | Sharp / NEC M, MA, P Series large-format commercial displays               |
| **Keyboard**       | Man & Machine · Rii wireless                                               |
| **Enclosure**      | Argon ONE V3                                                               |

---

## Software Stack

| Layer             | Components                                                                                                                      |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------|
| **OS**            | Raspberry Pi OS Bookworm 64-bit                                                                                                 |
| **Compositor**    | Labwc (wlroots-based Wayland)                                                                                                   |
| **Audio**         | PipeWire + WebRTC AEC                                                                                                           |
| **Security**      | PCR-bound LUKS full-disk encryption · Signed A/B OTA updates · nftables default-deny firewall · AppArmor application sandboxing |
| **Communication** | Matrix Rust SDK · Conduit homeserver · Olm/Megolm E2EE                                                                          |
| **AI Pipeline**   | Whisper Small INT8 (Hailo-8L NPU) · MiniLM-L6 intent classifier · Gemma 2 2B IT INT4 · Piper TTS                                |

---

## Voice Pipeline

All system functions are accessible through the **Hey MyTV** wake word. A hybrid intent architecture keeps common commands under one second, with the full language model available for complex and conversational queries. All inference runs on-device. No audio is sent to any server.

```
[ You   ] "Hey MyTV, play my Venice photos."
[ MyTV  ] Finds and streams from the best available source automatically.

[ You   ] "Hey MyTV, start retro multiplayer with Alex."
[ MyTV  ] Hosts a Netplay session → sends Alex a game invitation via encrypted message.

[ You   ] "Hey MyTV, join the 2pm call."
[ MyTV  ] Activates camera and room audio → joins the Matrix E2EE conference room.

[ You   ] "Hey MyTV, switch to HDMI 2."
[ MyTV  ] Sends CEC command → activates cable input → voice pipeline stays live on all inputs.
```

---

## Native Applications

### 📺 TV
Live television via built-in tuner or IPTV streams. Optimised for 10-foot large-screen navigation by voice or remote. HDMI-CEC input switching lets you call MyTV back from any input at any time — say "Hey MyTV, come back" from cable, satellite, or any connected device.

### 🎵 Media
A unified, offline-first media library covering audio, video, photos, and documents in a single voice-searchable collection. Three-tier encrypted access scales from fully local to fully cloud-synced:

- **Tier 1 — USB** · Plug in a drive. Auto-indexed in under 30 seconds. Always available, no network required.
- **Tier 2 — Local network** · Paired devices on the same Wi-Fi serve their on-device libraries live over an encrypted, authenticated connection. Browse and stream as if it were local.
- **Tier 3 — MyCloud** · Your synced library is accessible from anywhere with an internet connection. Client-side encrypted before upload — the server holds only ciphertext.

### 👾 Games
Two clean, non-overlapping gaming modes — no setup complexity, no third-party accounts required.

| Mode              | How it works                                                                                                                                                                                                       |
|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Solo Retro**    | RetroPie + EmulationStation on-device. NES through PlayStation 1 at 1080p upscaled. USB and Bluetooth gamepad support. No networking required.                                                                     |
| **Play Together** | RetroArch Netplay cross-device multiplayer. Each player's device renders the game locally — only controller input is synchronised, not video. Session invitations travel through your encrypted messaging channel. |

### 🎥 Conference
End-to-end encrypted video calling built on the Matrix protocol. 1:1 calls use Olm encryption. Group calls use Element Call with Megolm encryption. The server relays signalling only — call media is never visible to any intermediary. CalDAV calendar integration enables automatic meeting join by voice.

### 🌐 Browser
Chromium in a TV-optimised shell with VP9 forced for YouTube 4K hardware decode. uBlock Origin and Privacy Badger pre-installed. DNS-over-HTTPS. Switches automatically to a standard desktop layout in Workstation mode. Designed for voice and remote navigation at comfortable viewing distance.

### ⚙️ Settings
Wi-Fi, display calibration, audio, user profiles, paired device management, presence detection controls, and system updates. Fully voice-accessible.

---

## Security Model

MyTV is a shared room device. Its security is calibrated for that environment — hardened without overreaching, honest about its boundaries.

- **Hardware root of trust** — The Infineon SLB9670 TPM 2.0 seals the LUKS disk encryption key against your verified boot chain. Removing the NVMe SSD and connecting it to a different machine does not yield the decryption key.
- **Verified boot** — Every boot stage is verified against the next. OTA packages are signed by a dedicated key held in an HSM under a multi-party quorum — no single person can produce a valid firmware update.
- **Signed A/B OTA updates** — Updates write to the standby partition. A failed update always leaves the previous working partition available. Users never lose a working system.
- **Application sandboxing** — AppArmor profiles restrict every media, conference, and gaming application to declared paths and resources. nftables default-deny inbound firewall. No SSH, no VNC, no Telnet in production firmware.
- **No wallet keys, no biometrics** — MyTV holds no cryptographic wallet keys and no biometric data. It never has, by design. These belong to personal devices and never traverse a shared room device.

---

## MyCloud Subscription

MyTV is fully functional with no account. The MyCloud subscription unlocks internet-dependent services at a single flat rate, covering all features across all your enrolled devices.

| Feature                                       | Without subscription | With MyCloud subscription |
|-----------------------------------------------|----------------------|---------------------------|
| Local media, voice control, retro gaming      | ✅                   | ✅                        |
| Screen cast and local network features        | ✅ Local network     | ✅                        |
| Matrix E2EE video calling (1:1 and group)     | —                    | ✅                        |
| MyCloud media sync (client-side E2EE)         | —                    | ✅                        |
| Cross-device Netplay via internet relay       | —                    | ✅                        |
| Encrypted settings and profile backup         | —                    | ✅                        |
| MyCloud App Store (80/20 revenue split)       | —                    | ✅                        |
| Agent Orchestrator (Muse, Astra, Sonar, Opus) | —                    | ✅                        |
| OTA updates via MyCloud CDN                   | Public repository    | MyCloud CDN               |

See [MyCloud](https://github.com/ccnfac/MyCloud) for more info.

---

<!--
## Key Features

- **Voice Interface**: Voice model enabling full voice control
- **Agent Architecture**: Action Agents handle diverse workflows
- **Multi-Mode Use**: Media center, conference station, and workstation all in one


## Hardware Stack

| Component                      | Description                               |
|--------------------------------|------------------------------------------ |
| **Camera**                     | Leopard Imaging LI-IMX179-USB-130H-CONN   |
| **Processor**                  | Raspberry Pi                              |
| **Audio Input**                | Yeti Nano Dual USB / Rode Wireless ME     |
| **Keyboard Options**           | Man & Machine keyboard / Rii wireless     |
| **Displays**                   | Sharp / NEC Display                       |


## Software Stack

- **OS**: Linux
- **Security**:
  - Secure Web Browser
- **Core Apps**:
  - TV
  - Media
  - Retro Games
  - Conference
  - Browser
  - Settings
- **Utilities**:
  - Built-in tuner
  - Parsec

## Apps Overview

### 📺 TV
- Core app for watching live television via tuner or IPTV streams.   
- Optimized for large-screen navigation with voice or remote control.  


### 🎵 Media
- Local and network-based media playback (music, videos, photos).  
- Unified media library with intelligent voice search.  


### 👾 Retro Games
- Emulator hub powered by RetroPie.  
- Preloaded with classics and supports adding custom ROMs.  
- Multiplayer support via Wi-Fi and mesh gaming.  


### 🎥 Conference
- Video conferencing solution.  
- Integrates with camera and microphone hardware.  
- Voice-controlled meeting join/start.  


### 🌐 Browser
- Secure, privacy-focused web browser.  
- Designed to make streaming services feel like native TV apps.  
- Full-screen optimized for remote and voice input.  


### ⚙️ Settings
- Control over Wi-Fi, display, sound, user accounts, and system updates.  
- Voice-enabled for accessibility.  
- Includes profile controls and privacy options.  


## Voice Workflow Orchestration

All system functions are accessible by voice through our agentic system:

```plaintext
[ You: ] "Open Retro Games"  
[ Agent: ] "Launching RetroPie Emulator..."  
[ You: ] "Switch to video conference"  
[ Agent: ] "Starting Meet session with camera and mic..."  
[ You: ] "Stream screen to living room TV"  
[ Agent: ] "Broadcasting via VNC to connected Sharp 4K display"
```

## Compatible Models

M Series Large Format Displays:

M431-2
M501-2
M551-2
M651-2
M751
M751-AVT3
M861
M861-AVT3
M981
M981-AVT3

MA Series Large Format Displays:

MA431
MA431-IR
MA431-MPi4E
MA431-PT
MA551
MA551-IR
MA551-MPi4E
MA551-PT

P Series Large Format Displays:

P435
P435-IR
P435-MPi4E
P435-PT
P495
P495-IR
P495-MPi4E
P495-PT
P555
P555-IR
P555-MPi4E
P555-PT
-->
