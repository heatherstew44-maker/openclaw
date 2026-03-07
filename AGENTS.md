# CODEBUDDY.md

This file provides guidance to CodeBuddy Code when working with code in this repository.

## Development Commands

**Prerequisites:**

- [Rust](https://rustup.rs/) (latest stable)
- [Bun](https://bun.sh/) package manager

**Core Development:**

```bash
# Install dependencies
bun install

# Run in development mode
bun run tauri dev
# If cmake error on macOS:
CMAKE_POLICY_VERSION_MINIMUM=3.5 bun run tauri dev

# Build for production
bun run tauri build

# Frontend only development
bun run dev        # Start Vite dev server
bun run build      # Build frontend (TypeScript + Vite)
bun run preview    # Preview built frontend
```

**Linting and Formatting:**

```bash
bun run lint              # ESLint for frontend
bun run lint:fix          # ESLint with auto-fix
bun run format            # Prettier + cargo fmt
bun run format:check      # Check formatting without changes
```

**Testing:**

```bash
bun run test:playwright   # Run Playwright tests
```

**Model Setup (Required for Development):**

```bash
# Create models directory
mkdir -p src-tauri/resources/models

# Download required VAD model
curl -o src-tauri/resources/models/silero_vad_v4.onnx https://blob.handy.computer/silero_vad_v4.onnx
```

## Architecture Overview

Handy is a cross-platform desktop speech-to-text application built with Tauri (Rust backend + React/TypeScript frontend).

### Core Components

**Backend (Rust - src-tauri/src/):**

- `lib.rs` - Main application entry point with Tauri setup, tray menu, and managers
- `managers/` - Core business logic managers:
  - `audio.rs` - Audio recording and device management
  - `model.rs` - Whisper model downloading and management
  - `transcription.rs` - Speech-to-text processing pipeline
  - `history.rs` - Transcription history storage
- `audio_toolkit/` - Low-level audio processing:
  - `audio/` - Device enumeration, recording, resampling
  - `vad/` - Voice Activity Detection using Silero VAD
- `commands/` - Tauri command handlers for frontend communication
- `shortcut.rs` - Global keyboard shortcut handling
- `settings.rs` - Application settings management
- `transcription_coordinator.rs` - Coordinates recording → transcription → output pipeline

**Frontend (React/TypeScript - src/):**

- `App.tsx` - Main application component with onboarding flow
- `components/settings/` - Settings UI components
- `components/model-selector/` - Model management interface
- `hooks/` - React hooks for settings and model management
- `stores/` - Zustand stores (`settingsStore.ts`, `modelStore.ts`)
- `bindings.ts` - Auto-generated Tauri type bindings (via tauri-specta)
- `lib/types.ts` - Shared TypeScript type definitions
- `overlay/` - Recording overlay window code

### Key Architecture Patterns

**Manager Pattern:** Core functionality is organized into managers (Audio, Model, Transcription, History) that are initialized at startup and managed by Tauri's state system.

**Command-Event Architecture:** Frontend communicates with backend via Tauri commands, backend sends updates via events.

**Pipeline Processing:** Audio → VAD → Whisper/Parakeet → Text output with configurable components at each stage.

**State Flow:** Zustand stores → Tauri commands → Rust state → Persistence (tauri-plugin-store).

**Deferred Initialization:** Enigo (keyboard simulation) and shortcuts are NOT initialized at startup. The frontend calls `initialize_enigo` and `initialize_shortcuts` commands after onboarding completes. This avoids triggering macOS permission dialogs prematurely.

### Technology Stack

**Core Libraries:**

- `whisper-rs` - Local Whisper inference with GPU acceleration
- `transcribe-rs` - Core transcription engine (Whisper, Parakeet, Moonshine, SenseVoice, GigaAM)
- `cpal` - Cross-platform audio I/O
- `vad-rs` - Voice Activity Detection
- `rdev` - Global keyboard shortcuts
- `rubato` - Audio resampling
- `rodio` - Audio playback for feedback sounds
- `handy-keys` - Custom keyboard implementation for macOS
- `ferrous-opencc` - Chinese text conversion

**Platform-Specific Features:**

- macOS: Metal acceleration for Whisper, accessibility permissions
- Windows: Vulkan acceleration, code signing
- Linux: OpenBLAS + Vulkan acceleration

### Application Flow

1. **Initialization:** App starts minimized to tray, loads settings, initializes managers
2. **Model Setup:** First-run downloads preferred Whisper model (Small/Medium/Turbo/Large)
3. **Recording:** Global shortcut triggers audio recording with VAD filtering
4. **Processing:** Audio sent to Whisper model for transcription
5. **Output:** Text pasted to active application via system clipboard

### Settings System

Settings are stored using Tauri's store plugin with reactive updates:

- Keyboard shortcuts (configurable, supports push-to-talk)
- Audio devices (microphone/output selection)
- Model preferences (Small/Medium/Turbo/Large Whisper variants)
- Audio feedback and translation options

### Single Instance Architecture

The app enforces single instance behavior - launching when already running brings the settings window to front rather than creating a new process.

**Remote Control (CLI and Signals):**

The running instance can be controlled externally:

```bash
# CLI flags (work on all platforms)
handy --toggle-transcription    # Toggle recording on/off
handy --toggle-post-process     # Toggle with post-processing
handy --cancel                  # Cancel current operation

# Unix signals (Linux/macOS)
pkill -USR2 -n handy            # Toggle transcription
pkill -USR1 -n handy            # Toggle with post-processing
```

Implementation: `src-tauri/src/cli.rs` defines CLI args, `src-tauri/src/signal_handle.rs` handles signals.

## Internationalization (i18n)

All user-facing strings must use i18next translations. ESLint enforces this (no hardcoded strings in JSX).

**Adding new text:**

1. Add key to `src/i18n/locales/en/translation.json`
2. Use in component: `const { t } = useTranslation(); t('key.path')`

**File structure:**

```
src/i18n/
├── index.ts           # i18n setup
├── languages.ts       # Language metadata
└── locales/
    ├── en/translation.json  # English (source)
    ├── es/translation.json  # Spanish
    └── ...                   # Other languages
```

**Translation check:** Run `bun run check:translations` to verify all locales have the same keys.

## Type Bindings

TypeScript bindings are auto-generated from Rust code using tauri-specta:

- Generated file: `src/bindings.ts`
- Regenerated automatically during dev builds
- Import with: `import { commands } from '@/bindings'`

When adding new Tauri commands, add them to the `collect_commands!` macro in `lib.rs` and the types will be regenerated on next dev build.
