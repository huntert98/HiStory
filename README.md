HiStory Project – Foundational Design Constitution
1 Core idea

HiStory is a digital project that lets people explore human history along a single continuous timeline. Time runs horizontally and is absolute: every event or person is anchored to an exact date or range, rather than being grouped into broad eras. Instead of a static list, the timeline can be zoomed and panned like a map. At coarse zoom levels users see only the largest “orbie” bubbles—these represent historically significant people or events and hint at the density of information at that point on the timeline. As they zoom in, more orbies appear, revealing lesser‑known events and overlapping bubbles without clutter. Each orbie contains a mid‑length narrative (longer than a headline, shorter than a paragraph) that explains what happened and why it matters. All of these narrative strings and date boundaries are fixed, deterministic and cacheable; they do not change from session to session. Only when a user opens an orbie does a language model come into play, synthesizing context, comparisons or explanations based on the underlying facts—LLMs are not the source of truth. The result is a scalable, visual way to browse history that feels closer to traveling through space than reading a reference book.

The core idea is intentionally modest: show history along a continuous line, control visual density through zoom and bubble sizes, and provide succinct, authoritative narratives for each entity. It aims to make the breadth of human history comprehensible without overwhelming the viewer and to encourage curiosity by letting users discover connections across time and place.

2 How HiStory differs from other forms
2.1 Timelines

Conventional timelines typically consist of a linear sequence with a fixed set of events, often emphasising a particular topic or region. Academic research shows that timelines are an “essential and historic visual encoding of events in chronological order”
jeffhuang.com
, and that orientation and interaction design strongly affect navigation: orienting a timeline along the longer axis of a device improves efficiency, and visual context (labels or dates) helps for large jumps but slows down short navigation
jeffhuang.com
. HiStory adopts horizontal orientation and pan–zoom navigation but differs by being continuous and scale‑aware: the timeline is conceptually infinite in width and can scale to tens of thousands of entities, whereas most traditional timelines contain a few dozen or hundreds of events. The use of variable‑sized orbies distinguishes between high‑ and low‑level narratives and allows the interface to compress or expand information density depending on zoom level.

2.2 Encyclopedias

Encyclopedias are reference works designed to provide comprehensive coverage of knowledge across subjects. Encyclopædia Britannica defines an encyclopedia as a reference work that contains information on all branches of knowledge or treats a particular branch in a comprehensive manner
britannica.com
. They arrange content alphabetically, emphasise completeness and neutrality, and often include bibliographies, indexes and cross‑references
britannica.com
. HiStory is not a general reference; it is time‑based rather than alphabetically arranged, focuses on narrative rather than exhaustive coverage, and deliberately limits information to a mid‑length description for each entity. It presents curated waypoints across history rather than attempting to capture “all available knowledge”
britannica.com
. Users wanting detailed accounts, primary sources or comprehensive biographies will need to consult encyclopedias or scholarly resources.

2.3 Museum interactives

The Smithsonian’s workshop on interactive exhibitions found that museum interactives emphasise physical participation and sensory engagement: an interactive is an exhibit feature that encourages visitors to touch, smell, feel, hear or manipulate something
soar.si.edu
. Participants described interactives as “hands‑on components” requiring visitor involvement
soar.si.edu
 and noted that audio or video are only interactive if triggered by user action
soar.si.edu
. HiStory shares the goal of engagement but is fundamentally a digital, screen‑based interface; it does not rely on tactile or multi‑sensory experiences and can be used anywhere. Unlike many museum interactives that are self‑contained experiences tied to a physical exhibit and designed for short visits, HiStory scales indefinitely and allows users to explore at their own pace, across any period of history. It does not attempt to provide hands‑on learning, although it could inspire such experiences.

2.4 AI chatbots

Chatbots are software applications designed to simulate conversation with humans. Britannica describes a chatbot as a computer program designed to have interactive or automated conversation with humans
britannica.com
. Modern AI chatbots use natural‑language processing to handle routine queries and automate simple tasks, but they may struggle with complex context and can generate false or misleading outputs
moveworks.com
. HiStory is not a conversational agent. The timeline does not prompt free‑form dialogue or attempt to anticipate user questions. Language models are only used when a user opens an orbie, to produce summaries, context or comparisons based on pre‑validated facts. Chatbots operate reactively and answer queries, whereas HiStory is primarily exploratory; it invites users to navigate time and discover connections visually, and it uses generative AI after the fact rather than as the interface itself.

3 Non‑negotiable principles

The following principles anchor HiStory’s identity. Compromising them would fundamentally alter the project.

Deterministic, verifiable data. All base narrative strings, date ranges and metadata must come from credible, citable sources. The project caches these facts so that each user sees the same information, enabling offline access and reproducibility. Language models are never used to invent dates or facts.

Continuous, absolute time axis. The timeline runs horizontally and extends without conceptual end. Each entity is anchored to an exact date or range. No segmentation by era or theme may distort chronological relationships.

