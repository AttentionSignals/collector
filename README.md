# Attention Signals Collector

**Open foundation. Independent engineering.**

High-throughput event collection for the Attention Signals data platform.

See the [Attention Signals platform architecture and ownership roadmap](https://github.com/AttentionSignals/platform).

Attention Signals Collector is our independently maintained event collector, built from an Apache 2.0 open-source foundation. Its initial `2.10.0` compatibility baseline and AWS Kinesis support closely fit our existing event infrastructure.

This repository gives that open-source foundation an active home under our own roadmap. Attention Signals is taking responsibility for its builds, security maintenance, operational documentation, and future product development while preserving upstream history and attribution.

## Where the project is heading

- **Compatible from the start:** Preserve the tracker endpoints, event payloads, and Kinesis output used by the existing pipeline.
- **Built and released by Attention Signals:** Establish reproducible builds, controlled container images, software bills of materials, and vulnerability review.
- **Designed for our platform:** Evolve collection capabilities for advertising events, privacy and consent, organization-aware ingestion, observability, and the four-service Attention Signals architecture.

## Roadmap

- [x] Establish the verified Apache 2.0 source baseline
- [x] Preserve upstream Git history, copyright, and license notices
- [ ] Validate the unmodified AWS Kinesis build and test suite
- [ ] Publish an Attention Signals-built image with provenance and security metadata
- [ ] Validate end-to-end compatibility in staging
- [ ] Adopt the Attention Signals build in production with a rollback path
- [ ] Develop new collector capabilities on an independent release cycle

## Current status

**Foundation established.** The source baseline and public product direction are in place. Build validation and the first Attention Signals artifact are the next engineering milestones.

The initial compatibility target is deliberately narrow:

```text
Trackers and event sources
          ↓
Attention Signals Collector
          ↓
AWS Kinesis event streams
          ↓
Enrichment and downstream processing
```

Each later release will document its compatibility, security review, and operational guarantees.

## Source baseline

| Item | Value |
| --- | --- |
| Upstream project | [`snowplow/stream-collector`](https://github.com/snowplow/stream-collector) |
| Upstream release | [`2.10.0`](https://github.com/snowplow/stream-collector/tree/2.10.0) |
| Upstream commit | `fd41ec04665a8dfd68dc7d7e610d49556a35e96d` |
| Initial variant | Scala Stream Collector for AWS Kinesis |
| License | [Apache License 2.0](LICENSE) |

## Copyright and license

Original Scala Stream Collector copyright 2013–2022 Snowplow Analytics Ltd. See [NOTICE](NOTICE) for provenance and attribution.

Upstream code and Attention Signals modifications are distributed under the [Apache License, Version 2.0](LICENSE). The original license and copyright notices are preserved. Unless required by applicable law or agreed to in writing, software distributed under the license is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

The Attention Signals name and logo are project brand assets. Snowplow and related marks remain the property of their respective owners.
