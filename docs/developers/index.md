# Chat

chat-infrastructure holds the chat of Sct. Omega Broderskab: a [Matrix](https://matrix.org) homeserver whose users and
spaces [omegaweb-next](https://github.com/vevcom/omegaweb-next) decides, the service that signs users in to it, and a
client.

These pages are for people and agents who work on it. They call omegaweb-next *the application*. New here? Read
[What runs](what-runs.md) and [Spaces and rooms](spaces-and-rooms.md), then the page of what you are changing.

**Nothing in `deploy/base` names a domain, a certificate or a secret's value.** Those belong to whoever runs an
installation, in an *overlay*: a kustomize directory of theirs that includes `deploy/base`. Ours is in
[vivat](https://github.com/vevcom/vivat/blob/main/docs/developers/chat/index.md), which deploys `deploy/base`.

## The repository

```
deploy/base/          # Synapse, MAS and Element Web for Kubernetes: the generic shape, which an overlay fills in
dev/                  # The same three for development, as a compose file, and a check of the running stack
docs/developers/      # These pages
.github/workflows/    # The checks, and the release that opens a pull request on vivat
```

## The pages

- [What runs](what-runs.md): the parts, how they reach each other, their config, the database and the images.
- [Spaces and rooms](spaces-and-rooms.md): who decides what, and the rules the homeserver holds.
- [Signing in](signing-in.md): how users sign in, and what makes their account.
- [How the application reaches the chat](application.md): its ways in, and what it is told.
- [What an installation supplies](installation.md): everything an overlay fills in, the secrets, and the server name.
- [Development](development.md): running the chat beside omegaweb-next.
- [Releasing](releasing.md): how a change reaches production.

How the application uses all this is in its
[Chat](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/architecture/chat.md).

## Before you change something

These are the things that break when they are missed. Each is explained on its page.

**Can never change**

- The server name: see [The server name](installation.md#the-server-name).
- `MAS_ENCRYPTION_SECRET`: see [The secrets](installation.md#the-secrets).

**Protects something**

- MAS's admin api, on port 8081, hands out admin access to Synapse. It is on no ingress, and an overlay keeps everything but
  the application away from it: see [Who may reach the admin api](application.md#who-may-reach-the-admin-api).
- The `synapse` ingress publishes two paths and not all that Synapse serves: see
  [What is reached from outside](what-runs.md#what-is-reached-from-outside).
- The token `CHAT_AS_TOKEN` lets whoever has it act as any user: see
  [The application service](application.md#the-application-service).
- The module `omegaweb_rules.py` holds what Synapse has no setting for: see
  [The rules](spaces-and-rooms.md#the-rules).

**Must agree in several places**

- The server name: see [The server name](installation.md#the-server-name).
- The bot's name: see [The bot](application.md#the-bot).
- The application's client id at MAS: see [MAS's admin api](application.md#mass-admin-api).
- The host of MAS, and the issuer: see [The host of MAS](signing-in.md#the-host-of-mas) and
  [The issuer](signing-in.md#the-issuer).
- The host of Synapse: see [The hosts](installation.md#the-hosts).
- The secrets the application has too: see [The secrets](installation.md#the-secrets).
- The names of the services, which the configs have: see [How the parts talk](what-runs.md#how-the-parts-talk).
- The image versions, in `deploy/base` and `dev/compose.yaml`: see [The images](what-runs.md#the-images).

**Needs a restart**

- A changed secret: see [After a secret has changed](installation.md#after-a-secret-has-changed).

## When something does not work

- **Nobody can sign in**: the application has to be running, and MAS has to know it by the right
  [issuer](signing-in.md#the-issuer) and be known by the right [host](signing-in.md#the-host-of-mas).
- **What is changed in the application does not reach the chat**: compare
  [the secrets both have](installation.md#the-secrets), and see that the application
  [may reach the admin api](application.md#who-may-reach-the-admin-api).
- **The application makes no notifications for the chat**: see [The events](application.md#the-events).
- **A client does not find the homeserver**: see
  [What is reached from outside](what-runs.md#what-is-reached-from-outside).

## Writing docs

The same rules hold here as in omegaweb-next, see its
[Writing docs](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/writing-docs.md). Two of them matter most here:

- **Explain and point, do not repeat.** A page says what a manifest or a config is for, why it is as it is and what must agree
  with it, and names the file. It does not repeat what the file says clearly. What is in no file, such as how a secret is
  made, stays on the page.
- **Do not name what another repository sets**, such as our domains, which are vivat's, or how often the application syncs.
  The page says that the other one sets it, and links to its docs.

The long form is under
[Explain and point, do not repeat](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/writing-docs.md#explain-and-point-do-not-repeat).

What a member does in the chat is in omegaweb-next's `docs/users`, since they come to it from the website.

`.github/workflows/docs.yml` checks the titles, links, folders and names on every pull request that touches the docs or a README.
