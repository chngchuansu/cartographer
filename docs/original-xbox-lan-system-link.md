# Original Xbox LAN System-Link compatibility: implementation notes

## Current state

This branch starts from Project Cartographer's Halo 2 Vista codebase. Cartographer's README describes it as a simulation of XLive libraries over System Link **for Halo 2 Vista**. Its existing System Link implementation is not evidence of compatibility with retail original-Xbox Halo 2 clients.

Relevant existing code:

- `xlive/XLive/xnet/Sockets/XSocket.cpp` sends the Vista title's broadcast payload through LAN UDP broadcast and receives it through the System Link sockets. The broadcast handling wraps the title payload in `XBroadcastPacket` and passes received data through Cartographer's XNet/IP emulation.
- `xlive/XLive/xnet/xnet.cpp` exposes `XNetSetSystemLinkPort` and initializes those sockets for the PC title.
- `xlive/XLive/XSession/XSession.cpp` stubs or locally emulates session APIs; `XSessionSearch` and `XSessionSearchEx` currently return success without populating discovered sessions.
- `xlive/XLive/ServerList/ServerList.cpp` implements the Cartographer online server-list service over HTTP, not Xbox LAN lobby discovery.

## Compatibility boundary

A PC-side responder that merely repeats Cartographer's broadcast framing would only be a Vista/Cartographer LAN feature. It would not establish that an unmodified Xbox client can discover or join it. Xbox title packet framing, session metadata, byte order, ports, and join/gameplay traffic must be confirmed against the retail Xbox title before implementing a responder. A lobby appearing in a browser is also not proof that the Xbox client can join and exchange gameplay traffic.

This change intentionally adds no guessed packet format, executable binary, proprietary Xbox service emulation, or modifications to the existing Vista packet behavior.

## Planned work, in order

1. Capture a controlled System Link exchange from an original Xbox Halo 2 host and browser on an isolated LAN. Record the title/build, console dashboard/network configuration, destination ports, packet sizes, and timing. Capture a second trace with the host's session/game started to separate discovery from join traffic.
2. Compare Xbox and Cartographer/Vista traces and document only fields that are verified. Preserve captures as external test fixtures only when licensing and privacy allow; otherwise document reproducible capture steps and sanitized packet summaries.
3. Implement an opt-in Windows LAN discovery responder as a separate component. Bind only to the selected LAN interface, validate packet lengths and message types before parsing, rate-limit replies, and keep it disabled by default until the wire behavior is confirmed.
4. Add unit tests for parsing/serialization from sanitized fixtures, plus a two-console LAN test that verifies lobby listing, join, and gameplay separately. Do not claim compatibility based on discovery alone.
5. Integrate with a dedicated-server process only after session creation and gameplay networking are independently understood. Cartographer is currently a client DLL project, not an `h2server.exe` server implementation.

## Acceptance criteria

- An unmodified original Xbox Halo 2 client sees a test session on the same LAN.
- Invalid and truncated discovery packets are ignored without crashing or allocating unbounded memory.
- The responder does not contact Cartographer's online services or Xbox Live.
- Joining and gameplay are tested and reported separately from lobby discovery.
- Existing Vista System Link and online server-list behavior remain unchanged when the new option is disabled.
