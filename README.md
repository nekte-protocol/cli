# @nekte/cli

> NEKTE CLI — Discover, invoke, and inspect agents from the terminal.

## Install

```bash
npm install -g @nekte/cli
```

## Usage

```bash
nekte discover http://localhost:4001          # L0 catalog
nekte discover http://localhost:4001 -l 2     # L2 full schemas
nekte invoke http://localhost:4001 sentiment -i '{"text":"Great!"}'
nekte health http://localhost:3100            # Bridge health + metrics
nekte card http://localhost:4001              # Agent Card
nekte bench http://localhost:4001             # JSON vs MessagePack sizes
```

## Dependencies

- [@nekte/core](https://github.com/nekte-protocol/protocol) — Protocol types and schemas
- [@nekte/client](https://github.com/nekte-protocol/nekte-ts) — Client transport layer

## License

MIT
