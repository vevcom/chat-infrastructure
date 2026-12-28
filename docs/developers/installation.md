# What an installation supplies

`deploy/base` works only with an overlay, a kustomize directory that includes it and fills in what belongs to one
installation. Ours is `clusters/prod/chat` in vivat, see
[its files](https://github.com/vevcom/vivat/blob/main/docs/developers/chat/index.md#the-overlay). The cluster needs the
CloudNativePG operator, which runs [the database](what-runs.md#the-database). An overlay supplies:

- **Synapse's `site.yaml`**, which replaces the config map `synapse-site`: the server name, where clients reach Synapse, and
  [the module](spaces-and-rooms.md#the-rules) with the bot's user id.
- **MAS's `site.yaml`**, which replaces the config map `mas-site`: where browsers reach MAS, the server name, the application
  as [a client of the admin api](application.md#mass-admin-api), and the application as
  [the provider](signing-in.md) users sign in through.
- **Element's `config.json`**, which replaces the config map `element-config` and names the homeserver.
- **What the registration is rendered with**, merged into the config map `synapse-registration`: the server name, and where
  the application takes [the events](application.md#the-events).
- **The hosts of the three ingresses**, and their TLS, see [The hosts](#the-hosts).
- **A NetworkPolicy** that keeps everything but the application away from port 8081 of MAS, see
  [Who may reach the admin api](application.md#who-may-reach-the-admin-api).
- **The secret `chat-env`**, see [The secrets](#the-secrets).

**The three files that are replaced are replaced whole.** Start from the one in `deploy/base` and change the placeholders. When
a release changes one of them, the overlay's is changed by hand, since the release moves only the ref.

The application is given its side of this in its own environment, by the settings that start with `CHAT_` in its
`.env.default`.

## The server name

**The server name is the part after the colon in every user id and room id, and it can never change.** A homeserver with
another name is another, empty homeserver.

It is written in several places, and they must agree:

| Where | What it is there |
|---|---|
| `server_name` in Synapse's `site.yaml` | The name itself |
| `space_creator` in the same file | The end of [the bot](application.md#the-bot)'s user id |
| `homeserver` in MAS's `site.yaml` | The homeserver MAS makes accounts on |
| `server_name` and `room_directory` in Element's `config.json` | The homeserver the client is for |
| `CHAT_SERVER_NAME` in `synapse-registration` | Whose users the application may act as |
| The host of the `element` ingress | Where a client looks for the homeserver |
| `CHAT_SERVER_NAME` in the application | The end of every user id it writes |

In development it is `chat.localhost`, in the files of `dev/` and in omegaweb-next's `.env.default`. Ours is in vivat's
[Hosts and the server name](https://github.com/vevcom/vivat/blob/main/docs/developers/chat/hosts.md).

## The hosts

`deploy/base/ingress.yaml` has placeholders for three hosts. Unlike the server name, an address can be moved, if it is moved
in all its places:

- **Synapse's** is `public_baseurl` in its `site.yaml`, `base_url` in Element's `config.json`, and the `synapse` ingress.
- **MAS's** is under [The host of MAS](signing-in.md#the-host-of-mas).
- **The client's** is the server name, and the `element` ingress also answers `/.well-known/matrix` there. The application links
  to the client by `CHAT_CLIENT_URL`. A client that is moved to another host leaves that path behind on the server name.

Each has a DNS record too.

## The secrets

`chat-env` has these keys. Nothing starts without the ones it reads:

| Key | What it is |
|---|---|
| `SYNAPSE_MACAROON_SECRET`, `SYNAPSE_FORM_SECRET` | Random strings Synapse signs with |
| `MAS_SHARED_SECRET` | A random string Synapse and MAS know each other by |
| `MAS_ENCRYPTION_SECRET` | 32 random bytes as 64 hex characters, which MAS encrypts what it stores with. **It can never change** |
| `MAS_SIGNING_KEY` | An RSA private key as PEM, which MAS signs its tokens with: `openssl genrsa 2048` |
| `CHAT_AS_TOKEN`, `CHAT_HS_TOKEN` | The two tokens of [the application service](application.md#the-application-service) |
| `CHAT_MAS_CLIENT_SECRET` | The application's secret as a client of [MAS's admin api](application.md#mass-admin-api) |

**The application has the last three too, under the same names and with the same values**, so they are changed in both.

Where ours are kept is under vivat's
[Secrets of the chat](https://github.com/vevcom/vivat/blob/main/docs/developers/chat/secrets.md).

## After a secret has changed

**Synapse and MAS go on with the secrets they started with**, and nothing in `deploy/base` restarts them when `chat-env` changes. So
restart what reads the secret: Synapse, MAS or both, and the application for those it has too. The manifests of Synapse and
MAS name the keys each reads. In the overlay's namespace:

```bash
kubectl rollout restart statefulset/synapse
kubectl rollout restart deployment/mas
```
