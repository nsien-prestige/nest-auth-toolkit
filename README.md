# Nest Auth Toolkit

A CLI that scaffolds production-ready NestJS authentication as real, editable source code — not a hidden dependency.

Inspired by tools like [shadcn/ui](https://ui.shadcn.com/) and [better-auth](https://www.better-auth.com/): instead of installing an opaque auth package, this CLI copies working NestJS auth files directly into your `src/` folder. You own the code. Read it, edit it, extend it.

> **Status: early development.** The CLI isn't functional yet — this repo currently just contains the base NestJS project. Architecture and auth modules are being built incrementally. Not ready for use.

## Planned Features

- JWT-based email/password authentication as the core
- Optional OAuth providers, selectable via CLI prompt (multi-select):
  - Google
  - GitHub
  - Facebook
  - *(Apple excluded — requires a paid Apple Developer account)*
- Clean, commented, production-reasonable NestJS code (modules, guards, strategies, DTOs)
- `npx`-runnable — no global install required
- Detects your project's package manager and installs generated dependencies accordingly

## Tech Stack

- [NestJS](https://nestjs.com/) — target framework for generated auth code
- TypeScript
- pnpm — used to build/develop this CLI itself

## Local Development

```bash
git clone https://github.com/nsien-prestige/nest-auth-toolkit.git
cd nest-auth-toolkit
pnpm install
```

## License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for the full text