<div align="center">
  <a href="https://ichikajs.vercel.app/">
    <img src="https://ichikajs.vercel.app/images/ichika.png" width="500" alt="Ichika"/>
  </a>
</div>

<p align="center">
  <a href="https://www.npmjs.com/package/ichika"><img src="https://img.shields.io/npm/v/ichika" alt="npm"/></a>
  <img src="https://img.shields.io/badge/runtime-Bun-000000" alt="Bun"/>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License"/></a>
  <a href="https://ichikajs.vercel.app/"><img src="https://img.shields.io/badge/docs-Ichika--docs-722f37" alt="Docs"/></a>
</p>

<hr />

# Ichika Examples

Small, runnable examples for [Ichika](https://github.com/storm8een/ichika), a class-based, explicitly typed web framework for Bun. Each folder stands on its own, so you can copy just the one you need.

## Examples

| Folder | What it shows | Status |
| --- | --- | --- |
| `01-basic-routing` | Route params, query strings, global, key and route middleware | 🚧 Planned |
| `02-crud` | GET, POST, PUT, PATCH, DELETE with validation | 🚧 Planned |
| `03-env-variables` | `PORT`, `JWT_SECRET`, `.env.example`, `IchikaJWT` | 🚧 Planned |
| `04-jsx-ssr` | Server-side rendering with JSX views | 🚧 Planned |
| `05-runtime-bun` | `Bun.file` and `bun:sqlite` | 🚧 Planned |
| `06-runtime-deno` | Running Ichika with `Deno.serve` | ⏳ Needs framework support |
| `07-integrations` | Drizzle, then a host framework | 🚧 Planned |

## Quick start

You need [Bun](https://bun.sh) installed.

```bash
git clone https://github.com/storm8een/ichika-examples.git
cd ichika-examples/01-basic-routing
bun install
bun run dev
```

The server starts on `http://localhost:3000`. Each folder has its own README with the requests to try.

## Contributing

Ichika is young, so some examples may expose missing features or bugs. Please [open an issue](https://github.com/storm8een/ichika/issues) when you find one. New examples are welcome too.

## License

MIT