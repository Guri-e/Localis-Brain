# LOCALIS_ROADMAP.md

**Purpose:** A practical view of Localis priorities, current work and next milestones.  
**Last updated:** 5 December 2026  
**Status:** Initial roadmap. Items must be checked against the live website, repository and current partner status.

> This roadmap is a planning document, not a claim that tasks have been completed. Update statuses as work is verified.

## 1. Current north star

Build a trusted Himachal-focused platform where travellers can discover and request meaningful experiences with local hosts, and where local people can earn by sharing their knowledge, homes, food, culture and landscapes.

The immediate objective is not to list as many villages as possible. It is to prove that Localis can reliably source, verify, present and coordinate a small number of excellent experiences.

## 2. Status definitions

- **DONE:** Verified as complete.
- **IN PROGRESS:** Work has started and is active.
- **NEXT:** Highest-priority upcoming work.
- **BLOCKED:** Cannot progress until a dependency is resolved.
- **BACKLOG:** Useful, but not an immediate priority.
- **NEEDS REVIEW:** Existing work must be inspected before status can be confirmed.

## 3. Current snapshot

| Workstream | Current understanding | Status |
|---|---|---|
| Brand | Localis name selected; identity concepts explored. Final production assets need confirmation. | NEEDS REVIEW |
| Product strategy | Slow travel and meaningful local experiences are established direction. | IN PROGRESS |
| Website | Built using Antigravity, connected to GitHub and hosted on Hostinger, according to founder. | NEEDS REVIEW |
| Booking | Request-based flow with manual host confirmation and WhatsApp coordination discussed. | WORKING APPROACH |
| Inventory | Kareri, Narkanda, Jagatsukh and other destination leads researched. Current verified inventory unknown. | IN PROGRESS |
| Partnerships | Local contacts and potential providers identified. Current active partner status needs confirmation. | IN PROGRESS |
| Marketing | Organic Instagram and content-first approach selected. | BACKLOG / IN PROGRESS |
| Documentation | Master context, decision log and roadmap created. | DONE, INITIAL VERSION |

## 4. Priority roadmap

### Phase 1: Establish the foundation

**Goal:** Make the product knowledge and technical setup reliable before expanding functionality.

| Task | Priority | Status | Completion criteria |
|---|---|---|---|
| Add `LOCALIS_MASTER_CONTEXT.md` to GitHub | Critical | NEXT | File is committed under `/docs/` and visible to Antigravity. |
| Add `LOCALIS_DECISION_LOG.md` to GitHub | Critical | NEXT | Approved decisions and open decisions are recorded. |
| Add `LOCALIS_ROADMAP.md` to GitHub | Critical | NEXT | Team has one shared view of priorities and progress. |
| Inspect repository and application architecture | Critical | NEEDS REVIEW | Framework, data storage, routes, admin and deployment are documented. |
| Confirm Hostinger deployment method | Critical | NEEDS REVIEW | Know exactly what triggers production deployment and how to roll back. |
| Create or verify safe feature-branch workflow | Critical | NEXT | Work can be tested without directly changing production. |
| Add root `AGENTS.md` instructions | High | NEXT | Antigravity is instructed to read docs, preserve existing functionality and avoid unapproved deployment. |

**Exit criteria:** Documentation is in GitHub, Antigravity can read it, and the production deployment path is understood.

### Phase 2: Finalise the minimum viable product

**Goal:** Ensure a traveller can understand an experience and submit a clear request, while Localis can coordinate with the host.

| Task | Priority | Status | Completion criteria |
|---|---|---|---|
| Confirm first launch audience | High | NEEDS CONFIRMATION | One or two priority audience segments are documented. |
| Finalise experience categories | High | NEEDS CONFIRMATION | Categories are clear, non-overlapping and reflected in navigation. |
| Finalise experience listing template | Critical | NEXT | Every listing has required content, operational and safety fields. |
| Finalise host profile template | High | NEXT | Host story, role, location and relevant experience are represented accurately. |
| Document booking request journey | Critical | NEXT | Traveller steps, internal steps and host confirmation are clear. |
| Decide booking statuses | High | NEEDS CONFIRMATION | Enquiry, pending, confirmed, declined, cancelled and completed states are defined as needed. |
| Confirm deposit and balance policy | Critical | NEEDS CONFIRMATION | Amount, due date, collection method and refund rules are written down. |
| Test the end-to-end enquiry journey | Critical | NEEDS REVIEW | A test enquiry can be received, coordinated and closed reliably. |

**Exit criteria:** A traveller can request an experience and the Localis team can fulfil that request without relying on undocumented assumptions.

### Phase 3: Verify and publish initial inventory

**Goal:** Launch with a small set of genuine, bookable experiences rather than a large set of unverified listings.

#### Candidate inventory