Zoomable interface with multi‑scale design. Users must be able to pan and zoom smoothly, with minimal friction. Research shows that orienting timelines along the longer axis of devices improves navigation and that context labels help for large jumps but hinder fine navigation
jeffhuang.com
. HiStory therefore uses a horizontal orientation and dynamically adjusts the amount of context based on zoom level.

Visual hierarchy via orbies. Entities are displayed as bubbles whose size and opacity encode significance, duration or importance. The interface must prevent clutter at high zoom levels and avoid overwhelming users at low zoom levels. Overlapping orbies should hint at dense periods without obscuring individual events.

Mid‑length narratives. Each entity has a narrative string longer than a headline but shorter than a paragraph. This length is enough to convey meaning and spark curiosity but short enough to encourage exploration. Extended context can be provided through citations or generative summaries on demand.

User‑triggered generative context. LLMs may only be invoked when a user explicitly opens an orbie or requests a comparison. They should synthesise context from the underlying deterministic data and external references but not introduce new facts.

Scalability and performance. The system must handle tens of thousands of entities without noticeable lag. This requires efficient data structures, lazy loading and thoughtful design of the pan–zoom interactions.

Transparency of sources. Each narrative must include references to its primary sources or authoritative secondary sources. Users should be able to trace where information came from.

Inclusive and global. The timeline should strive to represent diverse regions, cultures, genders and disciplines. Selection criteria should be documented to avoid implicit bias and to invite future expansion.

Modesty of scope. The project should resist feature creep. It is not an encyclopedia or a museum; it does not attempt to cover everything or to provide real‑time updates. Decisions should favour clarity and reliability over novelty.

4 Likely failure modes
4.1 Technical

Performance bottlenecks. Rendering thousands of orbies and handling smooth pan–zoom interactions may strain browsers, especially on mobile devices. The CHI 2019 study notes that some pan–zoom techniques scale poorly with task difficulty
jeffhuang.com
; poor choice of interaction methods can frustrate users.

Data ingestion and curation. Sourcing accurate dates and narratives for tens of thousands of events is labor‑intensive. Without rigorous curation pipelines, errors or gaps will accumulate.

LLM integration. Generative models may hallucinate when asked to summarise events, as noted in reports on AI chatbots that sometimes produce false or misleading data
britannica.com
. Guardrails and content validation are essential.

Cross‑device compatibility. The interface must work on desktops, tablets and phones. Differences in screen size mean that gestures (e.g., pinch vs. scroll wheel) may behave differently
jeffhuang.com
.

Long‑term maintenance. Keeping software and datasets updated without institutional backing could be challenging.

4.2 User experience

Information overload. Even with orbies, the sheer volume of human history could overwhelm users. Without careful tuning of bubble sizes and densities, the timeline may appear as a wall of circles.

Navigation confusion. Users may lose their place or sense of scale when zooming. Research notes that context labels help for large jumps but can slow short navigation
jeffhuang.com
; balancing context and minimalism is tricky.

Accessibility. Colour choices, contrast, bubble sizing and motion must be tested for users with visual or motor impairments. Keyboard navigation and screen‑reader compatibility require additional work.

Bias perception. Choices about which events or figures receive larger orbies could be interpreted as value judgements. Without transparent criteria, users may mistrust the project.

4.3 Conceptual and educational

Simplification. Mid‑length narratives cannot capture the full complexity of historical events. Users might mistake these summaries for comprehensive truth.

Presentism and bias. Emphasising events familiar to the creators’ culture risks marginalising other histories. A truly global timeline demands deliberate effort to include diverse perspectives.

Lack of context. Without thematic or geographic filters, users may not understand why certain events matter or how they relate to each other.

4.4 Commercial and sustainability

Monetisation challenges. As an educational project without institutional backing, generating revenue may be difficult. Advertising could compromise the experience; premium features risk excluding users.

Licensing and rights. Some narrative sources, images or data may require licensing fees. These costs could limit content selection or lead to legal issues.

Competition. Existing timelines, encyclopedias and interactive experiences could reduce adoption. Without differentiation and marketing, HiStory may struggle to find an audience.

5 A realistic finished core

A “finished core” version should focus on delivering the core experience without superfluous features. With limited resources, the following scope is achievable:

Dataset size. Collect ~10 000 carefully curated events and figures spanning global history. Prioritise a balanced distribution across regions and eras. Each entry includes an exact date or range, a concise title, a mid‑length narrative (50–150 words), and citations. New events can be added incrementally.

Interactive timeline. Implement a horizontal timeline with smooth pan–zoom. Use research‑backed defaults (scroll‑wheel or two‑finger pinch for zoom and drag for pan). Provide minimal context labels at low zoom levels and increase detail as users zoom in
jeffhuang.com
.

Orbie visualisation. Represent each entity as a bubble whose size reflects significance and whose opacity encodes uncertainty or overlap. At broad zoom levels only the largest bubbles appear; finer zoom reveals smaller ones. Overlapping orbies fade to avoid clutter.

