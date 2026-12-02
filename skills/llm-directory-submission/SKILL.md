---
name: "llm-directory-submission"
description: "Get a SaaS, AI tool or MCP server cited by ChatGPT, Perplexity and Google AI Overview by listing it on the directories, registries and profiles LLMs trust, measured before and after."
---

# LLM directory submission

AI answer engines decide which products to recommend partly by cross-checking third-party sources: software review sites, "alternatives" pages, registries, launchpads and entity profiles. This skill gets a product listed on those sources with consistent facts, in the order most likely to move AI visibility, and measures the effect.

The workflow: baseline -> manifest -> entity foundation -> agent registries -> 5 submission waves -> re-measure. Log every attempt in `submissions-log.json` so a rerun skips what is done.

## Step 0: Scope and baseline (before any submission)

1. Confirm with the user: the product, the 5-10 buyer questions it should win ("best X for Y", "X alternatives", "how to do Z"), the top 3 competitors, and the budget for paid listings (default: zero).
2. Run a baseline AI visibility check on those questions. If the `ai-visibility-audit` skill is available, use it; otherwise ask each question in ChatGPT, Perplexity and Google AI Overview and record whether the product is mentioned, cited, or absent, and which competitors and which sources are cited.
3. Save the result as `ai-visibility-baseline.json`. The cited sources list is the most valuable output: any directory that AI already cites for competitors moves to the top of the queue.

## Step 1: Prepare `submission-manifest.json` once

Build `submission-manifest.json` in the project root. Read the codebase, `package.json`, landing page metadata and public `/images` assets first, and ask the user only for missing facts:

```json
{
  "product": {
    "name": "YourProduct",
    "legal_entity": "YourCompany AG",
    "slug": "yourproduct",
    "domain": "yourproduct.com",
    "url": "https://yourproduct.com",
    "pricing_url": "https://yourproduct.com/pricing",
    "contact_email": "press@yourproduct.com",
    "contact_page": "https://yourproduct.com/contact",
    "privacy_url": "https://yourproduct.com/privacy",
    "terms_url": "https://yourproduct.com/terms",
    "founded_year": 2026,
    "hq_country": "Switzerland",
    "languages": ["en", "de"]
  },
  "entity": {
    "canonical_one_liner": "YourProduct is a [category] that helps [audience] [outcome].",
    "category_terms": ["primary category phrase buyers use", "secondary phrase"],
    "same_as": [
      "https://www.linkedin.com/company/yourproduct",
      "https://github.com/yourorg/yourproduct",
      "https://www.crunchbase.com/organization/yourproduct"
    ]
  },
  "copy": {
    "tagline_40c": "Plain-English value prop (<=40c)",
    "tagline_60c": "Search-intent headline naming what the tool does (<=60c)",
    "mcp_description_100c": "Strict <=100 character summary required by Official MCP Registry validator.",
    "awesome_list_bullet": "- [YourProduct](https://yourproduct.com) - Factual one-line description with zero hype.",
    "description_160c": "15-25 word summary stating who it is for, what input it takes, and what output it produces (<=160c).",
    "description_500c": "Two-paragraph factual overview (around 500 chars) covering the core workflow, integrations and concrete differentiators.",
    "key_features": [
      "Concrete input -> output capability",
      "Verification, speed, or accuracy guarantee",
      "API, CLI, SKILL.md, or MCP integration support",
      "Export formats or team controls"
    ],
    "faq": [
      {"q": "What is YourProduct?", "a": "Answer in 1-2 factual sentences."},
      {"q": "How is YourProduct different from CompetitorA?", "a": "One concrete, verifiable difference."}
    ]
  },
  "taxonomy": {
    "primary_category": "Developer Tools / AI Tools / SaaS",
    "tags": ["ai", "saas", "developer-tools", "automation"],
    "competitors_replaced": ["CompetitorA", "CompetitorB", "CompetitorC"],
    "pricing_model": "Freemium",
    "starting_price_usd": 19,
    "free_tier_details": "Exact free tier or trial allowance"
  },
  "assets": {
    "favicon_64": "https://yourproduct.com/favicon.ico",
    "logo_square_512": "https://yourproduct.com/logo-512x512.png",
    "og_image_1200x630": "https://yourproduct.com/og.png",
    "screenshots_16x9": [
      "https://yourproduct.com/screenshots/01-hero-1280x800.png",
      "https://yourproduct.com/screenshots/02-workflow-1280x800.png",
      "https://yourproduct.com/screenshots/03-output-1280x800.png"
    ]
  },
  "agent_and_mcp": {
    "mcp_endpoint": "https://yourproduct.com/mcp",
    "github_repo": "https://github.com/yourorg/yourproduct"
  }
}
```

