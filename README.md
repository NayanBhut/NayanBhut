# Nayan Bhut

**Senior iOS Engineer** — Swift, SwiftUI, UIKit · CI/CD · developer tooling

[Portfolio](https://nayanbhut.github.io) · [LinkedIn](https://www.linkedin.com/in/nayan-bhut-4318b199) · [Résumé (PDF)](https://nayanbhut.github.io/resume.pdf) · [Shipyard Connect on the Mac App Store](https://apps.apple.com/us/app/shipyard-connect-for-asc/id6820384178?mt=12)

---

I ship iOS apps for retail brands with large catalogues and high traffic. For the last eight years that has meant Swift, UIKit and SwiftUI, careful performance work under Instruments, and release pipelines that make shipping boring.

Currently Senior Software Engineer at **Brainvire Infotech**, leading iOS for **Nike ME**, **Under Armour ME** and **Sun & Sand Sports**.

Outside work I build the developer tools I was missing: a native macOS client for the App Store Connect API, a JSON:API inspector, and mobile clients for Azure Pipelines and Bitrise.

## Experience at a glance

| | |
| :-- | :-- |
| **8+ years** | Swift and Objective-C, in production since 2018 |
| **2.1% → 0.3%** | Nike ME crash rate, through Instruments profiling and defensive coding |
| **60 FPS** | scrolling on catalogues of 1,000+ products |
| **−50%** | deployment time with fastlane and Bitrise pipelines |
| **20+** | production releases for Under Armour ME with no critical post-release bugs |
| **5+** | developers mentored on MVVM, VIPER and review practice |

## Selected work

| Project | What it is | Links |
| :-- | :-- | :-- |
| **Shipyard Connect for ASC** | Native macOS 15+ client for the App Store Connect API: TestFlight builds, release notes across 50 locales with a completeness check, beta groups, customer reviews and team resources. | [App Store](https://apps.apple.com/us/app/shipyard-connect-for-asc/id6820384178?mt=12) |
| **PipelineDeck: CI/CD Monitor** | Azure DevOps client for iPhone and iPad: projects and pipelines, searchable build logs, run control and release approvals. | [App Store](https://apps.apple.com/us/app/pipelinedeck-ci-cd-monitor/id6828979702) |
| **JSON:API Lens** | Browser-based viewer and validator for JSON:API — recursive `included` expansion, 1.1 structural validation, resolved JSON export and a relationship graph. | [Live](https://nayanbhut.github.io/jsonapi-lens/) · [Source](https://github.com/NayanBhut/jsonapi-lens) |
| **Azure Pipeline Mobile** | Unofficial Azure DevOps client for iOS and Android in React Native: project list, pipeline triggering and live build status. | [Source](https://github.com/NayanBhut/Azure-PipeLine-Mobile) |
| **Bitrise Mobile** | Unofficial Bitrise client: multi-workspace app list, build control, custom workflow parameters. | [Source](https://github.com/NayanBhut/Bitrise-Mobile) |
| **Read Along** | Chrome/Brave MV3 extension that reads any page aloud with word-level highlighting and auto-scroll. | [Chrome Web Store](https://chromewebstore.google.com/detail/read-along/daidbadgjkeambnjhaafphcbjcpngf) · [Site](https://nayanbhut.github.io/read-along-site/) |

## Open source contributions

- **mozilla-mobile/firefox-ios** · [PR #36797](https://github.com/mozilla-mobile/firefox-ios/pull/36797) (merged) — `Bugfix FXIOS-17446`: use `textInverted` for the Preview bar button label on iOS 26. iOS 26 renders the `.done`-style bar button as a filled capsule in the tint colour, so the default white label failed the 4.5:1 contrast requirement on light action tints — white on the standard `actionPrimary` (Blue30) is ~2.4:1. Applies the `textInverted` title attributes for every theme on iOS 26+ (passes 4.5:1 across all six theme palettes), with a regression test per standard theme. Fixes [#36789](https://github.com/mozilla-mobile/firefox-ios/issues/36789). (+28/−3 across 2 files)
- **open-telemetry/opentelemetry-swift** · [PR #1307](https://github.com/open-telemetry/opentelemetry-swift/pull/1307) (merged) — `fix(URLSession)`: record `error.type` for stable HTTP error responses. Under stable HTTP semantic conventions, 4xx/5xx responses set `error.type` to the string status code and drop the redundant status description, with old-convention behaviour unchanged. Added tests for 200/404/500 and a regression test (+180/−5 across 8 files). Fixes [#1203](https://github.com/open-telemetry/opentelemetry-swift/issues/1203).
- **open-telemetry/opentelemetry-swift** · [PR #1322](https://github.com/open-telemetry/opentelemetry-swift/pull/1322) (merged) — `fix(traces)`: set and preserve the W3C random trace flag. `SpanBuilderSdk.prepareSpan()` built every span context with only the sampled bit, dropping the Level 2 `random` flag on child spans and never setting it on root spans. Added `IdGenerator.generatesRandomTraceIds` (defaults to `false` for source compatibility; `RandomIdGenerator` opts in), with 11 new `SpanBuilderSdkTraceFlagsTests`. Fixes [#1319](https://github.com/open-telemetry/opentelemetry-swift/issues/1319). (+202/−4 across 5 files)
- **open-telemetry/opentelemetry-swift** · [PR #1371](https://github.com/open-telemetry/opentelemetry-swift/pull/1371) (merged) — `fix(otlp)`: re-export `OpenTelemetryProtocolExporterCommon` from the exporter targets. Exporter initializers take an `OtlpConfiguration`, but that type was not re-exported, so importing an exporter product alone was not enough to name it — even though the documentation shows exactly that code. Added an unguarded `ReExports.swift` to all three OTLP exporter targets, with regression tests importing only the exporter modules. Fixes [#1368](https://github.com/open-telemetry/opentelemetry-swift/issues/1368). (+75/−0 across 6 files)
- **open-telemetry/opentelemetry-swift** · [PR #1372](https://github.com/open-telemetry/opentelemetry-swift/pull/1372) (merged) — `fix(exporters)`: make trait stubs conform to the exporter protocols. Without its trait an exporter stub did not conform to `SpanExporter`/`MetricExporter`/`LogRecordExporter`, so client code failed with a conformance error and the missing-trait message never appeared. Stubs in the gRPC, gRPC-Swift2, Prometheus and Jaeger exporters now conform (`export`/`flush`/`forceFlush` return `.failure`; the types remain unavailable to consumers), verified by compiling an external client without traits. Fixes [#1366](https://github.com/open-telemetry/opentelemetry-swift/issues/1366). (+125/−14 across 6 files)
- **nicklockwood/SwiftFormat** · [PR #2992](https://github.com/nicklockwood/SwiftFormat/pull/2992) (merged) — `privateSwiftUIDynamicProperties`: don't make parent-injected SwiftUI properties `private`. The rule made `@ObservedObject` private, which also made the synthesized memberwise initializer private, so a parent view could no longer construct the child. Added a `--preserve-swiftui-property-wrapper-access-control` option (comma-delimited, accepted with or without `@`), defaulting to `@Binding,@ObservedObject`; `public`/`open` behaviour unchanged. New tests for the option and the internal/public split. Fixes [#2989](https://github.com/nicklockwood/SwiftFormat/issues/2989). (+106/−5 across 6 files)
- **apple/swift-certificates** · [PR #348](https://github.com/apple/swift-certificates/pull/348) (merged) — `OCSPCertID` hash normalization matched `.sha1UsingNil` in its SHA-512 branch (a copy-paste typo masked by the SHA-1 case above it), so the explicit-null `.sha512UsingNil` form was only handled by the `default:` fallthrough. Corrected the pattern and added `testCertIDNormalizesHashAlgorithm`, a round-trip test over every algorithm form. Fixes [#273](https://github.com/apple/swift-certificates/issues/273). (+28/−1 across 2 files)
- **MervinPraison/PraisonAI** · [PR #6737](https://github.com/MervinPraison/PraisonAI/pull/6737) (merged) — `fix(code)`: reach the ACP CLI handler through the wrapper bridge. `praisonai serve acp`, `praisonai acp` and the legacy CLI path imported from a module that no longer exists after the C0–C6 extraction; re-routed them to the single implementation in the bridge. (+174/−6 across 5 files). Fixes [#6727](https://github.com/MervinPraison/PraisonAI/issues/6727).
- **neuml/txtai** · [PR #1734](https://github.com/neuml/txtai/pull/1734) (merged) — `Cluster.limit` now bounds search limits below one the same way a single index does (1–250). A limit of `0` previously fell back to the default of 10 and a negative limit sliced results from the end, so a cluster and a single index returned different results for the same request; a bound `LIMIT` parameter still resolves first, and SQL `LIMIT` precedence is unchanged. Fixes [#1733](https://github.com/neuml/txtai/issues/1733). (+15/−3 across 2 files)
- **neuml/txtai** · [PR #1692](https://github.com/neuml/txtai/pull/1692) (merged) — `IVFSparse.nprobe()` now holds the probe count at one or above, so a zero probe count can't scan no blocks. Fixes [#1691](https://github.com/neuml/txtai/issues/1691). (+21/−2)
- **neuml/txtai** · [PR #1690](https://github.com/neuml/txtai/pull/1690) (merged) — `IVFSparse.nlist` now caps the cluster count at the training-set size, so a small index can't request more clusters than rows. Fixes [#1689](https://github.com/neuml/txtai/issues/1689). (+98/−75)
- **i-am-bee/beeai-framework** · [PR #2058](https://github.com/i-am-bee/beeai-framework/pull/2058) (merged) — `fix(adapters)`: keep the conversation across A2A tasks in one context. The TypeScript `A2AServer` reset agent memory on every task and seeded it only with that task's `history`, so a follow-up task sharing a `contextId` lost the earlier turns (the Python server keeps memory per `context_id`). `BaseA2AAgentExecutor` now keeps one memory per context id. Fixes [#2056](https://github.com/i-am-bee/beeai-framework/issues/2056). (+79/−6 across 2 files)
- **strands-agents/harness-sdk** · [PR #6881](https://github.com/strands-agents/harness-sdk/pull/6881) (merged) — `fix(gemini)`: send function responses in their own user turn (TypeScript port of the Python fix in #6699). Vertex AI rejects a user turn whose function responses are followed by text — the shape produced when the summarize strategy replays history ending in tool results. `formatMessages` now splits such a turn into a function-response turn followed by a second user turn for the remaining parts, with tests mirroring the Python SDK. Fixes [#6863](https://github.com/strands-agents/harness-sdk/issues/6863). (+54/−4 across 2 files)

## Shipped apps

| App | Role | Store |
| :-- | :-- | :-- |
| Under Armour ME | Lead iOS Developer | [App Store](https://apps.apple.com/ae/app/under-armour-me-shop-online/id1591394964) |
| Nike ME | Senior iOS Developer | [App Store](https://apps.apple.com/ae/app/nike-sportswear-sneakers/id6444790147) |
| Sun & Sand Sports | Senior iOS Developer | [App Store](https://apps.apple.com/us/app/sun-sand-sports-shop-online/id1163601891) |
| PipelineDeck: CI/CD Monitor | iOS Developer | [App Store](https://apps.apple.com/us/app/pipelinedeck-ci-cd-monitor/id6828979702) |
| Medznat · Trophy Cloud · Anco Turf | iOS Developer | [Medznat](https://apps.apple.com/in/app/medznat/id1111506408) · [Trophy Cloud](https://apps.apple.com/us/app/trophy-cloud/id1399027300) · [Anco Turf](https://apps.apple.com/au/app/anco-turf/id1477293063) |

## Toolkit

```text
Language      Swift, Objective-C
UI            SwiftUI, UIKit, AppKit, Catalyst, Auto Layout, SnapKit
Concurrency   async/await, actors, Sendable, @MainActor, strict concurrency checking
Architecture  MVVM, Clean Swift, VIPER
Data          CoreData, SwiftData, CloudKit, SQLite, Keychain
Networking    URLSession, Alamofire, REST, GraphQL, gRPC, JSON:API, WebSockets
Testing       XCTest, XCUITest, TDD, Instruments (Time Profiler, Leaks)
CI/CD         fastlane, Bitrise, GitHub Actions, Azure Pipelines, Jenkins, TestFlight
AI tooling    MCP servers in Swift, Ollama, Claude, Cursor, GitHub Copilot
Infra         Docker, AWS EC2, Oracle Cloud, Unix
```

## Writing

Blog posts and case studies on the portfolio site:

- [JSON:API is not JSON: resolving relationships you cannot see](https://nayanbhut.github.io/blog/jsonapi-is-not-json/)
- [Reviewing a 237k-character PR diff without truncation](https://nayanbhut.github.io/blog/reviewing-a-237k-character-pr-diff/)
- [Shipyard Connect: shipping a Mac App Store tool for App Store Connect](https://nayanbhut.github.io/work/shipyard-connect/)
- [A strict-concurrency and security audit of a SwiftUI app](https://nayanbhut.github.io/open-source/swift6-security-audit/)
- [Reviewing every line of a 237k-character pull request](https://nayanbhut.github.io/open-source/pr-review-chunking/)

[All writing →](https://nayanbhut.github.io/blog/)

## Contact

[nayanbhut989@gmail.com](mailto:nayanbhut989@gmail.com) · [LinkedIn](https://www.linkedin.com/in/nayan-bhut-4318b199) · [nayanbhut.github.io](https://nayanbhut.github.io)

Ahmedabad, India · open to remote and relocation across India