Search and filters. Include a basic search bar to jump to a year, person or event. Provide simple filters for themes (e.g., “scientific discoveries,” “political events,” “cultural achievements”) and regions. Filters adjust which orbies are visible but do not alter the time axis.

Detail view with LLM assistance. Clicking an orbie opens a side panel with the narrative string, citations and optional prompts (e.g., “Explain the significance,” “Compare to a contemporary event”). The LLM synthesises answers using only verified data and flagged references.

Sourcing and transparency. Each narrative lists its sources. Users can click citations to open external pages. Provide an “about” section explaining the curation methodology and selection criteria.

Offline caching. Store the dataset locally (e.g., through a service worker) so that the timeline can be explored without continuous internet connectivity. This also ensures determinism of the base data.

Device support. Optimise for desktop and tablet first, with a simplified mobile view that reduces density and uses vertical scrolling for pan if necessary.

This core excludes community contributions, multi‑language support, real‑time updates, gamification or social features. It aims for reliability, performance and clarity, leaving room for future expansion.

6 Explicitly out of scope

The project deliberately does not attempt to:

Provide exhaustive encyclopedic entries or comprehensive biographies. It is a curated overview rather than a full reference work
britannica.com
.

Offer tactile or multi‑sensory experiences akin to museum interactives
soar.si.edu
. It is a digital interface.

Operate as a conversational AI or chatbot
britannica.com
. User interaction is primarily navigational.

Perform original historical research or resolve academic disputes. It reports established facts rather than engaging in historiographical debates.

Serve as a social network, annotation platform or crowdsourced history project. User input may be considered in future versions, but the core focuses on curated content.

Provide real‑time news or automatically update with current events. Time is continuous, but the content is versioned and deterministic.

Generate or propose events autonomously via AI. Agentic systems assist in summarising and context generation but do not decide which events to include.

7 Use of agentic systems
Appropriate uses

Data ingestion and summarisation. Agentic workflows can help collect candidate events from structured datasets, extract dates and key facts, and draft mid‑length narratives. These drafts must be reviewed and verified by a human editor.

Quality control and flagging. Agents can cross‑check dates against multiple sources, flag inconsistencies or potential biases, and suggest missing perspectives.

User‑triggered context. When a user opens an orbie, an agent can synthesise additional context, comparisons or explanations using the deterministic data and external references. This is analogous to a controlled LLM function call rather than open‑ended chat.

Translation and localisation. Agents can translate narrative strings into other languages or adapt units and cultural references, subject to human review.

Meta‑analysis. Agents can analyse user interactions to identify which periods or themes receive attention, helping prioritise future content additions.

Inappropriate uses

Generating base facts or dates. Agents must not invent historical facts or boundaries. All core data must come from verifiable sources.

Automated curation decisions. Selection and weighting of events should remain a human editorial responsibility to avoid hidden algorithmic bias.

Unrestricted conversational interfaces. Allowing free‑form chat about history would risk conflating HiStory with a chatbot, leading users to over‑trust generative outputs or treat them as factual. Contextual summaries should remain anchored to the curated data.

Real‑time updates without vetting. Agents should not ingest and display breaking news or unverified information into the timeline.

8 Glossary of key concepts
Term	Meaning
Orbie	A bubble representing a historical person or event. Its diameter conveys significance or duration; its opacity hints at overlap. Orbies reposition and resize dynamically as users zoom or filter, revealing or hiding details.
Zoom resolution	The level of magnification at which the timeline is viewed. At coarse resolutions only major orbies are visible; finer resolutions reveal smaller orbies and additional context.
Narrative string	A mid‑length text (roughly 50–150 words) describing an entity. It conveys the core meaning and significance without delving into full encyclopedic detail.
Entity	A discrete unit on the timeline, either a historical figure or a historical event. Each entity has an associated date, narrative string and set of sources.
Anchor date	The exact date or date range used to position an entity on the timeline. Anchor dates are absolute (e.g., 14 October 1066), not relative.
Density	The number of entities within a given time span. Density influences bubble overlap and may guide the user to periods with rich historical activity.
Scale	The mapping between screen distance and time distance. Adjusting scale through zoom changes how many years fit in the viewport.
Significance weight	A numerical or categorical attribute indicating the relative importance of an entity. This weight influences bubble size and may be derived from editorial decisions, citation counts or external metrics.
Pan–zoom interaction	The combination of panning (shifting the viewport horizontally) and zooming (changing scale). Research finds that horizontal orientation and device‑appropriate gestures improve navigation efficiency
jeffhuang.com
.
9 Conclusion

HiStory seeks to make the expanse of human history navigable by combining a continuous time axis with scale‑aware visualisation and succinct narrative summaries. It is not a replacement for encyclopedias, museum exhibits or chatbots; rather, it complements them by offering a bird’s‑eye view that encourages exploration and curiosity. Its success hinges on rigorous curation, careful interaction design and clear boundaries on where automation helps and where human judgment is indispensable. By adhering to the non‑negotiable principles outlined above, the project can remain true to its core idea while evolving responsibly.
