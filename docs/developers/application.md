# How the application reaches the chat

omegaweb-next acts on the homeserver, and hears from it, without any user being signed in. It has three ways in, and Synapse
has one way back:

| What | By which secret | What it is for |
|---|---|---|
| [Synapse, as an application service](#the-application-service) | `CHAT_AS_TOKEN` | Spaces, rooms and who is in them |
| [MAS's admin api](#mass-admin-api) | `CHAT_MAS_CLIENT_SECRET` | Deactivating accounts, and the token for the next |
| [Synapse's admin api](#synapses-admin-api) | A token MAS gives it | The names of users, and reading the rooms the bot is not in |
| [The events](#the-events), from Synapse | `CHAT_HS_TOKEN` | Notifications |

All of it is inside the cluster. What the application does with them is in its
[Chat](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/architecture/chat.md).

## The application service

Synapse knows the application from a registration file, rendered from `deploy/base/synapse/appservice.yaml`
[before it starts](what-runs.md#before-synapse-starts).

**With `CHAT_AS_TOKEN` the application acts as its bot, and as any user of the homeserver.** That is how it puts a user in a
space with no invitation to accept. It is also why the token is as good as every account: whoever has it reads and writes
as anyone.

The registration does not claim the users as the application's own (`exclusive: false`), since MAS makes their accounts.

## The bot

The bot is the user that owns the spaces and their rooms. Its name is in three places that must agree:

- `sender_localpart` in `deploy/base/synapse/appservice.yaml`,
- `space_creator` in Synapse's `site.yaml`, as a whole user id with the [server name](installation.md#the-server-name),
- `CHAT_BOT_LOCALPART` in the application's code.

`dev/check.sh` has it written in too, and so it has the client id below.

If `space_creator` names someone else, the application can create no space.

## MAS's admin api

The application signs in to it as a client, with no user, by the grant `client_credentials`. The client is in the `site.yaml`
of MAS, where its id has to be in two places: under `clients`, and under `admin_clients`, which is what makes it an admin.
**The application has the same id in its code**, as `CHAT_MAS_CLIENT_ID`, so an overlay keeps the one `deploy/base` has.

The token endpoint, `/oauth2/token`, is on the admin api's port as well, so the application needs this one address of MAS. It
asks there for the scope `urn:mas:admin`.

## Who may reach the admin api

**The admin api deactivates accounts and hands out admin access to Synapse.** So it is on a port of its own, 8081, which is on
the service `mas` and on no ingress.

**An overlay has to keep everything but the application away from that port, with a NetworkPolicy.** Two things about it:

- **A policy that selects a pod closes every port it does not name.** So it also names the port that browsers and Synapse use,
  as open. A new port on MAS has to be added there.
- **The cluster has to enforce NetworkPolicy**, or the port is open to every pod.

Ours is in vivat, see its
[The admin api](https://github.com/vevcom/vivat/blob/main/docs/developers/chat/signing-in.md#the-admin-api). In development the
port is published on the machine, for `dev/check.sh`.

## Synapse's admin api

**Synapse lets no user change their own name or picture**, so that they are the ones of the application. Its admin api can,
and it takes the token of a user and not that of an application service. So the application has a user of its own in MAS, and
has MAS give that user a token with Synapse's admin scope.

## The events

Synapse sends every event in every room to the address in `CHAT_APPSERVICE_URL`, signed with `CHAT_HS_TOKEN`, and the
application makes its notifications from them.

**With the address left empty, as it is in `deploy/base`, Synapse sends nothing.** It is a literal of the config map
`synapse-registration`, which an overlay sets. Ours is described in vivat's
[Notifications](https://github.com/vevcom/vivat/blob/main/docs/developers/chat/notifications.md).
