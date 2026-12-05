# Localis Product Brain

This repository is the working knowledge base for Localis. GitHub is the source of truth for finalized product decisions and implementation guidance. ChatGPT supports research and product planning; Google Antigravity uses this repository when implementing approved work.

## Knowledge status

This initial capture is incomplete. It contains only material visible in the referenced ChatGPT conversation, not the full research history from the Localis Project. Treat village suggestions and product concepts below as research leads, not approved product decisions. Add source links and validation before treating them as factual or finalized.

## Working model

- **ChatGPT Localis Project:** research, product thinking, and drafts.
- **GitHub:** finalized decisions, documentation, and website code.
- **Google Antigravity:** implementation agent working from repository guidance.
- **Hostinger:** production hosting and deployment.

ChatGPT does not automatically control an open Antigravity session. The repository is the shared handoff: Antigravity must open or clone it and read the guidance and relevant product documents.

## Suggested knowledge organization

- `docs/product-foundation/`: vision, business model, audience, positioning.
- `docs/brand/`: brand, voice, visual guidance.
- `docs/experience/`: host onboarding, booking flow, content and experience design.
- `docs/research/`: sourced research, including destination and village research.
- `docs/decisions/`: dated, approved decisions and rationale.

Keep research, hypotheses, open questions, and approved decisions clearly distinguished.

## Change and deployment workflow

1. Record an approved product decision in GitHub.
2. Antigravity implements the requested change on a feature branch.
3. Review the pull request and a preview or staging deployment.
4. Merge only after review.
5. Deploy production from the approved production branch through Hostinger.
6. Roll back by reverting the merge or redeploying the last known-good revision.

Do not store credentials, API keys, or deployment secrets in this repository.

## Research lead: villages near Jagatsukh

The referenced conversation proposed investigating a heritage village circuit around Manali, Naggar, and the left bank of the Beas Valley. It described cultural themes to investigate: Kath-Kuni architecture, Devta traditions, agriculture, folklore, local food, and everyday village life.

### Places mentioned

- **Naggar:** suggested as a high-priority heritage research lead; possible experience concepts included a heritage walk, architecture exploration, traditional food with a local family, and stories of the old Kullu kingdom. The conversation estimated it at about 12 km from Jagatsukh; verify distance and all claims before publication.
- **Rumsu:** suggested for investigation around village life, trails, local homes, and agriculture; concepts included a village walk, cooking, orchard visit, folklore, and guided forest walks.
- **Goshal:** named as another possible village target, but the available conversation excerpt does not preserve its supporting description.

These are unverified planning leads, not confirmed claims about current community practices, access, or host availability. Validate details with local sources and residents, and obtain consent before designing or marketing community-based experiences.

## Missing material

The full Localis research and finalized approaches are not available in this project mirror. This repository should be expanded from the original research files and project conversations before it is treated as the complete Localis product brain.
