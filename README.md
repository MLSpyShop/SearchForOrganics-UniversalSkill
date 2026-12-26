# SearchForOrganics Universal AI Skill

**Version:** 2.0  
**Publisher:** SearchForOrganics.com, a venture of Landry Industries  
**Package type:** Agensi-ready ZIP with a platform-neutral Agent Skill core and adapter guidance

## Purpose

An evidence-first workflow for discovering and verifying the certified organic economy worldwide. It separates official certification evidence from marketing claims, partial retail claims, PGS records, legal exemptions, and unknowns.

## Package contents

```text
searchfororganics-certified-organic-search/
├── SKILL.md                 # Canonical entry point; Agensi/Agent Skills convention
├── skill.md                 # Lowercase compatibility copy / pointer
├── README.md
├── LICENSE                  # See licensing note below
├── references/
│   ├── global-registries.md
│   └── anti-greenwashing-rubric.md
├── adapters/
│   ├── universal-prompt.md
│   ├── claude.md
│   ├── openai-chatgpt-codex.md
│   ├── google-gemini.md
│   ├── microsoft-copilot.md
│   ├── xai-grok.md
│   └── other-models-and-frameworks.md
└── tests/
    └── compatibility-tests.md
```

## Compatibility model

The core is plain Markdown with YAML frontmatter and does not depend on one vendor's proprietary tool API. Compatibility is capability-based, not a promise that every product has a native skill importer.

- **Native skill loading:** use the platform's supported Agent Skills loader when available.
- **Adapted loading:** import or attach the core instructions using the platform's supported custom-instruction, project, agent, or workspace mechanism.
- **Prompt-only fallback:** provide `SKILL.md` and the required reference files as context, or paste the universal prompt adapter. The agent can follow the workflow only to the extent its tools permit.

A platform is not “natively compatible” merely because it can read Markdown. Confirm the exact product, plan, runtime, and tool availability before claiming native support.

## Agensi packaging

The archive includes one canonical `SKILL.md` with required YAML `name` and `description` frontmatter. Agensi's current packaging documentation says it discovers `SKILL.md` files at any depth; one such file creates one skill, while two or more create a skill pack. The lowercase `skill.md` is deliberately not another skill entry point. Keep exactly one uppercase `SKILL.md` in this package unless intentionally creating a multi-skill pack.

## Important operational limits

- Live certification status requires live access to the relevant official registry or certifier record.
- A search snippet is not Tier 1 evidence.
- Some official databases are interactive, fragmented, or not publicly searchable. Report these gaps.
- PGS is not interchangeable with statutory third-party certification.
- The skill does not itself certify operators, issue legal opinions, or guarantee exhaustive worldwide coverage.

## Licensing

The original uploaded package did not contain a clear licence grant. This ZIP therefore includes a notice that does not grant new redistribution rights. Before public redistribution or commercial listing, confirm that the package author owns or is authorized to license all included text and reference material, then replace the notice with the intended licence (for example, CC BY 4.0 or a proprietary licence).

## Test prompts

- Find verified certified organic farms, CSAs, and farmers markets near [city] using strict evidence tiers and identify unindexed certifier gaps.
- Verify an operator's current certificate, certifier, covered scope, and status; separately report any marketing claims that lack certification evidence.
- Compare organic equivalency for [product category] from [origin] to [destination], checking the current official rules.
- Audit this product page for organic claims, scope mismatches, expired certificates, and unsupported environmental marketing.
