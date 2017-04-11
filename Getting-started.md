## Installation
`npm install protocol --save`

## Creating your first protocol
1. To start off, create a new file `myproto.js`.  
This will be the file that holds the protocol we're about to create. If you want other Node instances to use the same protocol, you can simply share this file.

The initial setup is the same in most use cases:
```js
// myproto.js
const Protocol = require('protocol')
const schema = {}

module.exports = new Protocol(schema)
```

2. Determine what data you want to transfer.  
This is an important one as this is what the entire schema depends on.  
In our example we want to send a command, followed by the name of whoever sent a packet.
This command can either be 'listening' or 'sending'. This means there are two options, which can be
resembled by a single bit (either 1 or 0).

We could update our schema to the following:

```js
// myproto.js
const Protocol = require('protocol')
const schema = {
  command: { bitLength: 1 }
}

module.exports = new Protocol(schema)
```

Let's test this first by generating a Buffer which is ready to be sent. A file that would make use of this protocol would look like the following:

```js
// speaker.js
const myProtocol = require('./myproto')
const examplePacket = { command: 1 }

myProtocol.generate(examplePacket)
// Buffer <80>
```

But wait! We don't want to insert `command: 1`, no, we want `command: 'sending'` to be supported.  
This is where dicts come into play. Let's add a dict to the protocol:
```js
// myproto.js
const Protocol = require('protocol')
const commandDict = {
0: 'listening',
1: 'sending',
'listening': 0,
'sending': 1
}

const schema = {
  command: { bitLength: 1, dict: commandDict }
}

module.exports = new Protocol(schema)
```

What this does is simple: _after reading_ or _before generating_ the desired bit or byte, it will search for the value in the dict and replace it with the value in the dict. If the value isn't found in the dict, the current value **will be retained.**

Changing this in speaker would still result in:
```js
// speaker.js
const myProtocol = require('./myproto')
const examplePacket = { command: 'sending' }

myProtocol.generate(examplePacket)
// Buffer <80>
```