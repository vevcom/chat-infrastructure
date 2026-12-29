# Spaces and rooms

| Matrix's word | What it is |
|---|---|
| Space | A group of rooms with a member list of its own. What other chats call a server |
| Room | Where messages are written: a room of a space, a group room or a direct message |
| Homeserver | The whole installation |

## Who decides what

**The application decides who has an account and what their name is, which spaces exist, which rooms each has, who is in it
and who administers it.** Nobody makes or arranges a room of a space in the client. Direct messages and group rooms are
anyone's to make, and their members' own.

The homeserver holds what the application says. What a space is to the application, and how it keeps the homeserver in step,
is in its [Chat](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/architecture/chat.md). This page is what
it looks like on the homeserver.

## The rules

Synapse has no setting for these, so `deploy/base/synapse/omegaweb_rules.py` is a module it loads that holds them:

- **Only the application's bot creates a space.** So every space on the homeserver is one the application knows.
- **No room is encrypted**, see [Encryption](#encryption).
- **In a room the bot is in, only the bot invites.** The bot is in the spaces and their rooms, and who is in those is decided
  in the application. A room the bot is not in, such as a direct message, takes whom its members invite.

The module is named in the installation's `site.yaml` and not in `homeserver.yaml`, since it is told the bot's user id, which
has the server name in it. **An overlay that leaves it out runs without these rules**, and Synapse starts all the same.

## Encryption

Three things keep every room unencrypted, and they go together:

- Synapse turns encryption on for no new room, by a setting in `homeserver.yaml`.
- Clients are told in the well-known file Synapse serves, by another setting there, that it is off unless asked for. They
  are not told that it is forced off: Element then gives its user no identity at sign-in, and an Element left at its
  defaults (`force_verification`), as one that is not hosted here may be, stops them at its next load to confirm one. So a
  client may still offer encryption, and Element makes its user an identity at sign-in, with no recovery key unless they
  make one. The client hosted here then asks them to confirm the identity at each new sign-in, in a second browser or after
  a sign-out, on a page they can close.
- The module holds it for a client that asks: it leaves out the encryption a new room asks for, and refuses it later. The
  user is not told: the room is made unencrypted, and the switch in a room's settings goes back off.

## A space

The bot creates a space so that nothing in it is anyone else's to change, the list of its rooms included.

**A member is put in with no invitation for them to accept**: the application invites them as the bot and joins as them. It
takes a member out by leaving as them. It can act as any user since it is
[an application service](application.md#the-application-service).

## The rooms of a space

The bot makes these too, and keeps inviting, removing, renaming and the power levels to itself. They are of two kinds:

- **An ordinary room** has a join rule that lets the members of the space in without an invitation.
- **A private room** has no such rule. Only those the bot puts there are in it, and nobody else is shown it.

The admins of a space get power level 50 in its rooms, which lets them remove what others wrote and pin messages.

A room that is to go is first closed, by a join rule that lets in only those the bot invites, so that no member of the
space enters while it is emptied.

## What is checked

`dev/check.sh` tries what this page says on a running stack, as the application and as two users: what each may do and what
each is refused. **A change to a rule changes the check too.** It runs on every pull request to `main`, see
[Checks](releasing.md#checks).

The application makes its spaces and rooms in its own code (`src/lib/chatSync/client.ts` in omegaweb-next), and the check
makes them the same way. So a change to how it makes them there is made in the check as well.
