<div align="center">

# Eslam Ashraf

### Backend Developer · C# / .NET

Cairo, Egypt

[![GitHub followers](https://img.shields.io/github/followers/SENESO?style=social)](https://github.com/SENESO)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/es07)
[![X](https://img.shields.io/badge/X-%23000000.svg?style=flat&logo=x&logoColor=white)](https://x.com/iodz36)
[![Email](https://img.shields.io/badge/Email-D14836.svg?style=flat&logo=gmail&logoColor=white)](mailto:ElmistRo@outlook.com)

</div>

## About

I build backend systems in C#/.NET, from payment and e-invoicing SDKs to storage engines and servers written from scratch. I care about clean architecture, tests that run in CI, and being explicit about what a system does and does not guarantee.

- Published 9 .NET SDKs on [NuGet](https://www.nuget.org/profiles/iodz36), each with unit tests, GitHub Actions CI and docs
- Building infrastructure from first principles: message queue, Redis- and Memcached-compatible servers, LSM-tree storage, durable execution
- Contributing fixes upstream to open source .NET projects such as [DapperAOT](https://github.com/DapperLib/DapperAOT/pull/240)
- Based in Cairo, working with C#, .NET, SQL Server, PHP and JavaScript

**[Portfolio site: seneso.github.io](https://seneso.github.io/)** — every project in one place, with statistics generated from this account.

## Systems and infrastructure

| Project | What it is |
|---|---|
| [redis-csharp](https://github.com/SENESO/redis-csharp) | Redis-compatible server: RESP2/RESP3, core data types, MULTI/EXEC, pub/sub, eviction, snapshot and AOF persistence with crash recovery, replication, ACL, Lua |
| [message-queue-csharp](https://github.com/SENESO/message-queue-csharp) | Kafka-style message queue: segmented append-only log with CRC-checked records, partitions, consumer groups, torn-write recovery, binary TCP protocol |
| [lsm-storage-engine](https://github.com/SENESO/lsm-storage-engine) | LSM-tree storage engine: WAL with CRC recovery, SSTables with bloom filters, tiered or leveled compaction, crash-simulation tests |
| [memcached-csharp](https://github.com/SENESO/memcached-csharp) | Memcached-compatible server: full text protocol, LRU-bounded expiring store, System.IO.Pipelines sessions |
| [durable-execution-dotnet](https://github.com/SENESO/durable-execution-dotnet) | Durable execution for .NET: write long-running processes as ordinary C#, with a sealed history log and deterministic replay |
| [developer-signal](https://github.com/SENESO/developer-signal) | Daily ranked digest of Hacker News, GitHub releases and engineering blogs, run as durable workflows on the engine above |
| [rate-limiter-csharp](https://github.com/SENESO/rate-limiter-csharp) | Token bucket and sliding-window rate limiters, dependency-free, with an injectable clock |
| [cron-csharp](https://github.com/SENESO/cron-csharp) | Cron expressions for .NET: 5-field parser, next occurrences, explicit DST behaviour |
| [farq](https://github.com/SENESO/farq) | Line-based diff and patch: Myers O(ND) edit script, unified diff, exact patch application |

## Applications

| Project | What it is |
|---|---|
| [muntada](https://github.com/SENESO/muntada) | Complete self-hosted forum in PHP 8.4 and Laravel: boards, threads, conversations, search, moderation, two-step verification, admin area and a template editor |
| [khan-store](https://github.com/SENESO/khan-store) | Egyptian e-commerce store: ASP.NET Core 8 API, React storefront, SQLite, Paymob checkout, and the reference implementation for Paymob.Net |
| [nabd](https://github.com/SENESO/nabd) | Self-hosted uptime monitor: per-monitor schedules, 24-hour uptime, latency sparklines, live dashboard |
| [majlis](https://github.com/SENESO/majlis) | Realtime collaborative board over raw WebSockets: presence, operations and a Lamport clock |
| [qasir](https://github.com/SENESO/qasir) | Self-hosted URL shortener: base62 codes, hit counting, one SQLite file |

## .NET SDKs

| Package | What it does |
|---|---|
| [![NuGet](https://img.shields.io/nuget/v/WhatsAppCloud.Net)](https://www.nuget.org/packages/WhatsAppCloud.Net) [WhatsAppCloud.Net](https://github.com/SENESO/WhatsAppCloud.Net) | Meta WhatsApp Business Cloud API: messages, templates, media, interactive messages, webhooks with HMAC validation |
| [![NuGet](https://img.shields.io/nuget/v/SENESO.Paymob.Net)](https://www.nuget.org/packages/SENESO.Paymob.Net) [SENESO.Paymob.Net](https://github.com/SENESO/Paymob.Net) | Paymob (Egypt): checkout, HMAC-SHA512 callbacks, refund/void/capture, Intention API, ASP.NET Core DI |
| [![NuGet](https://img.shields.io/nuget/v/Fawry.Net)](https://www.nuget.org/packages/Fawry.Net) [Fawry.Net](https://github.com/SENESO/Fawry.Net) | Fawry payments: charge, authorize/capture, callback signature verification |
| [![NuGet](https://img.shields.io/nuget/v/Zatca.Net)](https://www.nuget.org/packages/Zatca.Net) [Zatca.Net](https://github.com/SENESO/Zatca.Net) | Saudi ZATCA (Fatoora) e-invoicing: TLV/QR generation, hashing, ECDSA signing |
| [![NuGet](https://img.shields.io/nuget/v/EtaInvoice.Net)](https://www.nuget.org/packages/EtaInvoice.Net) [EtaInvoice.Net](https://github.com/SENESO/EtaInvoice.Net) | Egypt ETA e-invoicing: document submission, search, validation, typed API errors |
| [![NuGet](https://img.shields.io/nuget/v/EgyptId.Net)](https://www.nuget.org/packages/EgyptId.Net) [EgyptId.Net](https://github.com/SENESO/EgyptId.Net) | National ID parsing, mobile and carrier detection, Arabic text normalization |

More: [Bosta.Net](https://github.com/SENESO/Bosta.Net) (shipping), [Geidea.Net](https://github.com/SENESO/Geidea.Net) and [TapPayments.Net](https://github.com/SENESO/TapPayments.Net) (payment gateways).

## Libraries and learning projects

| Project | What it is |
|---|---|
| [agaza](https://github.com/SENESO/agaza) | Egyptian public holidays for .NET: national days, Coptic Easter and Sham El-Nessim by computus, Hijri-based holidays, English and Arabic names |
| [aspnetcore-webapi-starter](https://github.com/SENESO/aspnetcore-webapi-starter) | ASP.NET Core 8 Web API starter on Clean Architecture, with JWT auth, EF Core and Swagger |
| [csharp-design-patterns](https://github.com/SENESO/csharp-design-patterns) | Nine design patterns in C#, each a runnable console demo |
| [spaced-repetition-trainer](https://github.com/SENESO/spaced-repetition-trainer) | Flashcard trainer with SM-2 scheduling, decks, review sessions and statistics |
| [sqlserver-query-toolbox](https://github.com/SENESO/sqlserver-query-toolbox) | SQL Server scripts for window functions, CTEs, indexing and performance diagnostics |
| [advent-of-code-2026](https://github.com/SENESO/advent-of-code-2026) | Advent of Code 2026 in C#, one solution per day with example-driven tests |

## Tech

![C#](https://img.shields.io/badge/C%23-%23239120.svg?style=flat-square&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-%235C2D91.svg?style=flat-square&logo=.net&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-%23CC2927.svg?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-%23777BB4.svg?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-%23FF2D20.svg?style=flat-square&logo=laravel&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-%23F7DF1E.svg?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-%2320232a.svg?style=flat-square&logo=react&logoColor=%2361DAFB)
![Git](https://img.shields.io/badge/Git-%23F05033.svg?style=flat-square&logo=git&logoColor=white)

## Contact

[LinkedIn](https://www.linkedin.com/in/es07) · [X](https://x.com/iodz36) · [ElmistRo@outlook.com](mailto:ElmistRo@outlook.com)
