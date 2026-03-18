# MetaLabs Framework

A standalone, server-authoritative FiveM framework built from the ground up.

## Resources

### Core

| Resource | Description |
|----------|-------------|
| [meta_core](https://github.com/metalabs-framework/meta_core) | Server-only authoritative core — player sessions, identity, permissions, validation, and persistent state |
| [meta_logic](https://github.com/metalabs-framework/meta_logic) | Client/server bridge — network transport, reactive cache, player tracking, vehicle utilities, and interaction layer |
| [meta_lib](https://github.com/metalabs-framework/meta_lib) | Shared utility library — callbacks, notifications, progress bars, streaming, animations, raycasting, scaleform, DUI, formatting, validation, cron, cooldowns, and caching |
| [meta_eco](https://github.com/metalabs-framework/meta_eco) | Server-only economy authority — accounts, transactions, invoices, payroll, taxes, loans, credit scoring, and business finance |

### Products

| Resource | Description |
|----------|-------------|
| [meta_banking](https://github.com/metalabs-framework/meta_banking) | Player-facing banking product — account management, transfers, deposits, withdrawals, invoices, loans, credit scoring, and ATM support |

### Compatibility

| Resource | Description |
|----------|-------------|
| [meta_bridge_qb](https://github.com/metalabs-framework/meta_bridge_qb) | QBCore compatibility bridge — migrate QB scripts to Meta Framework with minimal rewrites |

### Documentation

| Resource | Description |
|----------|-------------|
| [docs](https://github.com/metalabs-framework/docs) | Documentation site — guides, API reference, and migration notes |

## Architecture

```
meta_core          server authority (sessions, identity, permissions, state)
  ├── meta_logic   client/server bridge (network, cache, tracking)
  ├── meta_eco     economy authority (money, accounts, loans, credit)
  └── meta_lib     shared utilities (no hard dependencies, auto-detects meta_logic)
        └── meta_bridge_qb   QBCore compatibility layer
        └── meta_banking     banking product (UI + meta_eco bridge)
        └── feature resources (inventory, police, etc.)
```

## Philosophy

- **Server-authoritative** — the server owns all truth; clients receive push updates
- **Framework-agnostic** — standalone core with a separate bridge layer for qb/qbx/esx compatibility
- **Modular** — each concern is isolated into its own module with clean boundaries
- **Minimal** — no bloat, no unnecessary abstractions, just what's needed

## Tech Stack

- Lua 5.4 on FiveM (cerulean)
- OneSync
- oxmysql

## License

All resources are licensed under [LGPL-3.0](https://www.gnu.org/licenses/lgpl-3.0.html).
