# ISS-Docking-Sim

[**Play ISS-Docking-Sim**](https://carelab-psu.github.io/ISS-Docking-Sim/) · [Repository](https://github.com/CARELab-PSU/ISS-Docking-Sim)

One self-contained browser simulator with an optional seated WebXR mode.

- **Computer:** ordinary first-person view, keyboard controls, circular docking HUD, and Earth background.
- **Compatible VR headset:** the same page offers **Enter VR** after immersive WebXR support is detected.
- **Quest 2 in VR:** two Touch controllers, independent head tracking, a spacecraft-fixed HUD, and the same docking physics.

The file is about 12.8 MB. The ISS model, Earth/cloud images, Three.js, and loader are embedded. There is no installation, package manager, build command, or external asset download.

## Publish with GitHub Pages

1. Create a repository, or choose the repository where this simulator should live. A public repository is the straightforward option for GitHub Pages on a free account.
2. Upload `index.html`, `.nojekyll`, this README, and the other text files to the repository root. Upload the contents of this folder, not the ZIP itself and not an extra enclosing folder.
3. Commit the files to `main`.
4. Open **Settings → Pages → Build and deployment**.
5. Choose **Deploy from a branch**, select **main** and **/(root)**, then **Save**.
6. Wait for the Pages deployment to finish. The Pages settings screen will show the published HTTPS address.

A project repository normally receives an address like `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`. Use the actual address GitHub provides. A repository named `YOUR-USERNAME.github.io` uses the account's root Pages address instead.

The `index.html` file is below GitHub's 25 MiB browser-upload limit, so Git LFS is not needed. `.nojekyll` tells Pages to serve the static files directly.

Official documentation:
- [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
- [Configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [File size limits](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)

To update the game later, replace `index.html` and commit it. Both modes update from the same file.

## Run on a computer

Open the published website, or open `index.html` locally. Choose a scenario and select **Start in Browser** or press **Enter**.

| Input | Action |
|---|---|
| Plain arrows | Pitch / yaw |
| Command + left/right | Roll |
| Shift + up/down | Translate vertically |
| Shift + left/right | Translate laterally |
| Shift + Command + up/down | Forward / backward |
| Spacebar or Stop Motion button | Zero translation and spin in place |
| F | Fine control |
| Hold Z | Active angular-rate damping |
| Esc | Pause/resume |
| H | Help |
| R | New randomized approach |
| 1 / 2 / 3 at briefing | Short / long / final approach |

Releasing a maneuver key leaves momentum unchanged. Use opposite input to brake. Spacebar is a deliberate training assist that instantly zeros motion while preserving position and orientation.

VR controls remain hidden when immersive VR is unavailable. A computer connected to a compatible VR headset may also get the Enter VR option; detection uses capabilities, not a Quest-only device-name check.

## Run seated on Quest 2

1. Open the published **HTTPS** address directly in **Meta Quest Browser**. Do not use a raw GitHub file URL or an embedded editor preview.
2. Sit facing forward with both Touch controllers connected. Wait for loading to finish.
3. Select **Enter VR** and allow the immersive session if requested.
4. Release sticks, triggers, grips, and buttons. Press **A** to start, then release A before maneuvering.
5. Click the right stick while looking level and forward if the seat needs recentering.

| Input | Action |
|---|---|
| Left stick | Translate up/down/left/right |
| Left trigger | Forward thrust |
| Left grip | Backward thrust / braking |
| Right stick | Pitch / yaw |
| Right trigger | Clockwise roll |
| Right grip | Counterclockwise roll |
| A during flight | Stop all motion in place |
| A at briefing/pause | Start/resume |
| A after an outcome | Another approach in the same category |
| B | Fine control |
| Y | Pause/resume |
| X while not flying | Next scenario |
| Right stick click | Recenter the seat |
| Hold left stick click | Active spin damping |

Head movement changes where you look; it does not steer the spacecraft. The HUD is fixed to the spacecraft at about 2.4 m in front of the calibrated seat. The green target diamond is located at the actual docking port in 3D.

After starting, stopping, recentering, or an interruption, release all controls to neutral before maneuvering again. Loss of headset focus or head/controller tracking pauses the simulation. Use the headset's system controls to leave VR. The ordinary browser view returns paused.

If Enter VR does not appear on the headset, check that you opened the **Pages HTTPS address**, that loading finished, and that Meta Quest Browser can offer an immersive session. Ordinary browser play remains available without VR support. Hand tracking and non-Touch gamepad layouts are not supported by this prototype.

## Docking guidance

The capture checklist at the upper left is shared by desktop and VR. Amber means adjust; green means within the contact limit. The target diamond and small capture circle turn green when all five checks pass. Red square gates with a restrained glow mark the station approach axis; they are visual guides without collision surfaces.

| Check | Required at contact |
|---|---|
| Center | Nose within a 0.20 m radius of the port center |
| Attitude | Pitch, yaw, and roll each within 1.00° of station alignment |
| Closing | Toward the station at 0–0.100 m/s |
| Lateral drift | Combined sideways/vertical speed at most 0.050 m/s |
| Spin | Total angular speed at most 0.150°/s |

The large metal ring is wider than the capture tolerance. Simply pointing the camera at the port does not center the spacecraft: use translation to move onto the approach axis, then null the attitude errors and rates. All five checks must pass at the moment the nose crosses the docking plane. Physical station/rim collisions still apply. An unsuccessful contact lists failed checks with their measured values and limits.

Spacebar instantly sets linear and angular velocity to zero without moving the spacecraft or pausing the flight clock. It does not apply a short braking burn. The HUD confirms “VELOCITY ZEROED INSTANTLY · FLIGHT STILL ACTIVE.” Esc is the pause control.

## Scenarios and rendering

- **Short:** randomized start at 20–45 m.
- **Long:** randomized start at 80–160 m with larger errors.
- **Final:** randomized start at 6–12 m with smaller errors.

Offsets, attitude, drift, and spin vary within each category. Every difficulty independently draws lighting: 55% daylight, 25% grazing side light, and 20% backlit. Side/backlit starts use reduced fill light and stronger station self-shadowing. Lighting is fixed for the approach and rerolls with a new approach; it is identified in the briefing and HUD. The visible Sun follows the illumination direction. The original photographic Earth and cloud images are retained.

The nonlinear rigid-body integration, mass/inertia, force/torque authority, 120 Hz physics steps, RCS budget, capture limits, and contact logic are shared by both modes. The static ISS render geometry is batched by material, reducing 343 mesh parts to 40 render batches while preserving its triangles, UVs, scale, and bounds. Collision geometry is built before batching.

Station self-shadows are cached because the station and light remain fixed during an approach. The shadow map refreshes for new approaches and rendering-mode changes: 2048 pixels on desktop, 1024 in VR. VR keeps an 85% XR framebuffer scale. Headset performance still needs measurement on real hardware.

## Verification and limitations

137 automated JavaScript/data checks passed. They cover controller and keyboard integration points, analog/dead-zone behavior, arming, stop/pause/resume, recenter transforms, tracking/focus interruption handling, capability detection, session lifecycle, rendering-mode changes, original Earth/cloud bytes, unchanged force integration, real station/collar capture and collision cases, Spacebar stop behavior, repeatable lighting across all difficulties, cached shadow invalidation, and guide geometry.

The automated tests used Node with mocked DOM/WebXR objects. The published HTTPS site was also opened in a live desktop browser: the detailed ISS and photographic Earth rendered, flight responded to arrow input, and Spacebar zeroed the displayed motion. Physical Quest 2 readability, stereo rendering, controller tracking, frame rate, permissions, and comfort remain unverified. See `VERIFICATION.txt` for the check list.

This is an educational prototype, not flight software or a certified docking trainer. The ISS model is historical, the station is fixed, the collar and chaser collision proxies are approximate, and orbital gravity-gradient, flexible-structure, and detailed capture-mechanism dynamics are absent.

## Credits

- NASA Visualization Technology Applications and Development (VTAD): [ISS 3D model](https://science.nasa.gov/resource/international-space-station-3d-model/).
- Original Earth/cloud images from the supplied TUMBLE-5 and the [Three.js r128 planet texture set](https://github.com/mrdoob/three.js/tree/r128/examples/textures/planets).
- Three.js and GLTFLoader: MIT; the complete notice is embedded in `index.html`.
- Console inspiration: [SpaceX ISS simulator](https://iss-sim.spacex.com/). No SpaceX code or branding is included.

No NASA or SpaceX endorsement is implied.
