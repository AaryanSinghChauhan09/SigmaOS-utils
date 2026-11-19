# SigmaOS-Utils

Unified utilities collection for SigmaOS, providing file tools, network tools, automation, audio utilities, and hardware control in a monorepo structure.

## Components

- **file-writer** - Minimal distraction-free text writer
- **folder-color** - Colour-code folders in the file manager
- **renamer** - Single & batch file renamer
- **domain-blocker** - Block domains system-wide via /etc/hosts
- **chatroom** - LAN chat server & client
- **automate** - Task automation engine (hooks, rules, schedules)
- **audio-tuner** - Audio tuning utilities
- **hard-drive** - Hard drive control utilities

## Installation

See individual component directories for installation instructions.

## Building

```bash
cargo build --workspace
```

## Testing

```bash
cargo test --workspace
```

## License

MIT OR Apache-2.0
