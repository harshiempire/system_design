# Locality of Reference

**One-line summary:** Data accessed recently or nearby in memory is very likely to be accessed again soon — this is why caching works at all.

## Why It Matters
Without locality of reference, caching would be a gamble. With it, caching is almost guaranteed to work if you identify the right data. It's the reason a 95% cache hit rate is achievable in practice, not just in theory.

## How It Works

Two types:

**Temporal locality** — if something was accessed once, it'll probably be accessed again soon.
- Example: a trending tweet gets requested millions of times in an hour, then never again
- Example: the 20 best-selling products on an e-commerce site get 80% of the page views

**Spatial locality** — if you access one piece of data, the stuff right next to it in memory is probably needed soon too.
- Example: when the OS reads one byte from a file, it loads the entire 4KB page around it
- Example: reading one row from a database often means the adjacent rows are needed (range queries)

## The 90/10 Rule
In almost every system ever built, **90% of all requests are for just 10% of the data.**

Real examples:
- Twitter: billions of tweets exist, but 90% of reads are for tweets from the last 10 minutes
- E-commerce: 20 best-selling products get most views, not the 12,000 in the catalog
- Video platforms: top 1% of videos accounts for ~80% of bandwidth

This is a power law (Pareto distribution). The universe likes power laws.

**What this means practically:** You don't need to cache everything. Cache the hot 10% and you've probably solved your performance problem.

## Trade-offs
- Locality holds for most real-world workloads, but some workloads are adversarial or uniformly distributed (e.g., analytics over all historical data), where caching provides little benefit
- The "hot 10%" shifts over time — yesterday's trending tweet is cold today. Your cache needs to adapt.

## Common Mistakes
- Assuming locality means you can cache aggressively without understanding your access patterns
- Ignoring temporal shifts — the hot data changes, so static cache warming strategies can go stale

## Connections
- [[memory_hierarchy]] — locality of reference is *why* promoting data up the hierarchy works
- [[caching]] — the practical implementation that exploits locality
- [[caching]] → eviction policies (LRU/LFU) — how caches adapt when the "hot 10%" changes

## Open Questions
- How do you empirically measure locality in your own system? (access logs, cache hit rate monitoring)
- What does a "low locality" workload look like and what's the strategy then?
