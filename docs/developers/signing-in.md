# Signing in

**Users sign in with their account in the application.** It is an OpenID Connect provider, on the domain its `sites.json`
marks as the auth domain. The client sends the browser to MAS, MAS sends it to the application, and it comes back the same
way.

Neither Synapse nor MAS takes a password, and nobody registers in either: `homeserver.yaml` and `config.yaml` under
`deploy/base` turn both off.

Element is not in MAS's config. It registers itself with MAS as a client, by its own address.

## The account

MAS makes a user's account at their first sign in, from what the application's token says of them:

- **`chat_localpart`** is what they are called on the homeserver, the part before the colon in their user id. The application
  decides it, so MAS never names a user itself, and refuses a sign in without it. Matrix lets no one change it later.
- **`name`** is the name others see.

The email is ignored, since the homeserver has no use for where a user is reached.

The provider is under `upstream_oauth2` in the `site.yaml` of MAS. It asks for the scope `chat_account`, which is the one that
brings `chat_localpart`. What the application does at that sign in is in its
[Chat users](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/architecture/chat.md#chat-users).

**A user changes nothing about their account in the chat.** Between them, the two configs close the name, the picture, the
email and deactivating the account. The application sets the name, see [Synapse's admin api](application.md#synapses-admin-api).

## The host of MAS

**MAS is a client of the application, named by its own host**, with PKCE and no secret. So that host is one value in several
places, and they must agree:

| Where | What it is there |
|---|---|
| `client_id` of the provider in MAS's `site.yaml` | The client MAS signs in as |
| `public_base` in the same file, as a URL | Where browsers reach MAS, and the issuer of its own tokens |
| The host of the `mas` ingress, and the host under its TLS | The same address |
| The DNS record | The same address |
| `CHAT_AUTH_URL` in the application, as a URL | The client it knows, and the address it sends the code back to |

MAS takes the code back at `/upstream/callback/<id>`, where the id is the provider's in `site.yaml`. The application takes any
id there of the form MAS uses.

In development the host is `account.chat.localhost`, in `dev/mas/site.yaml` and in omegaweb-next's `.env.default`. Ours is
in vivat, see its [The host of MAS](https://github.com/vevcom/vivat/blob/main/docs/developers/chat/signing-in.md#the-host-of-mas).

## The issuer

**The issuer is one value in two places, and they must agree.** It is the origin of the application's auth domain:

| Where | What it is there |
|---|---|
| The domain marked `"auth": true` in the application's `sites.json` | The origin its tokens name as their issuer |
| `issuer` of the provider in MAS's `site.yaml` | The provider MAS takes tokens from |

In development it is plain http, which MAS takes only with `discovery_mode: insecure`. That setting is in
`dev/mas/site.yaml` alone and does not belong in an overlay.
