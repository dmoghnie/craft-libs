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
2. **Resource subscriptions, the app's own capabilities, the client's say, notifications and a
   check of tool outputs** (`craft-mcp-server`). `Tools::subscribes`, `subscribe` and
   `unsubscribe` serve `resources/subscribe` and `resources/unsubscribe` and set
   `resources.subscribe` at `initialize`; `Tools::experimental` is merged into the capabilities
   as `experimental`; `Tools::initialize` is told the client's `clientInfo` and `capabilities`
   before the server answers; `notification(method, params)` formats a notification line for an
   app to write between replies; `check_output(defs, name, result)` checks a result's
   `structuredContent` against the tool's `outputSchema` at the top level, for an app's tests.
   Each is off, or a no-op, by default. MailCraft's MCP server tells agents of new mail with them.
