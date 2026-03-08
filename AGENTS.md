# CODEBUDDY.md

This file provides guidance to CodeBuddy Code when working with code in this repository.

## Build Commands

**Prerequisites:** Rust (latest stable), Bun package manager

**Core Development:**

```bash
bun install                    # Install dependencies
bun run tauri dev             # Run in development mode
bun run tauri build           # Build for production
bun run dev                   # Frontend only (Vite)
```

**Rust Commands:**

```bash
cd src-tauri
cargo build                   # Build Rust backend
cargo run                    # Run Rust binary
cargo test                   # Run all Rust tests
cargo test <name>            # Run single Rust test by name
cargo check                  # Check compile errors
```

**Linting and Formatting:**

```bash
bun run lint                 # ESLint frontend
bun run lint:fix             # ESLint with auto-fix
bun run format               # Prettier + cargo fmt
bun run format:check         # Check formatting
```

**Testing:**

```bash
bun run test:playwright                    # Run all Playwright tests
bun run test:playwright -- <name>          # Run single test by name
bun run test:playwright:ui                # Playwright with UI
```

**Model Setup (Required):**

```bash
mkdir -p src-tauri/resources/models
curl -o src-tauri/resources/models/silero_vad_v4.onnx https://blob.handy.computer/silero_vad_v4.onnx
```

## Code Style Guidelines

### General Principles

- **No comments** - Don't add unless requested
- **No hardcoded strings** - Use i18next translations
- **Strict TypeScript** - Strict mode enabled
- **Path aliases** - Use `@/` for src/ imports

### TypeScript/React

- Imports: external libs → internal modules → local
- Named exports for utilities, default for React components
- Types in `src/lib/types.ts`, use `type` for shapes
- Functional components with hooks, PascalCase names
- Error handling: try/catch, console.warn/error, toast for user errors

### Rust

- Managers: `src-tauri/src/managers/`, Commands: `src-tauri/src/commands/`
- Use `anyhow` for errors, return `Result<T, anyhow::Error>`
- Use `?` operator, avoid `.unwrap()` in production
- Naming: snake_case vars/funcs, PascalCase types/enums, `_field` private
- Imports: std → external crates → internal modules

### ESLint

- **i18next/no-literal-string** - All JSX text must use `t()`
- Exceptions: `className`, `style`, `type`, `id`, `name`, `key`, `data-*`, `aria-*`

### Formatting

- Prettier: LF line endings, 2-space indent, single quotes
- Rust: run `cargo fmt` before committing

### Adding Tauri Commands

1. Add command in `src-tauri/src/commands/`
2. Export in `src-tauri/src/commands/mod.rs`
3. Register in `src-tauri/src/lib.rs` using `collect_commands!` macro
4. Types auto-generate to `src/bindings.ts` on build

## Architecture Overview

Tauri app (Rust backend + React/TypeScript frontend) for speech-to-text.

### Backend (src-tauri/src/)

- `lib.rs` - Main entry, Tauri setup, tray, managers
- `managers/` - Audio, Model, Transcription, History
- `audio_toolkit/` - Audio device, recording, resampling, VAD
- `commands/` - Tauri command handlers
- `shortcut/` - Global keyboard shortcuts
- `transcription_coordinator.rs` - Recording → transcription → output
- `settings.rs` - Application settings management
- `cli.rs` - CLI argument handling
- `signal_handle.rs` - Unix signal handling

### Frontend (src/)

- `App.tsx` - Main app with onboarding
- `components/settings/` - Settings UI components
- `components/model-selector/` - Model selection UI
- `components/onboarding/` - First-run onboarding flow
- `hooks/` - useSettings, useModelManagement hooks
- `stores/` - Zustand stores (settingsStore, modelStore)
- `bindings.ts` - Auto-generated Tauri type bindings
- `lib/types.ts` - Shared TypeScript types
- `i18n/` - Internationalization setup

### Architecture Patterns

- **Manager Pattern:** Core functionality in managers (Audio, Model, Transcription, History) initialized at startup
- **Command-Event:** Frontend ↔ backend via Tauri commands; backend sends updates via events
- **Pipeline:** Audio → VAD → Whisper/Parakeet → Text output
- **State Flow:** Zustand stores → Tauri commands → Rust state → tauri-plugin-store persistence
- **Deferred Init:** Enigo (keyboard) and shortcuts NOT initialized at startup; frontend calls `initialize_enigo` and `initialize_shortcuts` after onboarding completes (avoids macOS permission dialogs)

### Tech Stack

- **Audio:** whisper-rs, transcribe-rs, cpal, vad-rs, rubato
- **Input:** rdev, handy-keys (macOS keyboard simulation)
- **UI:** React 18, TypeScript, Zustand, TailwindCSS v4
- **Storage:** tauri-plugin-store, rusqlite
- **i18n:** i18next, react-i18next

### Application Flow

1. **Startup:** App minimized to tray, loads settings, initializes managers
2. **Onboarding:** First-run downloads Whisper model, requests permissions
3. **Recording:** Global shortcut triggers audio recording with VAD filtering
4. **Processing:** Audio sent to Whisper/Parakeet for transcription
5. **Output:** Text pasted to active application via system clipboard

### Single Instance + Remote Control

App enforces single instance - launching when already running brings settings window to front.

```bash
# CLI (all platforms)
handy --toggle-transcription
handy --toggle-post-process
handy --cancel

# Unix signals (Linux/macOS)
pkill -USR2 -n handy  # Toggle transcription
pkill -USR1 -n handy  # Toggle with post-processing
```

## Internationalization (i18n)

All user-facing strings use i18next. Add keys to `src/i18n/locales/en/translation.json`, use `t('key.path')`. Run `bun run check:translations` to verify.

## Type Bindings

Auto-generated from Rust via tauri-specta to `src/bindings.ts`. Import via `import { commands } from '@/bindings'`. Add new commands to `collect_commands!` macro in `lib.rs`.
