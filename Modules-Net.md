# Modules / Net

## Overview
Messages between computers over rednet: fire-and-forget messages, broadcasts, and requests answered by a
reply (or a timeout).

The channel does **not** own the event loop: give it every event with `handleEvent()` from the loop your
program already runs (a UIRuntime's `onEvent`, a controller loop), or run `listen()` in a Parallel task.

## Responsibilities
- Open a modem and keep to one rednet protocol.
- Send typed messages to one computer, or to all.
- Send requests and route the reply (or a timeout) to a callback.
- Dispatch received messages to the handler of their type; answer requests with what the handler returns.

## API

### ChannelOptions

```ts
export interface ChannelOptions {
	protocol: string;          // only messages of this protocol are seen
	modem?: string;            // default: the first wireless modem, otherwise the first modem
	timeoutSeconds?: number;   // how long a request waits for its reply (default 3)
	peers?: number[];          // when set, messages from any other computer are ignored
}
```

### Channel

```ts
public constructor(options: ChannelOptions)
public open(): string                         // opens the modem for rednet, returns its name
public close(): void
public host(hostname: string): void           // findable by lookup() under this name
public lookup(hostname: string): number | undefined
public on(messageType: string, handler: MessageHandler): void
public send(to: number, messageType: string, payload?: unknown): void
public broadcast(messageType: string, payload?: unknown): void
public request(to: number, messageType: string, payload: unknown, callback: ReplyCallback, timeoutSeconds?: number): number
public pendingCount(): number
public handleEvent(raw: unknown[]): boolean
public listen(): never
```

```ts
export type MessageHandler = (payload: unknown, from: number) => unknown;
export type ReplyCallback  = (result: Result<unknown, string>) => void;
```

- `on` registers one handler per message type (a second call replaces the first). For a request, what the
  handler returns is sent back as the reply; a handler that throws makes the reply an error.
- A request of a type with no handler gets an error reply (`unknown message type '...'`).
- `request` returns the request id. Its callback gets the reply's payload, or an error when the receiver
  refused it or nobody answered in time.
- `handleEvent` returns `true` when the event was for the channel (a message of its protocol, or the timeout
  of one of its requests). Other events are left to the caller.
- `lookup` waits up to 2 s: call it at startup, not inside a UI loop.

### Envelope

```ts
export interface Envelope {
	net: 1;            // marks EmberCore messages; a message without it is ignored
	type: string;
	id?: number;       // on a request
	replyTo?: number;  // on a reply: the request it answers
	ok?: boolean;      // on a reply
	payload?: unknown;
	error?: string;    // on a failed reply
}

export const REPLY_TYPE = 'reply';
export function isEnvelope(value: unknown): value is Envelope
```

## Usage

```ts
import { Channel } from "@modules/net";

const channel = new Channel({ protocol: "smeltery" });
channel.open();

channel.on("ping", (payload, from) => `pong to ${from}`);

channel.request(12, "ping", undefined, (result) => {
	print(result.ok ? result.value : `failed: ${result.error}`);
});

while (true) {
	const event = [os.pullEvent()];
	channel.handleEvent(event);
}
```

## Manifest

```json
{
  "id": "modules/net",
  "dependencies": ["core/errors", "core/logger", "core/peripheral", "core/result"]
}
```

👉 See [[Manifests]]

## Notes
- A CC peripheral call waits for its own event and drops every other event meanwhile. A loop that is busy
  reading peripherals therefore misses rednet messages. Run `listen()` (or a loop that only receives) in its
  own coroutine and queue the messages for the busy loop. [[Projects/Smeltery]] does this.
- `"Terminated"` is never caught by a handler: Ctrl+T still stops the program.

## Related
- [[Modules]]
- [[Core/Result]]
- [[Core/Parallel]]
- [[Projects/Smeltery]]
