# Embedra product website

A small static website for Embedra, an AWS Marketplace AMI that runs PostgreSQL 16 with pgvector on Amazon Linux 2023. The site explains what the AMI includes, shows how to get started, and sends visitors to the AWS Marketplace listing.

## Brand

- **Brand name:** Embedra
- **Product title** (site and AWS Marketplace listing): "Embedra – PostgreSQL 16 with pgvector on Amazon Linux 2023 (Hardened)". Use an en dash (–).
- "Embedra" is the brand. PostgreSQL and pgvector are only named to describe what Embedra runs.
- Where the title is used: `index.html` `<title>`, the pricing card, and the footer of every page.

## Where product facts come from

Product facts come **only** from these files in the AMI project (`../pgvector-ami`):

- `../pgvector-ami/docs/usage-instructions.md`: customer-facing facts (main source)
- `../pgvector-ami/README.md`: what's in the image, build and release
- `../pgvector-ami/CLAUDE.md`: full spec of the AMI

Do not invent features, numbers, certifications, benchmarks, customer names or claims that aren't in those files. If the site needs a fact that isn't there, ask the owner and don't guess. If the AMI docs change, update the site to match.

### Facts given by the owner (not in the AMI files)

- **Regions:** "Available in all commercial AWS Regions supported by AWS Marketplace." Not GovCloud or China.
- **Who it's for:** teams on AWS that want a vector database on their own EC2 instance, in their own VPC. Example uses: AI chatbots over company documents (RAG), semantic search, recommendations. Also teams that want their data to stay inside their own AWS account.
- **Pricing:** $100 per month, billed through AWS Marketplace. A flat fee per customer subscription, no matter how many instances they run (not per instance). Site wording: "One monthly price covers all instances you run under your subscription." AWS infrastructure (EC2, EBS, S3) is billed separately by AWS. No free trial: don't mention one.
- **Privacy:**
  - The AMI collects no customer data and sends nothing to us.
  - The instance contacts Amazon Linux package repositories (run by AWS) for security updates. This traffic doesn't go to us.
  - The site is hosted on Cloudflare Pages. The host may keep basic server logs, such as IP addresses and request times, for security and operation.
  - We use no analytics and no tracking cookies.

## Rules

- Plain HTML and CSS. No framework, no build step. A little vanilla JS is fine where it helps (copy buttons on code blocks).
- Mobile-friendly, fast, clean, plain design. No stock photos.
- "Embedra" is the brand. "PostgreSQL" and "pgvector" only describe what Embedra runs; never use them as the brand or in a way that suggests Embedra is their official product. Don't use the PostgreSQL elephant logo or pgvector branding.
- Write in plain, simple language. No hype words (e.g. "blazing", "revolutionary", "seamless", "enterprise-grade", "cutting-edge", "world-class").
- Use the placeholders below for anything the owner hasn't decided yet. Spell them exactly as listed.
- Commit after each step with a clear message.

## Placeholders

| Placeholder | Meaning |
|---|---|
| `{{DOMAIN}}` | Website domain, e.g. `example.com` |
| `{{SUPPORT_EMAIL}}` | Support email address |
| `{{MARKETPLACE_URL}}` | AWS Marketplace listing URL |

Check for typos with: `grep -on '{{[^}]*}}' *.html | sort -u`

## Pages and sections

**index.html**
- Hero: one-line description, "Launch on AWS Marketplace" button (`{{MARKETPLACE_URL}}`)
- What's included
- Who it's for
- Quickstart: launch, SSH in, read the password, first vector search (copyable code blocks)
- Pricing: $100 per month (flat, per subscription, all instances), billed through AWS Marketplace; AWS infrastructure billed separately
- FAQ: security groups, `sslmode=require`, backups, updates, regions, instance types, "Do I pay for each instance?" (no: one flat monthly price)
- Support: `{{SUPPORT_EMAIL}}`
- Footer: "Not affiliated with or endorsed by the PostgreSQL Global Development Group or the pgvector project", links to docs and privacy

**docs.html**: full usage instructions: connect, find the password, first query, turn on backups, restore, OS updates (from `usage-instructions.md`)

**privacy.html**: short privacy policy: the AMI collects no customer data; update traffic goes to AWS's Amazon Linux repos, not to us; Cloudflare Pages may keep basic server logs; no analytics or tracking cookies

## Files

```
index.html     Home page
docs.html      Usage instructions
privacy.html   Privacy policy
style.css      Shared styles
copy.js        Copy buttons for code blocks
```
