# Patches

This fork of [craft-libs](https://github.com/storytold/craft-libs) carries the changes MailCraft
needs on top of the revision it pins, one commit each, until they're upstream. MailCraft takes
every craft-libs crate from this branch, by commit.

Base: `b24eba64758f1b9135e7a3afab1af88260f9323b`.

1. **A request can be withdrawn when its client disconnects** (`craft-control`:
   `Protocol::cancel_on_disconnect`, false by default). An approval a client asked for stayed on
   screen after the client had closed or been killed, because the connection's thread waited on
   the app's reply and never read the socket. An app that opts a method in gets `running` at once
   for it, the result through `control.pending`, and the request's ticket cancelled when the
   connection ends unanswered. Reported upstream as storytold/craft-libs issue 6424.