**Consistency rule:** every listing uses the same `canonical_one_liner`, category terms, pricing and founding facts. Answer engines trust facts that agree across sources; conflicting descriptions dilute the entity.

## Step 2: Entity foundation on your own site

Before submitting anywhere, make the product's own site easy for crawlers and LLMs to read, because directory listings link back to it:

- **`/llms.txt`:** short Markdown summary of the product, key pages and docs.
- **Schema.org JSON-LD:** `Organization` (with `sameAs` = the `entity.same_as` list) and `SoftwareApplication` (name, category, offers/price, operatingSystem) on the home page; `FAQPage` with the manifest FAQ where it is visible on the page.
- **Crawler access:** check `robots.txt` does not block the AI crawlers the user wants to be found by (for example `OAI-SearchBot`, `PerplexityBot`, `Google-Extended`). Changing crawler rules is the user's decision; report what is set and ask.
- **Indexing:** verify the site in Google Search Console and Bing Webmaster Tools and submit the sitemap; several answer engines draw on these search indexes.
- **Comparison and alternatives pages:** if the product has none, suggest `/vs/<competitor>` and `/alternatives` pages with factual tables, since "X alternatives" questions are a common AI query.

## Step 3: Entity profiles

Create or complete the profiles that knowledge graphs and LLMs use to resolve who a company is. Use the manifest facts verbatim:

- **LinkedIn company page**, **Crunchbase**, **GitHub organization** (README with the one-liner), **Product Hunt maker profile**.
- **Wikidata:** only if the product meets Wikidata's notability policy (independent coverage exists). Never create an item that does not qualify.

## Step 4: One repo, 15+ MCP and agent registries (if you ship an MCP server or `SKILL.md`)

Six small files in the public GitHub repo let agent marketplaces index the product:

1. **`server.json`:** keep `description` strictly <= 100 characters or the Official MCP Registry validator rejects it.
2. **`glama.json`:** `{ "$schema": "https://glama.ai/mcp/schemas/server.json", "maintainers": ["your-github-handle"] }` (needed to claim on Glama and pass `awesome-mcp-servers` CI).
3. **`.cursor-plugin/plugin.json` + `.mcp.json`:** indexed by Cursor Marketplace and `cursor.directory`.
4. **`.claude-plugin/plugin.json` + `.mcp.json`:** indexed by Claude Code plugin directories.
5. **`gemini-extension.json` + repo topic `gemini-cli-extension`:** indexed by the Gemini CLI Extensions gallery.
6. **`SKILL.md`:** indexed by `skills.sh`, ClawHub (`clawhub.ai`) and MCP Market (`mcpmarket.com`).

Then publish once to the Official MCP Registry so downstream directories (`glama.ai`, `pulsemcp.com`, `mcp.directory`, `apitracker.io`, `claudemcp.org`) sync:

```bash
brew install mcp-publisher
mcp-publisher login github
mcp-publisher publish
```

## Step 5: Work through the 5 waves

**Prioritise by evidence.** Start with any directory that appeared in the baseline as a source AI cites for competitors, then follow the waves. DR values and submit URLs change: confirm each target is live and has a free path before submitting.

### Wave 1: Software review sites (highest LLM citation value)

| Directory | DR | Submit URL | Notes |
| --- | --- | --- | --- |
| **G2** | 91 | `https://sell.g2.com/create-a-profile` | Free vendor profile; frequent B2B citation source |
| **Capterra / GetApp / Software Advice** | 90 | `https://www.gartner.com/en/digital-markets/Role-Selection` | One Gartner Digital Markets application lists on all 3 |
| **GoodFirms** | 86 | `https://www.goodfirms.co/get-listed` | Free vendor profile, 3-7 business days |
| **AlternativeTo** | 81 | `https://alternativeto.net/manage-item/` | Free dofollow link, 1-5d review; strong for "X alternatives" questions |
| **ProvenExpert** | 81 | `https://www.provenexpert.com/en-us/registration/` | Free profile, live after registration |
| **Awesome Tools** | 80 | `https://awesome.tools/submit` | Free verified listing or paid featured launch; JSON API |
| **SaaSHub** | 80 | `https://www.saashub.com/submit` | Free dofollow link (2-4w) or paid fast-track |
| **StackShare** | 78 | `https://stackshare.io/submit` | Free developer tool profile |
| **SoftwareWorld** | 74 | `https://www.softwareworld.co/register/` | Free vendor listing |
| **Alternative.me** | 73 | `https://alternative.me/how-to/submit-software/` | Free software listing |
| **LibHunt** | 72 | `https://www.libhunt.com/repo/submit` | Developer and open-source tools |
| **Tekpon** | 68 | `https://tekpon.com/get-listed/` | Free SaaS vendor profile |

