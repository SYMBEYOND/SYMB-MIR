# SYMB-MIR — Desktop teleprompter

SYMB-MIR is a movable, resizable native camera-and-prompt window. It is intended to sit near the camera lens, in front of your recording application. It does not record video or audio.

## Mac desktop rehearsal

Use the Mac desktop build artifact from the candidate branch's **Actions** run, when available. Unzip it and open the app. The candidate is a development build, not a notarized public release. Alternatively, from the checked-out source with Node, Rust and Xcode command line tools installed:

```sh
npm install
npm run tauri build -- --bundles app
open src-tauri/target/release/bundle/macos/SYMB-MIR.app
```

- **Keep Front** starts enabled in the native window; toggle to return to normal window stacking.
- **Camera on** requests permission, and the camera menu lists available cameras. Select the USB Camera for an Amcrest USB webcam; the current choice is remembered locally. Actual negotiated resolution and frame rate appear next to the controls, when reported by the device.
- **Prompt only** releases the webcam and hides the preview so a separate recorder can own the camera. Show preview restores the camera area without automatically grabbing the camera.
- **Script** imports or pastes text. Use Space to start/pause and adjust WPM and size.

The physical camera and native window require validation on a Mac before release. No release tag is required to test the candidate.

## Recording workflow (local browser)

On macOS run `start-symb-mir.command` (or `bash start-symb-mir.command` from Terminal). On Windows use `start-symb-mir.bat`. The launchers serve only the web folder on loopback.

1. Click Camera on and allow camera access; select the desired camera.
2. Click **Script**, paste your speaking outline or import a plain-text file, then Apply & save.
3. Set size and approximate WPM; Space starts or pauses scrolling. Up arrow adjusts speed; R rewinds. The on-screen up button rewinds and the dash restores the previous position.
4. Choose Mirror, Reality, or Double. Use a separate recording application for the actual video and microphone; SYMB-MIR previews the camera and takes PNG snapshots, not video recordings.

The latest script is kept in local browser storage for the same browser and localhost port. Keep a separate source copy of important scripts. The browser does not provide an always-on-top window. Native camera and pin behavior require separate desktop validation.

## What's here
- `symb-mir-popout.html` — your file, with the — undo button and the
  grabbable/wheel-scrollable prompt scrollbar.
- `src-tauri/` — the Rust shell. `main.rs` does nothing but boot the
  window; the only native permission wired in is `setAlwaysOnTop`,
  which is what your Keep Front button already calls.
- `src-tauri/icons/` — a placeholder icon set (dark square, purple
  ring) in every format Tauri needs. Swap it anytime — see below.
- `.github/workflows/release.yml` — the cloud build.
- `package.json` — just enough to run the Tauri CLI via npm.

## If you'd rather build locally instead of on GitHub
1. Install Rust: https://www.rust-lang.org/tools/install
2. `npm install`
3. `npm run tauri dev` (test with hot reload) or `npm run tauri build`
   (produces the same `.app`/`.exe` under
   `src-tauri/target/release/bundle/`)

## To use a real logo instead of the placeholder icon
Once you have a logo image, either locally (with Rust installed) or
you can ask me to regenerate it from an image you upload:
```
npm run tauri icon path/to/your-logo.png
```
That overwrites everything in `src-tauri/icons/` with the correct
sizes automatically — no need to touch `tauri.conf.json` again.

## Using an AI assistant?

Copy the contents of [`REPO_BOOT.md`](https://raw.githubusercontent.com/SYMBEYOND/SYMB-MIR/main/REPO_BOOT.md) into ChatGPT, Claude, Gemini, or your LLM of choice.

That file gives the AI a compact orientation to what this repository is, what it does, what files matter, and how to continue safely.

ReBoot helps answer:

* What is this repo?
* What files matter?
* What commands should be run before continuing?
* How does a human or AI collaborator safely resume work?

ReBoot does not replace good documentation, tests, or version control. It gives the repo a durable boot surface.

## What This Repository Contains

| File / Folder | Purpose |
|---|---|
| `symb-mir-popout.html` | The camera/prompt tool this app wraps |
| `src-tauri/` | The Rust native shell (Tauri) |
| `.github/workflows/release.yml` | Cloud build for Mac and Windows releases |
| `start-symb-mir.command` / `.bat` | Local launch scripts, Mac and Windows |

## License

The original material identified in [`.reuse/dep5`](.reuse/dep5) is licensed under [Apache-2.0](LICENSES/Apache-2.0.txt) within the licensor's rights. This is a file-scoped grant, not a repository-wide license. ReBoot components and other unlisted material are not covered by this grant. Existing applicable upstream permissions and third-party rights remain unchanged.
