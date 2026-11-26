# Hi, I'm Shubham

I work on backend systems, Kubernetes inference routing, and the web interfaces around them. I contribute to [Kthena](https://github.com/volcano-sh/kthena), [Mifos](https://github.com/openMF), and [Kuadrant](https://github.com/Kuadrant).

My recent work includes request draining during router shutdown, an AI assistant inside Mifos X, and fixes to authentication and API tooling.

## Selected contributions

**Kthena · Go / Kubernetes**
- Router waits for in-flight requests to drain before exiting on SIGTERM. [#1937](https://github.com/volcano-sh/kthena/pull/1937) (merged)
- Found a routing bug in the KV-cache-aware scheduler and measured it: the router picked the pod with less of the prompt cached in 40 out of 40 trials. [#2131](https://github.com/volcano-sh/kthena/issues/2131)
- In review: a replaced Gateway listener can reuse its port ([#2009](https://github.com/volcano-sh/kthena/pull/2009)), Gateway status follows listener changes ([#2106](https://github.com/volcano-sh/kthena/pull/2106)), and stale HTTPRoutes are removed when their Gateway is gone ([#2095](https://github.com/volcano-sh/kthena/pull/2095)).

**Mifos · GSoC '26**
- Connected the Copilot panel to its gateway over SSE, with the approval flow and response rendering (+2,387 lines). [web-app #3819](https://github.com/openMF/web-app/pull/3819) (merged)
- Built the Copilot gateway, the LLM agent that turns a typed request into banking operations. [mcp-mifosx #421](https://github.com/openMF/mcp-mifosx/pull/421) (merged)
- Recorded assistant conversations in Apache Fineract. [mcp-mifosx #652](https://github.com/openMF/mcp-mifosx/pull/652) (merged)

**Kuadrant · TypeScript**
- Stopped an empty `loadBalancing` block being emitted on every DNSPolicy. [#558](https://github.com/Kuadrant/kuadrant-console-plugin/pull/558) (merged)
- Added an automated check that the console's resource kinds stay in sync with kuadrant-operator. [#546](https://github.com/Kuadrant/kuadrant-console-plugin/pull/546) (merged)

[All 259 merged PRs](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Ashubhamkumar9199&type=pullrequests)

## Projects to explore

| Project | What it is | Worth a look for |
| --- | --- | --- |
| [Mifos Copilot](https://github.com/shubhamkumar9199/mifos-copilot-showcase) · GSoC '26 | An AI assistant inside the Mifos X web app that fills in a banking form from a typed sentence. The five operations that move money stop for the officer's confirmation, then run under their own login. | The [project page](https://shubhamkumar9199.github.io/mifos-copilot-showcase/), screenshots from the public sandbox, and the merged upstream PRs. |
| [podman-flake-triage](https://github.com/shubhamkumar9199/podman-flake-triage) | Finds flaky CI failures in Podman's GitHub Actions by comparing job results across re-run attempts, then writes a short report a maintainer can read in minutes. | A six-stage pipeline (discover → attempts → extract → fingerprint → classify → report) on one SQLite file, run against real Podman CI data. |

## Tools I work with

Go, TypeScript, Java, Python · Kubernetes, Docker, GitHub Actions · Angular, React, Spring

[LinkedIn](https://linkedin.com/in/shubham-kumar-1346b231b) · [Email](mailto:shubhamkumar9199@gmail.com) · [Twitter](https://twitter.com/heyyshubham07_)
