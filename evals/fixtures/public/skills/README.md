# Skill guidance provenance

These SKILL.md files are **verbatim, unmodified copies** from
[marketingskills](https://github.com/coreyhaines31/marketingskills) — the
open marketing skill pack written by Corey Haines, co-founder of Magister —
vendored via Magister's production fork
([Magister-Marketing/marketingskills-magister](https://github.com/Magister-Marketing/marketingskills-magister))
at commit `e639d6aaeae909656f31980f71aa4f67de11ad7d` (pack version 2.8.24,
2026-12-02), the pin Magister's agent machines run from that release. The
copies before this one were made on 2026-11-20 at
`2c38021374f4871eca784b1525be742d7ac08aa1` (pack version 2.8.23), and before
that on 2026-08-31 at `1982ce1b1206e24b0c291d3f4dc9535108505aba` (pack version
2.8.16); a run made before a refresh used the older copies, and a "with
skills" run is only comparable with a Magister run when both used the same
pack.

`attribution`, `cold-email`, `conversion-tracking` and `marketing-plan` were
copied on 2026-12-03 from the same pin, when seven tasks changed which skills
they list ([the rule](../../../../docs/TASKS.md#which-skills-a-task-lists)).

Each file's own version is in its frontmatter. At this pin:

| Benchmark path | Upstream path | Version |
|---|---|---|
| `ab-testing/SKILL.md` | `skills/ab-testing/SKILL.md` | 2.0.2 |
| `ad-creative/SKILL.md` | `skills/ad-creative/SKILL.md` | 2.9.4 |
| `ads/SKILL.md` | `skills/ads/SKILL.md` | 2.2.1 |
| `analytics/SKILL.md` | `skills/analytics/SKILL.md` | 2.3.2 |
| `attribution/SKILL.md` | `skills/attribution/SKILL.md` | 1.1.9 |
| `cold-email/SKILL.md` | `skills/cold-email/SKILL.md` | 2.0.1 |
| `competitor-profiling/SKILL.md` | `skills/competitor-profiling/SKILL.md` | 2.0.1 |
| `content-strategy/SKILL.md` | `skills/content-strategy/SKILL.md` | 2.0.2 |
| `conversion-tracking/SKILL.md` | `skills/conversion-tracking/SKILL.md` | 1.0.6 |
| `copy-editing/SKILL.md` | `skills/copy-editing/SKILL.md` | 2.0.0 |
| `copywriting/SKILL.md` | `skills/copywriting/SKILL.md` | 2.1.7 |
| `cro/SKILL.md` | `skills/cro/SKILL.md` | 2.0.1 |
| `emails/SKILL.md` | `skills/emails/SKILL.md` | 2.0.4 |
| `influencer-marketing/SKILL.md` | `skills/influencer-marketing/SKILL.md` | 1.4.3 |
| `launch/SKILL.md` | `skills/launch/SKILL.md` | 2.0.2 |
| `marketing-plan/SKILL.md` | `skills/marketing-plan/SKILL.md` | 1.2.3 |
| `seo-audit/SKILL.md` | `skills/seo-audit/SKILL.md` | 2.0.1 |
| `site-architecture/SKILL.md` | `skills/site-architecture/SKILL.md` | 2.0.0 |

How they reach the model: `assemble_prompt` in `eval_runner/bench.py` appends
each task's listed skill files to the prompt as plain-text blocks under
`## Skill guidance you should follow`. The `--no-skills` arm omits those
blocks and changes nothing else. Because the files are verbatim production
skills, they contain workspace conventions (BRAND.md checks, "ask if not
provided") that a single-shot benchmark prompt cannot satisfy; applying the
skill sensibly with only the supplied fixtures is part of what the benchmark
measures.

To refresh: copy the files from the fork checkout unchanged and update the
pinned commit and the versions above. Refresh before any run whose "with
skills" numbers will sit beside a Magister run. Do not edit the skill bodies — a benchmark-local edit
breaks the claim that the skills arm tests the shipped skill pack. Before the
2026-08-25 runs these paths held ~500-byte benchmark-written distillations;
runs recorded before then used that older guidance (each run directory
snapshots the exact prompts it sent).
