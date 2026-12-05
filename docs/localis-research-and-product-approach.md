# Localis Research and Product Approach

**Status:** Research and proposed approach captured from available Localis ChatGPT project conversation. This is not a claim that every idea has been approved. Validate factual claims and mark decisions FINAL only after explicit approval.

## Product knowledge workflow

Localis uses four systems with distinct roles:

- **ChatGPT Localis Project:** research, product thinking, and draft approaches.
- **GitHub Localis Brain:** source of truth for finalized decisions and documentation.
- **Google Antigravity:** coding agent that reads the repository and implements approved work.
- **Hostinger:** production hosting and publishing.

The shared repository is the handoff between ChatGPT and Antigravity. A shared GitHub account does not by itself connect ChatGPT to an open Antigravity session.

### Knowledge states

- **FINAL:** Approved decisions Antigravity should follow.
- **RESEARCH:** Findings and ideas that have not been approved.
- **PROPOSED:** Approaches awaiting a decision.

Recommended rule: research in ChatGPT, finalize the approach, then publish the finalized Markdown to GitHub. Keep tentative material clearly marked so it does not become an implementation requirement by accident.

## Suggested repository organization

```text
docs/
├── 00-product-foundation/
│   ├── vision.md
│   ├── business-model.md
│   ├── target-audience.md
│   └── brand-positioning.md
├── 01-brand-identity/
│   ├── brand-guidelines.md
│   ├── tone-of-voice.md
│   └── visual-guidelines.md
├── 02-product-strategy/
│   ├── product-roadmap.md
│   ├── booking-flow.md
│   ├── host-onboarding.md
│   └── revenue-model.md
├── 03-experiences/
│   ├── experience-template.md
│   ├── categories.md
│   ├── inventory/
│   └── destinations/
├── 04-design-system/
│   ├── colors.md
│   ├── typography.md
│   ├── components.md
│   └── responsive-guidelines.md
├── 05-technical/
│   ├── architecture.md
│   ├── integrations.md
│   └── deployment.md
└── 06-decisions/
    └── product-decisions.md
```

## Antigravity working instructions

Antigravity should open the repository, pull the latest changes, read the root README and relevant files under `docs/`, understand the existing architecture, follow approved decisions, and flag conflicts rather than inventing requirements. A root `AGENTS.md` can carry these standing instructions. The product-specific example from the discussion was:

- Localis is a platform for discovering and booking authentic local experiences in Himachal Pradesh.
- Follow the approved design system, preserve consistency, prioritize mobile responsiveness, and use accessible patterns.
- Preserve existing functionality and reuse components where appropriate.
- Do not expose credentials or API keys.
- Do not deploy to production without explicit approval.

These are proposed agent instructions from the conversation, not separately confirmed product decisions.

## Website development and release workflow

1. Discuss and finalize the feature requirements.
2. Record the approved approach in GitHub.
3. Have Antigravity implement on a separate development branch.
4. Check desktop and mobile behavior, forms, booking flow, and existing functionality.
5. Review and merge the approved pull request.
6. Deploy through Hostinger only after approval, then verify the live site.

First inspect the existing repository and determine how Hostinger deployment currently works. The conversation listed three possibilities: automatic deployment from GitHub's main branch, direct publishing through Antigravity, or manual upload. This is still an open question; do not assume which is in use.

## Village targeting near Jagatsukh

### Strategic framing

The research proposed exploring a heritage village circuit around Manali, Naggar, and the left bank of the Beas Valley. Potential cultural themes to investigate include Kath-Kuni architecture, Devta traditions, agriculture, folklore, local food, and everyday village life.

Do not market places as “untouched” or “undiscovered.” Focus on the people, stories, living traditions, and respectful experiences that residents choose to share. Confirm local interest and consent before listing any host or community experience.

### Village research leads

These are leads from the conversation, not verified destination profiles or confirmed host inventory.

