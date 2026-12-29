# What runs

`deploy/base` runs three programs and a database. Development runs the same from `dev/compose.yaml`, see
[Development](development.md).

- **Synapse** is the homeserver: one instance, the StatefulSet `synapse`, with the media and its signing key on a volume.
- **MAS**, the Matrix Authentication Service, signs users in to Synapse: one instance, the Deployment `mas`. It keeps
  everything in its database, which it migrates itself when it starts.
- **Element Web** is the client: the Deployment `element`, which is static files and a `config.json` that says which
  homeserver it is for.
- **The database** is one [CloudNativePG](https://cloudnative-pg.io) cluster, `chat-db`, see [The database](#the-database).

The base sets up no backup of the database or of Synapse's volume.

## How the parts talk

- **A browser with the client open** talks to Synapse itself: Element serves the page, and the page calls Synapse at the
  address in its `config.json`. To sign in, the browser is sent to MAS, see [Signing in](signing-in.md).
- **Synapse asks MAS** about the tokens clients come with, and **MAS calls Synapse** about the accounts. They know each other
  by one secret, `MAS_SHARED_SECRET`.
- **The application** acts on Synapse and on MAS's admin api from inside the cluster, and Synapse sends it what happens in the
  chat, see [How the application reaches the chat](application.md).

The configs reach the other parts by the names of their services: `synapse`, `mas` and `chat-db-rw`. So those names are the
same in `dev/compose.yaml`, and a service that is renamed is renamed in `homeserver.yaml`,
`config.yaml` and `deploy/base/ingress.yaml` too.

**The homeserver talks to no other.** Who is in a space is decided in the application, which knows the users of this
homeserver alone, so federation is off in `deploy/base/synapse/homeserver.yaml`.

## What is reached from outside

HTTP through three ingresses, in `deploy/base/ingress.yaml`, each with a host of its own:

- **The client's host is also the [server name](installation.md#the-server-name)**, since that is where a client looks for
  `/.well-known/matrix`. So that path on it goes to Synapse, which answers where the homeserver is and that a room is not
  encrypted unless asked for.
- **Synapse's host publishes only what clients use.** Synapse serves its admin api and the api MAS calls on the same port, so
  a wider path on this ingress would publish those too.
- **MAS's host publishes the port browsers reach.** The admin api is on a port of its own, which
  [no ingress publishes](application.md#who-may-reach-the-admin-api).

## The config

Synapse and MAS each read two files, the second after the first:

| | The same for every installation | The installation's own |
|---|---|---|
| Synapse | `deploy/base/synapse/homeserver.yaml` | `site.yaml` in the config map `synapse-site` |
| MAS | `deploy/base/mas/config.yaml` | `site.yaml` in the config map `mas-site` |

**Development runs on the first file too**, so a change to it is tried there before it reaches production. The `site.yaml`
files in `deploy/base` hold placeholders and show what an installation has to say. An overlay
[replaces them](installation.md), and development's are in `dev/synapse` and `dev/mas`.

No secret is in either file. They name files under `/secrets`, which the manifests mount from the secret `chat-env`.

The config maps are made by kustomize, which names each after its content. So a changed config starts new pods by itself.

## Before Synapse starts

**Synapse reads the registration of the application once, when it starts.** So the init container `prepare` in
`deploy/base/synapse.yaml` renders it first, from the template `deploy/base/synapse/appservice.yaml`, with
`render_registration.py`. It also makes Synapse's signing key, the first time.

In development the service `chat-keys` in `dev/compose.yaml` does the same.

## The database

One cluster with a database for Synapse and one for MAS (`deploy/base/database.yaml`). **All of it collates as C**, since
Synapse refuses a database that does not. The collation is given when the cluster is first made.

CloudNativePG makes the password, in the secret `chat-db-app`, so it is not among
[the secrets](installation.md#the-secrets) an installation supplies. Its manifests have Argo CD sync waves, so that the
database is made before what uses it.

## The images

Nothing is built here. Each part runs from its own project's image:

| Image | Where its version is written |
|---|---|
| Synapse | `deploy/base/synapse.yaml` twice, `dev/compose.yaml` twice |
| MAS | `deploy/base/mas.yaml`, `dev/compose.yaml` |
| Element Web | `deploy/base/element.yaml`, `dev/compose.yaml` |
| Postgres | `deploy/base/database.yaml`, `dev/compose.yaml`, which are two images of one version |

**A version is changed in all its places at once**, so that what runs in development is what runs in production.
`omegaweb_rules.py` is loaded into Synapse and uses its module api, so run [the check](development.md#checking-it) on a new
version of Synapse.
