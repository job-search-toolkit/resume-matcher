# Resume Matcher

AI-powered resume ↔ job description matching service for job seekers.

Paste your resume and a job description — get a detailed analysis of how well you match, what's missing, and how to improve.

## Features

- **Multi-dimensional matching** — Analyzes fit across 10 categories: roles, skills, experience, education, industry, certifications, languages, region, people management, seniority
- **Weighted scoring (0-10)** — Must-have vs nice-to-have vs must-not requirements with configurable criticality levels
- **Red/Yellow flags** — Detects career risks: job hopping, overqualification, career downgrades, employment gaps
- **Resume optimization** — Suggests improvements, ATS keyword optimization, generates tailored resume versions
- **Multiple interfaces** — Web UI, Telegram bot, CLI, Claude MCP tool

## Architecture

```
packages/
  core/          # Matching engine, scoring, LLM abstraction
  web/           # Next.js web interface (Cloudflare Pages)
  bot/           # Telegram bot
  cli/           # Command-line tool
  mcp/           # Claude MCP server
```

## Tech Stack

- **Runtime**: TypeScript, Node.js
- **LLM**: Cloudflare Workers AI (free) → Gemini → Groq → OpenAI (fallback chain)
- **Hosting**: Cloudflare Workers + Pages + D1 + R2
- **Free tier**: 5 analyses/day per user

## Quick Start

```bash
# Install dependencies
npm install

# Run web UI locally
npm run dev:web

# Run CLI
npx resume-match analyze --resume cv.pdf --jd job.txt

# Run Telegram bot
npm run dev:bot
```

## Assessment Categories

| Category | What it checks |
|----------|---------------|
| Previous Roles | Job title matching (synonyms, abbreviations) + responsibilities overlap |
| Industry & Sector | Direct industry match + implied fit via consulting/vendor/outsource |
| Knowledge & Skills | Explicit mentions + inferred from responsibilities |
| Years of Experience | Total + in specific context, with 30% tolerance |
| Education | Degree level equivalencies + field of study by meaning |
| Certifications | Exact match + equivalent certs + same field lower level |
| Languages | Stated proficiency + implied from education/work location |
| Region | Explicit location + indirect via cross-border roles |
| People Management | Team size + composition matching |
| Seniority | Level detection + over/under qualification flags |

## Scoring

- **Match**: All must-haves fit → Score 7-10
- **Partial Match**: MustScore ≥ 0.60 → Score 4.8-7
- **Mismatch**: MustScore < 0.60 → Score 0-4.8

Formula: `Score = 8 × MustScore + 2 × NiceScore − 3 × MustNotViolation`

## Contributing

See [issues](https://github.com/job-search-toolkit/resume-matcher/issues) for available tasks. Good first issues are tagged with `good first issue`.

## Part of [Job Search Toolkit](https://github.com/job-search-toolkit)

| Tool | Description |
|------|-------------|
| **[resume-matcher](https://github.com/job-search-toolkit/resume-matcher)** | Resume ↔ JD matching & optimization |
| [linkedin-optimizer](https://github.com/job-search-toolkit/linkedin-optimizer) | LinkedIn profile analysis & improvement |
| [linkedin-auto-apply](https://github.com/job-search-toolkit/linkedin-auto-apply) | Chrome extension for automated LinkedIn applications |
| [cover-letter-gen](https://github.com/job-search-toolkit/cover-letter-gen) | Tailored cover letter generation |
| [interview-prep](https://github.com/job-search-toolkit/interview-prep) | AI-powered interview preparation |

## License

MIT
