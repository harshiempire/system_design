# System Design Wiki — Index

Last updated: 2026-05-07

## Concepts

| #   | Article                           | Summary                                                                                              | Video | Sessions |
| --- | --------------------------------- | ---------------------------------------------------------------------------------------------------- | ----- | -------- |
| 1   | [[latency_numbers]]               | Data has distance; CPU cycle to network round-trip spans 8+ orders of magnitude                      | 1     |          |
| 2   | [[sequential_vs_random_io]]       | Hardware loves sequential reads; SSDs have FTL + write amplification; this dictates DB engine design | 1+5   |          |
| 3   | [[latency_vs_bandwidth]]          | Pipe length vs pipe width — different physics, different fixes                                       | 1     |          |
| 4   | [[littles_law]]                   | L = lambda * W; predicts exactly when your system hits the cliff                                     | 1     |          |
| 5   | [[cost_of_storage_tiers]]         | RAM is 100x more expensive than SSD; match data value to storage cost                                | 1     |          |
| 6   | [[percentiles_and_distributions]] | Averages lie; P99 is the experience of 1 in 100 users — at scale that's not a rounding error         | 2     |          |
| 7   | [[tail_latency_amplification]]    | P99 of components compounds into P50 of system; the microservice trap                                | 2     |          |
| 8   | [[amdahls_law]]                   | Serial fraction sets a hard speedup ceiling; fixing bottlenecks just moves them                      | 2     |          |
| 9   | [[four_golden_signals]]           | Latency + traffic + errors + saturation — the framework for seeing failures before they happen       | 2     |          |
| 10  | [[network_communication_tax]]     | DNS + TCP + TLS + kernel = 11 days in human-scale time; the hidden cost behind every network call    | 3     | 💬 2     |
| 11  | [[serialization_formats]]         | JSON is CPU-hostile at scale; Protobuf/FlatBuffers trade schema overhead for 10x parse speed         | 3     |          |
| 12  | [[dns]]                           | Hierarchical eventually-consistent DB; TTL is a design decision; GeoDNS is your first load balancer  | 4     |          |
| 13  | [[bgp_and_anycast]]               | BGP is gossip + trust, not performance; anycast moves the destination closer to the user             | 4     |          |
| 14  | [[cdn]]                           | Caches TLS handshakes AND content; edge termination eliminates the round-trip tax for global users   | 4     | 💬 2     |
| 15  | [[load_balancers]]                | L4 = blind + fast; L7 = smart + expensive; layer both — L4 guards volume, L7 does content routing    | 4     |          |
| 16  | [[api_gateway]]                   | Auth + rate limiting + protocol translation at the edge of your app; shield before your services     | 4     |          |
| 17  | [[durability_and_fsync]]          | OS buffers writes and lies about it; fsync is the moment of truth; persistence is a spectrum         | 5     |          |
| 18  | [[write_ahead_log]]               | Append the change sequentially before touching the main structure; replay on crash to recover        | 5     |          |
| 19  | [[btrees]]                        | Fat, shallow tree; 4 disk trips for 62B rows; fast reads but random writes are the weakness          | 5     |          |
| 20  | [[lsm_trees]]                     | Sequential writes only; MemTable → SS Tables → compaction; Bloom filters make reads viable           | 5     |          |
| 21  | [[rum_conjecture]]                | Pick two of Read / Update / Memory — no structure optimizes all three                                | 5     |          |
| 22  | [[memory_hierarchy]]              | Data has a physical home; distance to CPU determines speed                                           | 10    |          |
| 23  | [[locality_of_reference]]         | 90% of requests hit 10% of data — why caching works                                                  | 10    |          |
| 24  | [[caching]]                       | Trade: RAM cost + staleness risk in exchange for scale                                               | 10    |          |
| 25  | [[async_systems]]                 | Publish a fact, return immediately, do the work later                                                | 11    |          |
| 26  | [[message_queues_vs_streams]]     | Queues (SQS/RabbitMQ) for jobs-once; Kafka for fan-out + replay                                      | 11    |          |
| 27  | [[back_pressure]]                 | What happens when the queue fills up and consumers fall behind                                       | 11    |          |
| 28  | [[idempotency]]                   | At-least-once delivery means duplicate messages; design for it                                       | 11    |          |
| 29  | [[dead_letter_queues]]            | Parking lot for repeatedly-failing messages                                                          | 11    |          |

## Patterns

| # | Article                          | Summary                                                                                                       | Video |
|---|----------------------------------|---------------------------------------------------------------------------------------------------------------|-------|
| 1 | [[hedged_requests]]              | Send a duplicate request at P95 timeout; take the first response — 100x tail reduction at 5% throughput cost | 2     |
| 2 | [[transactional_outbox_pattern]] | Atomic DB write + event publish without distributed transactions                                              | 11    |

## Systems

*(none yet)*

## Stubs (mentioned but not yet written)
- [[bloom_filter]] — probabilistic existence checks (Video 10; also referenced by LSM trees)
- [[redis]] — application-layer cache (LRU, LFU covered inline in [[caching]])
- [[distributed_tracing]] — tracing events across async services (Video 14)
- [[retries_exponential_backoff]] — retry math, jitter, why naive retries make things worse (Video 12 next)

## Sessions

| Date | File | Source | Concepts touched |
| ---- | ---- | ------ | ---------------- |
| 2026-05-07 | [[2026-05-07_cdn_tcp_tls_nginx]] | Claude | [[cdn]], [[network_communication_tax]] |
| 2026-05-07 | [[2026-05-07_chatgpt_nginx_keepalive_tcp]] | ChatGPT | [[cdn]], [[network_communication_tax]] |