| Place | Lead from the research | Experience concepts to investigate |
|---|---|---|
| **Jagatsukh** | Anchor location for the initial exploration area. | Village heritage, temples, local families, forest walks, traditional food. |
| **Bhanara** | Elevated village above Jagatsukh; forest surroundings were noted. | Village hike and local hospitality. |
| **Shooru** | Near the entrance to Hamta Nullah; Sharvali Devi temple was mentioned. | Temple heritage and village walk. |
| **Naggar** | Historic Kullu capital; traditional houses, temples, wooden architecture, and local art were highlighted. Approximate distance from Jagatsukh was stated as 12 km and needs verification. | Heritage walk, Kath-Kuni architecture, meal with a local family, stories of the old Kullu kingdom. |
| **Rumsu** | Naggar-region lead for village life, trails, homes, and agriculture. | Old village walk, cooking, orchard visit, local folklore, guided forest walk. |
| **Hallan Valley / Hallan-1** | Heritage-preservation initiative around traditional Kullu homes and architecture was mentioned; verify details and scope. | Traditional house exploration, village life, food, farming/orchards, heritage walk. |
| **Karajan** | Rural settlement in the Naggar-Jagatsukh belt. | Village life, farming, local food. |
| **Goshal** | Old Manali side; traditional settlement and local lifestyle were proposed for exploration. | Village and temple walk, farming, traditional meal, conversations with families and artisans. |
| **Vashisht** | Temple, hot springs, and spiritual heritage were noted. | Temple and heritage walk, local legends, food, stories of springs and traditions. |
| **Gajan** | The conversation mentioned Devi Docha Mocha temple and historic wooden sculptures; verify before relying on this claim. | Temple heritage, local deity traditions, village walk, wooden craftsmanship stories. |
| **Burwa** | Traditional settlement toward Solang Valley. | Mountain village life and farming. |
| **Sethan** | Himalayan settlement above the Hamta region. | Local lifestyle, mountain walks, seasonal and winter culture. |

Distances, heritage claims, current practices, access, and host availability need independent confirmation with reliable sources and local residents.

### Proposed phased exploration

This was a suggested sequencing, not a confirmed rollout plan:

1. **Cluster 1:** Jagatsukh – Bhanara – Shooru. Explore village heritage, temples, local families, forest walks, and traditional food.
2. **Cluster 2:** Naggar – Rumsu – Hallan Valley – Karajan. Explore Kath-Kuni architecture, Kullu history, homes, farming, crafts, and food.
3. **Cluster 3:** Goshal – Burwa – Sethan – Vashisht. Explore mountain village life, spiritual traditions, food, seasonal activities, and longer stays.

The conversation's strongest proposed follow-up locations after Jagatsukh were Naggar, Hallan Valley, and Bhanara, representing royal history, heritage preservation, and village life respectively. Treat this as prioritization to validate, not a finalized target-market decision.

### Village evaluation questions

Use these questions before deciding whether to onboard a village or design an experience:

1. Are local traditions actively practised, and how do residents describe them?
2. Which older architectural features remain, and are they accessible to visitors?
3. What local histories, folklore, and Devta traditions can residents choose to share?
4. Which traditional foods are still prepared, by whom, and in what context?
5. Are farming, orchards, weaving, or traditional crafts part of current livelihoods?
6. Are families interested in hosting visitors, and under what conditions?
7. Can visitors participate respectfully rather than only observe?
8. What consent, compensation, capacity, privacy, and cultural boundaries should apply?

## Intended Localis positioning

The research proposed a collection concept called **“The Living Heritage of Kullu Valley.”** It could focus on meaningful cultural experiences rather than a generic list of homestays and sightseeing tours. This is a concept for consideration, not an approved name or positioning decision.

## Sources and confidence

This file is transcribed and structured from the available ChatGPT conversation titled “Village Targeting Near Jagatsukh.” The conversation included search citation markers, but the underlying source pages were not available in the project mirror at the time of transfer. Therefore, factual and historical claims above remain unverified research leads. Add direct source links and dates when claims are checked.

The available Localis project mirror did not contain additional source files. This document captures the recoverable knowledge from the referenced conversation; it may not represent all research stored elsewhere in the Localis Project.
