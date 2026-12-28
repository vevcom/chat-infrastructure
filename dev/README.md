# Chat in development

Synapse, MAS and Element Web on production's config, on plain http, with a Postgres of their own. With omegaweb-next, which
is what you need to sign in, from its root:

```bash
npm run docker:dev -- --chat
```

On its own, from this directory:

```bash
docker compose up -d
./check.sh
```

The addresses, how an application connects, what `check.sh` checks and how to start over are under
[Development](../docs/developers/development.md).
