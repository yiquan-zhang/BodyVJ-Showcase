# BodyVJ

**A real-time interactive visual experience driven by human movement, gestures, and audio.**

BodyVJ is an experimental visual instrument exploring how a person's movement and sound can become expressive, real-time visual effects. It combines browser-based body tracking, a 3D graphics pipeline, and audio-reactive systems to create an immersive performance-oriented experience.

**Live interactive portfolio:** [www.stevinair.com](https://www.stevinair.com) — experience the project through the existing personal showcase site.

> This repository is a public project showcase. It intentionally does not contain the full application source code, private development history, local recordings, credentials, or internal working files.

## Project highlights

- **Body-driven visuals** — uses pose, hand, and face landmark tracking to drive an articulated visual character and related effects.
- **Audio-reactive effects** — analyzes microphone or user-selected local audio in the browser to influence visual energy, particles, fire, smoke, and lighting.
- **Real-time 3D rendering** — uses Three.js and WebGL-based rendering techniques for the visual stage.
- **Interactive performance tools** — includes experimental camera, gesture, phone-pairing, calibration, and visual-control workflows.
- **Local-first prototyping** — camera and audio processing are designed to run in the browser during local use; debug recordings are stored locally by the development workflow.

## Technology

- JavaScript, HTML, and CSS
- Three.js / WebGL
- MediaPipe Pose, Hands, and Face Mesh
- Web Audio API
- Browser camera and media APIs

## Development status

BodyVJ is an evolving prototype and research project, not a production-ready hosted service.

Some workflows remain experimental. In particular, phone-assisted calibration and orientation mapping require further real-device validation. The sign-in interface is currently a demonstration and is not connected to a production authentication provider.

Performance depends on the device, browser, camera, and graphics hardware. Automated tests and simulated inputs do not replace testing with real people, cameras, and performance environments.

## Privacy and data handling

The intended local prototype processes camera frames and audio in the browser. The project documentation describes local debug recording workflows; recordings are not automatically uploaded to this showcase.

Do not submit private recordings, personal calibration exports, device identifiers, credentials, or other sensitive information in public issues or pull requests.

## Scope of this repository

This repository contains the public-facing project description and showcase information only. The full development repository remains private. No source-code license is granted by this showcase unless a specific file or asset includes its own license notice.

Third-party assets may have separate licenses and attribution requirements. Their terms remain applicable and are not replaced by this project's description.

## Contact and updates

For project updates, demos, or collaboration enquiries, use the public links on the maintainer's GitHub profile.

---

*Built as an independent exploration of AI-assisted creative coding, computer vision, real-time graphics, and interactive media.*
