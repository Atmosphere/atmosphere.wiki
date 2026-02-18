# atmosphere.js 5.0 API Reference

## Atmosphere

Main client class. Manages subscriptions with automatic transport fallback.

```typescript
import { Atmosphere } from 'atmosphere.js';

const atm = new Atmosphere({
    logLevel: 'info',                  // 'debug' | 'info' | 'warn' | 'error' | 'silent'
    defaultTransport: 'websocket',     // Default transport for all subscriptions
    fallbackTransport: 'long-polling', // Default fallback
    interceptors: [],                  // Client-side interceptors
});

atm.version;           // '5.0.0'
```

### `subscribe(request, handlers): Promise<Subscription>`

Connect to an Atmosphere endpoint.

```typescript
const sub = await atm.subscribe(request, handlers);
```

### `closeAll(): void`

Close all active subscriptions.

### `getSubscriptions(): Map<string, Subscription>`

Get all active subscriptions.

---

## AtmosphereRequest

```typescript
{
    url: string;                           // Endpoint URL (required)
    transport: TransportType;              // 'websocket' | 'sse' | 'long-polling' | 'streaming'
    fallbackTransport?: TransportType;     // Fallback if primary fails
    contentType?: string;                  // Default: 'text/plain'
    trackMessageLength?: boolean;          // Length-prefix messages (recommended: true)
    messageDelimiter?: string;             // Default: '|'
    enableProtocol?: boolean;              // Atmosphere protocol handshake
    timeout?: number;                      // Inactivity timeout (ms)
    connectTimeout?: number;               // Connection timeout (ms)
    reconnect?: boolean;                   // Auto-reconnect (default: true)
    reconnectInterval?: number;            // Base reconnect delay (ms)
    maxReconnectOnClose?: number;          // Max reconnect attempts (default: 5)
    maxRequest?: number;                   // Max long-polling request cycles
    headers?: Record<string, string>;      // Custom HTTP headers
    withCredentials?: boolean;             // Include cookies (CORS)
    heartbeat?: {
        client?: number;                   // Client heartbeat interval (ms)
        server?: number;                   // Expected server heartbeat (ms)
    };
}
```

---

## SubscriptionHandlers

```typescript
{
    open?: (response: AtmosphereResponse) => void;
    message?: (response: AtmosphereResponse) => void;
    close?: (response: AtmosphereResponse) => void;
    error?: (error: Error) => void;
    reopen?: (response: AtmosphereResponse) => void;
    reconnect?: (request: AtmosphereRequest, response: AtmosphereResponse) => void;
    transportFailure?: (reason: string, request: AtmosphereRequest) => void;
    clientTimeout?: (request: AtmosphereRequest) => void;
    failureToReconnect?: (request: AtmosphereRequest, response: AtmosphereResponse) => void;
}
```

---

## Subscription

Returned by `subscribe()`.

```typescript
sub.id;                    // string — unique subscription ID
sub.state;                 // ConnectionState

sub.push(message);         // Send string | object | ArrayBuffer
await sub.close();         // Disconnect
sub.suspend();             // Pause receiving
await sub.resume();        // Resume receiving

sub.on(event, handler);    // Add event listener
sub.off(event, handler);   // Remove event listener
```

### ConnectionState

```typescript
'disconnected' | 'connecting' | 'connected' | 'reconnecting' | 'suspended' | 'closed' | 'error'
```

---

## AtmosphereRooms

High-level room API with presence tracking.

```typescript
import { AtmosphereRooms } from 'atmosphere.js';

const rooms = new AtmosphereRooms(atmosphere, baseRequest);
```

### `join(roomName, member, handlers): Promise<RoomHandle>`

```typescript
const handle = await rooms.join('lobby', { id: 'alice' }, {
    message: (data, member) => { },
    join: (event: PresenceEvent) => { },
    leave: (event: PresenceEvent) => { },
    joined: (roomName, members) => { },
    error: (error) => { },
});
```

### `leave(roomName): void`

Leave a specific room.

### `leaveAll(): Promise<void>`

Leave all rooms and close the connection.

### `room(name): RoomHandle | undefined`

Get a room handle by name.

### `joinedRooms(): string[]`

List all joined room names.

---

## RoomHandle

```typescript
handle.name;                         // Room name
handle.members;                      // ReadonlyMap<string, RoomMember>
handle.broadcast(data);              // Send to all members
handle.sendTo(memberId, data);       // Direct message
handle.leave();                      // Leave the room
```

---

## Types

### RoomMember

```typescript
{ id: string; metadata?: Record<string, unknown>; }
```

### PresenceEvent

```typescript
{ type: 'join' | 'leave'; room: string; member: RoomMember; timestamp: number; }
```

### RoomMessage (wire format)

```typescript
{ type: 'join' | 'leave' | 'broadcast' | 'direct' | 'presence';
  room: string;
  data?: unknown;
  member?: RoomMember;
  target?: string; }
```

---

## AtmosphereInterceptor (Client-Side)

Transform messages before sending or after receiving:

```typescript
{
    name?: string;
    onOutgoing?: (data: string | ArrayBuffer) => string | ArrayBuffer;
    onIncoming?: (body: string) => string;
}
```

Applied in order for outgoing; reverse order for incoming (middleware stack pattern).

---

## Framework Hooks

### React — `useRoom<T>(options): UseRoomResult<T>`

```typescript
import { useRoom } from 'atmosphere.js/react';

const { joined, members, messages, broadcast, sendTo, error } = useRoom<T>({
    request: AtmosphereRequest,
    room: string,
    member: RoomMember,
});
```

Requires `<AtmosphereProvider>` ancestor.

### Vue — `useRoom<T>(request, roomName, member): Refs`

```typescript
import { useRoom } from 'atmosphere.js/vue';

const { joined, members, messages, broadcast, sendTo, error } = useRoom<T>(
    request, 'lobby', { id: 'alice' }
);
```

All return values are Vue `Ref` objects. Cleanup is automatic via `onUnmounted`.

### Svelte — `createRoomStore<T>(request, roomName, member)`

```typescript
import { createRoomStore } from 'atmosphere.js/svelte';

const { store, broadcast, sendTo } = createRoomStore<T>(
    request, 'lobby', { id: 'alice' }
);
// $store.joined, $store.members, $store.messages, $store.error
```

Returns a Svelte-compatible readable store. Connection is managed via subscription lifecycle.
