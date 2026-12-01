# Product website for the pgvector AMI

A small static website for an AWS Marketplace AMI that runs PostgreSQL 16 with pgvector on Amazon Linux 2023. The site explains what the AMI includes, shows how to get started, and sends visitors to the AWS Marketplace listing.

## Where product facts come from

Product facts come **only** from these files in the AMI project (`../pgvector-ami`):

- `../pgvector-ami/docs/usage-instructions.md`: customer-facing facts (main source)
- `../pgvector-ami/README.md`: what's in the image, build and release
- `../pgvector-ami/CLAUDE.md`: full spec of the AMI

Do not invent features, numbers, certifications, benchmarks, customer names or claims that aren't in those files. If the site needs a fact that isn't there, ask the owner and don't guess. If the AMI docs change, update the site to match.

## Rules

- Plain HTML and CSS. No framework, no build step. A little vanilla JS is fine where it helps (copy buttons on code blocks).
- Mobile-friendly, fast, clean, plain design. No stock photos.
- "PostgreSQL" and "pgvector" describe what the product runs. They are not the brand. Don't use the PostgreSQL elephant logo or pgvector branding.
- Write in plain, simple language. No hype words (e.g. "blazing", "revolutionary", "seamless", "enterprise-grade", "cutting-edge", "world-class").
- Use the placeholders below for anything the owner hasn't decided yet. Spell them exactly as listed.
- Commit after each step with a clear message.

## Placeholders

| Placeholder | Meaning |
|---|---|
| `{{BRAND_NAME}}` | Product / brand name |
| `{{DOMAIN}}` | Website domain, e.g. `example.com` |
| `{{PRICE}}` | Software price (billed through AWS) |
| `{{SUPPORT_EMAIL}}` | Support email address |
| `{{MARKETPLACE_URL}}` | AWS Marketplace listing URL |

Check for typos with: `grep -on '{{[^}]*}}' *.html | sort -u`

## Pages and sections

**index.html**
- Hero: one-line description, "Launch on AWS Marketplace" button (`{{MARKETPLACE_URL}}`)
- What's included
- Who it's for
- Quickstart: launch, SSH in, read the password, first vector search (copyable code blocks)
- Pricing: `{{PRICE}}`, billed through AWS
- FAQ: security groups, `sslmode=require`, backups, updates, regions
- Support: `{{SUPPORT_EMAIL}}`
- Footer: "Not affiliated with or endorsed by the PostgreSQL Global Development Group or the pgvector project", links to docs and privacy

**docs.html**: full usage instructions: connect, find the password, first query, turn on backups, restore, OS updates (from `usage-instructions.md`)

**privacy.html**: short privacy policy: the AMI collects no customer data; the site uses no tracking

## Files

```
index.html     Home page
docs.html      Usage instructions
privacy.html   Privacy policy
style.css      Shared styles
copy.js        Copy buttons for code blocks
```
