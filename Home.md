
Every `Node` is a subclass of [emitter.Emitter](http://github.com/AjayMT/emitter).

## Events
### bind
Emitted when a node binds to a port. This is **not** emitted asynchronously, it's emitted as soon as `Node#bind` is called.

Listeners are called with an `(IP address, port)` tuple (where `IP address` and `port` are the address and port to which the node bound).

### connect
Emitted when a node connects to another node.

Listeners are called with the `(IP address, port)` tuple of the node that was connected to.

### disconnect
Emitted when a node disconnects.

Listeners are called with the `(IP address, port)` tuple of the node that disconnected.

### close
Emitted when the node is about to close.

Listeners are called with the last argument passed to `Node#close` (which might be a signal number) or `None`.

### error
Emitted whenever an error occurs.

Liseners are called with an error number and an error string.

### event-name
**event-name** is not the *actual* name of the event, it's a placeholder for whatever event another node emits with `Node#emit`.

Emitted when another node emits an event with `Node#emit`.

Listeners are called with the `(IP address, port)` tuple of the node that emitted the event, followed by whatever arguments `Node#emit` was called with on the node that emitted the event.
