# chat-infrastructure

Chat for Sct. Omega Broderskab: a [Matrix](https://matrix.org) homeserver whose users and spaces
[omegaweb-next](https://github.com/vevcom/omegaweb-next) decides. [Synapse](https://github.com/element-hq/synapse) is the
homeserver, [MAS](https://github.com/element-hq/matrix-authentication-service) signs users in to it through omegaweb-next,
and [Element Web](https://github.com/element-hq/element-web) is the client.

```
deploy/base/       # Synapse, MAS and Element Web for Kubernetes: the generic shape, which vivat's overlay fills in
dev/               # The same three for development, as a compose file
docs/developers/   # The documentation
```

Nothing in `deploy/base` names a domain, a certificate or a secret's value. Those belong to whoever runs an installation; ours
is [vivat](https://github.com/vevcom/vivat), which deploys `deploy/base`.

## Documentation

The documentation is in [docs/developers](docs/developers/index.md). **Read
[Before you change something](docs/developers/index.md#before-you-change-something) first**: it lists what can never change,
what must agree in several places, what protects something and what needs a restart.

- [What runs](docs/developers/what-runs.md): the parts, how they reach each other, their config, the database and the images
- [Spaces and rooms](docs/developers/spaces-and-rooms.md): who decides what, and the rules the homeserver holds
- [Signing in](docs/developers/signing-in.md)
- [How the application reaches the chat](docs/developers/application.md)
- [What an installation supplies](docs/developers/installation.md), with the secrets and the server name
- [Development](docs/developers/development.md)
- [Releasing](docs/developers/releasing.md)

The docs follow the same rules as omegaweb-next's, see its
[Writing docs](https://github.com/vevcom/omegaweb-next/blob/main/docs/developers/writing-docs.md).