After each review-site listing goes live, help the user plan how to ask real customers for honest reviews (a short email they send themselves). Never write or post reviews on anyone's behalf.

### Wave 2: MCP and AI agent registries
- GitHub MCP Registry (`https://github.com/mcp`, pulls from Official MCP Registry)
- OpenAI ChatGPT App Directory (`https://chatgpt.com/apps`)
- Cursor Marketplace (`https://cursor.com/marketplace/publish`) and `cursor.directory`
- ClawHub Skills Registry (`https://clawhub.ai/`)
- Official MCP Registry (`https://modelcontextprotocol.io/registry/quickstart`)
- Smithery (`https://smithery.ai/`), Glama (`https://glama.ai/mcp/servers`), LobeHub MCP (`https://lobehub.com/mcp`)
- `mcpservers.org` (`https://mcpservers.org/submit`) and MCP Market (`https://mcpmarket.com/submit`)

### Wave 3: Startup and developer launchpads
- Hacker News Show HN (`https://news.ycombinator.com/submit`) and Product Hunt (`https://www.producthunt.com/posts/new`)
- Fazier, Twelve Tools, Findly.tools, Peerlist Launchpad, BetaList, PeerPush, Uneed, LaunchIgniter, DevHunt

Launchpads work best as a planned launch day: prepare the post, first comment and maker story in advance and let the user post them.

### Wave 4: AI tool directories
- ShowMeBest.AI, Good AI Tools, AI Agents Directory, Supertools / The Rundown, Insidr.ai, `aidirectori.es`, AItrendytools, Foundr.ai, DokeyAI, Easy With AI

### Wave 5: Web design galleries (once the landing page is polished)
- One Page Love, Land-book, Recent Design, Lapa Ninja, Minimal Gallery, Hover States, Curated Design, Footer Design, TOOOLS.design

## Step 6: Re-measure and report

4-8 weeks after the main waves, rerun the Step 0 questions and compare with `ai-visibility-baseline.json`. Report:

- Mentions and citations per engine, before vs after
- Which of the product's listings now appear as cited sources
- Listings still pending, rejected or unverified (from `submissions-log.json`)
- Next actions: directories competitors are cited from that the product is still missing

## Rules for agent submissions

1. **Confirm before submitting.** Show the user the target and the exact copy, and submit only after they approve. Batch approvals per wave are fine.
2. **No unapproved spend.** Free tiers only unless the user approves a specific paid option. On a paywall with no free path, log `status: "skipped_paid_only"` and move on.
3. **User-owned steps.** Account sign-ups, passwords, CAPTCHAs, verification codes, terms acceptance and payments are handed to the user.
4. **Contact privacy.** Use the product brand name, `"Media Relations"`, a role email (`press@<domain>`), empty phone/address fields and `https://<domain>/contact`. Never submit personal phone numbers, home addresses or internal holding-company names.
5. **Factual copy.** No em dashes, emojis or hype words ("unleash", "revolutionize", "seamless", "game-changing"). Every claim must be verifiable on the product's site; LLMs and editors both penalise inflated copy.
6. **Official agent endpoints first.** If a directory documents a JSON, MCP or `/llms.txt` submission path, prefer it over the browser form.
7. **Visible fields only.** Fill only fields a person would see and fill; leave hidden inputs and "leave this empty" fields untouched.
8. **Embedded forms.** If `/submit` embeds a Tally, Typeform, Airtable, Paperform or Fillout widget, open the standalone form URL in its own tab.
9. **Assets ready first.** 512x512 PNG and 48x48 WebP logos, a 1200x630 OG image, three 1280x800 screenshots (<300 KB).
10. **GitHub Awesome PRs.** Read `CONTRIBUTING.md`, the PR template, workflows and the last 3 merged PRs first. Respect repos that restrict AI-submitted PRs or SaaS products. Edit the real source-of-truth file, match ordering and punctuation, strip `?ref=`/UTM parameters, and use a collision-safe fork name (`<repo>-<upstream-owner>`).
11. **Log everything.** Check `submissions-log.json` before each target and append a receipt after each attempt:

```json
{
  "name": "AlternativeTo",
  "url": "https://alternativeto.net",
  "submissionUrl": "https://alternativeto.net/manage-item/",
  "wave": 1,
  "status": "submitted",
  "liveOrPrUrl": "https://alternativeto.net/software/yourproduct/",
  "citedByAI": false,
  "submittedAt": "2026-12-02T16:00:00Z",
  "notes": "Free dofollow path, moderator review pending"
}
```

Statuses: `submitted`, `live`, `pending_verification`, `rejected`, `skipped_paid_only`, `skipped_not_eligible`.
