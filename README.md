# Eslam Ashraf

Backend engineer in Cairo. I write C#/.NET systems from the wire protocol up: storage engines, message queues, caches, and the SDKs that connect Egyptian and Saudi payment and e-invoicing APIs to .NET.

## Systems

- **[redis-csharp](https://github.com/SENESO/redis-csharp)** — Redis-compatible server: RESP2 and RESP3, all five data types, MULTI/EXEC, pub/sub, eight eviction policies, snapshots and AOF with crash recovery, replication, ACL users, Lua.
- **[message-queue-csharp](https://github.com/SENESO/message-queue-csharp)** — Kafka-style queue: topics split into partitions, segmented append-only log, consumer groups with committed offsets, binary TCP protocol.
- **[lsm-storage-engine](https://github.com/SENESO/lsm-storage-engine)** — LSM tree: CRC-32 write-ahead log, SSTables with bloom filters, tiered or leveled compaction, a durability contract tested by simulating crashes.
- **[memcached-csharp](https://github.com/SENESO/memcached-csharp)** — Memcached text protocol over `System.IO.Pipelines`, with an LRU-bounded expiring store.
- **[durable-execution-dotnet](https://github.com/SENESO/durable-execution-dotnet)** — Durable execution: a sealed history log, deterministic replay, at-least-once activities with stable idempotency keys.
- **[rate-limiter-csharp](https://github.com/SENESO/rate-limiter-csharp)** — Token bucket and sliding window limiters, no dependencies, injectable clock.

## Upstream

Merged in [Swashbuckle.AspNetCore](https://github.com/domaindrivendev/Swashbuckle.AspNetCore/pull/4209), [FluentAssertions](https://github.com/fluentassertions/fluentassertions/pull/3363) and [NetSparkle](https://github.com/NetSparkleUpdater/NetSparkle/pull/744).

Open pull requests against [dotnet/runtime](https://github.com/dotnet/runtime/pull/139422) (MemoryCache size admission), [dotnet/aspnetcore](https://github.com/dotnet/aspnetcore/pull/69914) (rate limiter disposal on shutdown), [DapperAOT](https://github.com/DapperLib/DapperAOT/pull/240) (DbBatch transactions), [Hangfire](https://github.com/HangfireIO/Hangfire/pull/2595) (queue dispatch for continuations) and [FluentEmail](https://github.com/lukencode/FluentEmail/pull/392).

## .NET SDKs on NuGet

| Package | Covers |
|---|---|
| [SENESO.Paymob.Net](https://github.com/SENESO/Paymob.Net) | Paymob checkout, HMAC callbacks, refund, void, capture |
| [Fawry.Net](https://github.com/SENESO/Fawry.Net) | Fawry charge, authorize, callback signatures |
| [Zatca.Net](https://github.com/SENESO/Zatca.Net) | Saudi ZATCA e-invoicing: TLV/QR, hashing, ECDSA signing |
| [EtaInvoice.Net](https://github.com/SENESO/EtaInvoice.Net) | Egypt ETA e-invoicing: submission, search, validation |
| [WhatsAppCloud.Net](https://github.com/SENESO/WhatsAppCloud.Net) | WhatsApp Business Cloud API: messages, templates, media, webhooks |
| [EgyptId.Net](https://github.com/SENESO/EgyptId.Net) | National ID parsing, carrier detection, Arabic normalisation |

Shipping and gateways: [Bosta.Net](https://github.com/SENESO/Bosta.Net), [Geidea.Net](https://github.com/SENESO/Geidea.Net), [TapPayments.Net](https://github.com/SENESO/TapPayments.Net).

## Applications

[muntada](https://github.com/SENESO/muntada) (Laravel forum) · [khan-store](https://github.com/SENESO/khan-store) (ASP.NET Core store on Paymob.Net) · [nabd](https://github.com/SENESO/nabd) (uptime monitor) · [majlis](https://github.com/SENESO/majlis) (realtime board over WebSockets) · [qasir](https://github.com/SENESO/qasir) (URL shortener) · [agaza](https://github.com/SENESO/agaza) (Egyptian holidays) · [cron-csharp](https://github.com/SENESO/cron-csharp) · [farq](https://github.com/SENESO/farq) (diff and patch)

---

[eslamashraf.link](https://eslamashraf.link/) · [NuGet](https://www.nuget.org/profiles/iodz36) · [LinkedIn](https://www.linkedin.com/in/es07) · [X](https://x.com/iodz36) · [ElmistRo@outlook.com](mailto:ElmistRo@outlook.com)
