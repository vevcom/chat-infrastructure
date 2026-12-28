# Development

`dev/compose.yaml` runs Synapse, MAS and Element Web on plain http, with a Postgres of their own. **They run on the config of
`deploy/base`, which is production's**, with the `site.yaml` files of `dev/` beside it, see [The config](what-runs.md#the-config).

omegaweb-next has this repository as the git submodule `chat-infrastructure/`, and includes `dev/compose.yaml` in a compose
file of its own, `docker-compose.chat.yml`, which a developer adds when they want the chat.

## Starting it

With the application, which is what you need to sign in, from the root of omegaweb-next:

```bash
npm run docker:dev -- --chat
```

What to set in its `.env` first is in its
[Chat in development](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/getting-started/chat.md).

On its own, from `dev/`:

```bash
docker compose up -d
```

The other `docker compose` commands on this page are written for the chat on its own. Read [Starting over](#starting-over)
before you use `down -v` with the application's files.

## Addresses

| | Address |
|---|---|
| The client | `http://chat.localhost:8090` |
| Synapse | `http://matrix.chat.localhost:8008` |
| MAS | `http://account.chat.localhost:8091` |
| MAS's admin api, which production never publishes | `http://localhost:8092` |

Browsers resolve every name under `localhost` to the machine itself. The server name is `chat.localhost`, so a user is
`@<username>:chat.localhost`.

## Signing in

The client sends you to MAS, and MAS sends you to omegaweb-next, which is the provider on `http://auth.localhost:3000` when it
runs with the `sites.json` of its example. The first time, MAS shows the Matrix id and the name the account gets and asks you
to confirm.

MAS reaches the provider through `auth.localhost`, which `dev/compose.yaml` points at the machine. **Without omegaweb-next
running nobody signs in.** `dev/check.sh` needs no one to: it makes its users through MAS's admin api and acts as them as the
application service.

## What is fixed and what is made

**Most of what is secret in production is fixed here**, in the environment of the service `chat-keys` in `dev/compose.yaml`,
since nothing outside the machine reaches this stack. omegaweb-next's `.env.default` has the three values
[the application has too](installation.md#the-secrets), and `dev/check.sh` has two of them, so those are changed together.

That service does what [the init container](what-runs.md#before-synapse-starts) does in production, and writes the secrets as
files, with `dev/prepare.py`. The rest, Synapse's signing key and the keys MAS encrypts and signs with,
is made on the first start and kept on volumes, so a restart keeps every session.

## How an application connects

Over the compose network:

- to Synapse at `http://synapse:8008`,
- to MAS's admin api, and the token endpoint beside it, at `http://mas:8081`.

Synapse sends [the events](application.md#the-events) to `CHAT_APPSERVICE_URL`, which the application sets to its own address
on that network, in the environment the stack is started with. Left unset, Synapse sends nothing.

What each way in is for is under [How the application reaches the chat](application.md).

## Checking it

`dev/check.sh` holds the running stack against [the rules](spaces-and-rooms.md#the-rules) and against what the application has to
be able to do. It needs `curl` and `jq`, and is run from `dev/`:

```bash
./check.sh
```

It waits until Synapse and MAS answer, prints a line for each thing it checks, and fails if one of them does. It leaves
users, a space and some rooms behind, which [starting over](#starting-over) clears.

## Changing the config

Synapse and MAS read their config when they start. After an edit, in `deploy/base` or in `dev/`, take the stack down and up
again, which keeps the volumes:

```bash
docker compose down
docker compose up -d
```

With the application, stop `npm run docker:dev -- --chat` and start it again. **Each start first runs
`git submodule update --init chat-infrastructure`**, which checks out the commit omegaweb-next records for the submodule, when
another one is checked out:

- **An uncommitted edit survives** while the submodule is at the recorded commit. That is the simplest way to test a change.
- **A commit of your own, or a branch at another commit, does not stay checked out.** To test one, record it first, from the
  root of omegaweb-next:

```bash
git add chat-infrastructure
```

The recorded commit is the one staged there. Take it back with `git restore --staged chat-infrastructure` if it is not to be
part of your next commit.

## Starting over

This deletes every account, room and message, and the keys:

```bash
docker compose down -v
```

**With the application's files, `down -v` deletes the application's volumes as well**, its database among them. To reset the
chat alone, take the stack down, find the volumes with `docker volume ls`, and remove them with `docker volume rm`. They are
the four under `volumes` in `dev/compose.yaml`, with the name of the project before them. Remove all four: MAS cannot read a
database it encrypted with a key that is gone.

## On an Apple M4

The Synapse image crashed with "Illegal instruction" on an M4 Pro under Docker Desktop 25.0.2, which is older than the chip,
as soon as it used OpenSSL. `OPENSSL_armcap=0` in `dev/compose.yaml` stops OpenSSL from probing what the processor can do, and
so from using what the virtual machine does not carry. It does nothing on a processor that is not ARM. Whether a current
Docker Desktop needs it has not been tried.