| Destination / experience lead | Potential angle | Current status |
|---|---|---|
| Jagatsukh | Heritage walk, Kullu history, local temples and village life | RESEARCH LEAD |
| Kareri village | Homestay and Kareri Lake trek combination | PARTNER LEAD; details to verify |
| Narkanda | Old village and temple walk, forest walk, birdwatching, local food and orchards | ACTIVITY IDEAS; host confirmation needed |
| Dodra–Kwar | Village and regional culture storytelling | CONTENT RESEARCH; source facts need checking |
| Naggar | Historic settlement, architecture, local art and food | DESTINATION RESEARCH LEAD |
| Rumsu | Village walk, orchard and local life | DESTINATION RESEARCH LEAD |
| Hallan Valley | Traditional homes, heritage and rural life | DESTINATION RESEARCH LEAD |
| Bhanara / Shooru | Village walks, local heritage and nature | DESTINATION RESEARCH LEADS |

**Important:** These are not all confirmed listings. A village or activity should only move to publish-ready status after host willingness, factual details, availability, price, inclusions, permissions and safety have been checked.

#### Inventory workflow

1. Research the destination and record sources.
2. Identify a local host or provider.
3. Contact the host and confirm interest.
4. Verify the activity, season, capacity and price.
5. Confirm inclusions, exclusions, logistics and safety.
6. Obtain permission for photos, videos and story details.
7. Prepare Localis-style listing content.
8. Review and approve the listing.
9. Publish and test the booking request.
10. Monitor enquiries and collect feedback.

**Exit criteria:** A small initial collection is genuinely available and operationally ready.

### Phase 4: Host operations and trust

**Goal:** Make partner coordination repeatable and reliable.

| Task | Priority | Status | Completion criteria |
|---|---|---|---|
| Create a partner register | High | NEXT | Each lead has contact owner, location and status. |
| Define host onboarding checklist | High | NEXT | All hosts go through a consistent verification process. |
| Define partner commercial terms | Critical | NEEDS CONFIRMATION | Commission, payout and cancellation terms are agreed. |
| Create booking coordination checklist | High | NEXT | Each booking has clear traveller, host and Localis responsibilities. |
| Create safety and suitability checks | Critical | NEXT | Outdoor and other higher-risk activities have appropriate checks. |
| Create feedback process | Medium | BACKLOG | Traveller and host feedback is captured and reviewed. |

Suggested partner pipeline statuses:
`RESEARCH` → `CONTACTED` → `INTERESTED` → `DETAILS_PENDING` → `VERIFIED` → `AGREED` → `LISTING_DRAFT` → `PUBLISHED` → `PAUSED`

### Phase 5: Marketing and demand generation

**Goal:** Build awareness and learn which stories and experiences generate genuine interest.

Initial content pillars:
- Slow travel explained.
- Village and host stories.
- Local food and cooking.
- Traditional architecture and heritage.
- Nature walks and outdoor experiences.
- Seasonal activities and local livelihoods.
- Founder journey and behind-the-scenes work.

Suggested first experiments:
1. Short 15–20 second “What slow travel actually means” video.
2. A host introduction.
3. A village story with verified facts.
4. A real experience walkthrough.
5. A clear post explaining how booking with Localis works.

Track:
- Reach and relevant audience growth.
- Saves and shares.
- Profile visits.
- Website visits.
- Enquiries per experience.
- Enquiry-to-confirmed-booking conversion.
- Traveller feedback.

Do not judge marketing only by follower count. Track whether the content creates relevant enquiries.

### Phase 6: Improve the product using evidence

**Goal:** Prioritise improvements based on real traveller and host behaviour.

Potential later improvements:
- Better destination and category discovery.
- Date and availability filters.
- Host self-service or admin tools.
- Mobile-friendly host and experience management.
- Automated booking notifications.
- Online deposits and payment reconciliation.
- Reviews and post-experience feedback.
- Saved experiences and traveller accounts.
- Analytics for listing performance.

These are backlog ideas, not committed launch requirements. Prioritise them only after observing real operational needs.

## 5. Suggested next 10 actions

1. Add the three Localis knowledge documents to the existing GitHub repository.
2. Confirm the repository's default branch and deployment trigger.
3. Inspect the current Antigravity project and document its architecture.
4. Add `AGENTS.md` with safe development instructions.
5. Confirm which pages and booking functions are already live.
6. Finalise the experience listing template.
7. Confirm the first experiences that have real, willing hosts.
8. Verify prices, availability, inclusions and operating details for those experiences.
9. Test the complete booking enquiry flow on mobile and desktop.
10. Publish only after the content, host readiness and website flow have been reviewed.

## 6. Weekly founder review

At the end of each week, update:

- What was completed?
- What did we learn from hosts or travellers?
- Which listings moved forward?
- What is blocking progress?
- Which product decisions were finalised?
- What needs to be added to the decision log?
- What are the three most important actions for next week?

## 7. Roadmap rules

1. Keep the initial launch focused. Do not expand geography just to increase listing count.
2. Prioritise real host supply and fulfilment over cosmetic website features.
3. Do not publish unverified cultural, historical or safety claims.
4. Separate ideas from committed work.
5. Every feature should solve a real traveller, host or operational problem.
6. Test changes before production deployment.
7. Update this roadmap when priorities or facts change.
8. The founder has final approval over product direction and production releases.

## 8. Change history

| Date | Change |
|---|---|
| 2026-12-05 | Initial roadmap created from the Localis context available at the time. |
