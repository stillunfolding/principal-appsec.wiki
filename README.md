# Principal AppSec Knowledge Base

A knowledge base, reference, and interview-preparation repository for Application Security at the Principal Engineer level. Maintained in Markdown, used in Obsidian, versioned in git.

## Start here

- `00 Meta/Start Here.md` — how to use and extend this knowledge base.
- `00 Meta/Map of Content.md` — the top-level index.
- `00 Meta/Core Frameworks.md` — decision-making framework, mastery levels, operating principles.
- `00 Meta/Knowledge Page Template.md` — the required structure for every knowledge page.

## Structure

- `00 Meta/` — navigation, frameworks, and the page template.
- `01 The Principal Role/` … `19 Leadership and Strategy/` — knowledge domains, one folder per domain, each with a `README.md` index.
- `20 Interview Preparation/` — technical, system design, and behavioral interview material.
- `21 Operational Playbooks/` — step-by-step guides for recurring security activities.
- `22 Templates and Checklists/` — reusable document templates.
- `23 Case Studies and Labs/` — real-world case studies, labs, and personal experience.
- `24 Professional Development/` — learning roadmap, self-assessment, gap tracking.

`03 Application Vulnerabilities/` and `20 Interview Preparation/` contain subfolders (Web, APIs, Systems, Mobile / Technical, System Design, Behavioral), each with its own README.

## Conventions

- Every knowledge page uses the template in `00 Meta/Knowledge Page Template.md` and carries frontmatter: `type`, `domain`, `mastery` (L0–L5), `target_mastery`, `status`, `last_reviewed`, `tags`.
- Obsidian wikilinks (`[[...]]`) resolve by filename, so links in the domain READMEs work regardless of folder; create new pages inside the domain folder the README lives in.
- Domain READMEs are the single source of truth for what exists; a page not linked from its README is lost.
- Target mastery is L4–L5 in core domains (see `00 Meta/Core Frameworks.md`).
