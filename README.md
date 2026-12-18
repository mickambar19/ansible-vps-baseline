# Ansible VPS baseline

Turn a fresh, cheap VPS into a hardened server in a few commands, and grow it into a
k3s cluster when your project needs it.

## Why

Side projects and MVPs collect monthly bills fast: hosting, databases, and other
managed services. One inexpensive VPS can run all of it. Doing that safely, though,
means a lot of manual setup that is easy to get wrong.

This repo makes that setup **reproducible and idempotent**. Running it a second time
changes nothing. You can rebuild a server or add another one from the same config,
and when your idea outgrows one machine you can add nodes or move to a cloud provider
without starting over.

## Development

Lint runs in two places: locally as a pre-commit hook, and in CI on every pull request.

```bash
uv sync
uv run ansible-galaxy collection install -r requirements.yml
uv tool install pre-commit
pre-commit install
```

After that, `ansible-lint` runs on each commit that touches a YAML file. CI is the gate
that cannot be skipped.

## License

MIT
