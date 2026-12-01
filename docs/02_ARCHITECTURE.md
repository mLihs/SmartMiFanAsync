# Architecture (3.0)

One `SmartMiFan` manager, one `MiioSession` per slot, one UDP socket.

```
SmartMiFan::update()
  poll UDP → route by IP
  timeouts / transparent re-handshake
  advance deferred commands, groups, discovery, connect
  dispatch event queue
```

Slot index is chosen by the application (`add(index, …)`). Masks are `uint8_t` (`SMARTMIFAN_MAX_FANS` is `FAN_MAX_SLOTS`, at most 8). Manager state is claimed from the FanCommon static arena in `begin()` and released in `end()`; the library does not allocate that state on the heap. `info()` / `participation()` may be read from any task; mutating calls run on the `update()` task. `EventInfo.error` is `FanErr`.
