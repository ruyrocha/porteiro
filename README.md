# porteiro

The doorman that never lets a request fall :)

## What?

`porteiro` is a web server and reverse proxy in C, using only libc and raw
Linux system calls. It serves static files, proxies to upstreams with load
balancing and health checks, terminates TLS, and speaks HTTP/1.1 and HTTP/2.
Its configuration file follows nginx's style, so existing configs are easy to
port.

## Why?

nginx carries a large share of the web's traffic, and its architecture is a
classic: a few worker processes, an event loop, and no thread per
connection. `porteiro` rebuilds that architecture on io_uring and puts hard
numbers on it.

## Hardcore feature

Scale and continuity:

- An event loop on io_uring through its own syscall wrappers (no liburing),
  with `SO_REUSEPORT` across workers and a memory budget per connection small
  enough for a million idle connections on one machine
- HTTP/2 from scratch: framing, HPACK, stream prioritization and flow control
- Binary upgrades without dropping anything: a new binary inherits the
  listening sockets, old workers drain their connections, and no in-flight
  request fails
- Upstream connection pools, retries and health checks

## Verifiable

- h2spec passes in full against `porteiro`'s HTTP/2.
- A million idle connections stay open on one machine, with the memory per
  connection published.
- Under a steady load test, ten binary upgrades in a row produce zero failed
  requests, counted by the load generator.
- On a static-file and proxy benchmark, throughput and latency are published
  side by side with nginx on the same machine.
- 24 hours of fuzzing the HTTP/1.1 and HTTP/2 parsers produces no crashes or
  memory errors under AddressSanitizer.

## Scope

About 6 weeks: io_uring event loop and workers; HTTP/1.1 and static files;
HTTP/2 and HPACK; reverse proxy and upstreams; TLS termination; binary
upgrade; h2spec, load tests and fuzzing.
