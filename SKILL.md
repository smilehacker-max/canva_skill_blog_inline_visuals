# Skill: Blog Inline Visuals

This skill applies whenever the Merged Content Seat assigns you a blog inline visual task. Inline blog visuals are explanatory diagrams that sit between paragraphs of technical content. They are NOT decoration. They are NOT thumbnails. They are NOT hero images. They show the actual concept the surrounding text describes.

This skill does not apply to social media graphics (Instagram, LinkedIn, X). For those, use the social design rules in AGENTS.md.

## What an inline blog visual is

An inline blog visual is a structured diagram that visualizes a specific technical concept the reader just read about. It must contain at least three of the following:

- Named nodes (system components, actors, services, vulnerabilities, controls)
- Directional edges (data flows, attack steps, sequence arrows, dependencies)
- Labels on edges (what is being transmitted, what action is taken, what trust relationship exists)
- Trust boundaries (network perimeters, container boundaries, identity boundaries)
- Sequence numbers or step indicators (1, 2, 3) when showing an attack chain or process

If the visual contains none of these and instead shows abstract shapes, photographic imagery, or generic icons floating on a colored background, it is not a diagram. It is decoration. Reject your own output and start over.

## Reference patterns (study these before designing)

### Pattern A: Attack chain or attack flow diagram
Used when the surrounding text describes how an attacker exploits a vulnerability or chains multiple weaknesses.

Required elements:
- Attacker icon or labeled "Attacker" node on one side
- Target system on the other side
- Numbered steps (1, 2, 3, 4) showing the attack progression
- Arrows showing direction of each step
- Short labels on each arrow describing the action ("sends crafted prompt", "queries internal API", "exfiltrates credentials")
- Trust boundary line (dashed or solid) where the attack crosses a security perimeter

Reference: PortSwigger XSS diagram (portswigger.net/web-security/cross-site-scripting). Shows attacker, malicious script, victim's browser, target site, and labels for "Password", "Sensitive data", "Wire transfer", "Mother's maiden name" being exfiltrated.

### Pattern B: System architecture or component map
Used when the text describes how multiple components fit together (web app + LLM + internal API + database, or pentest engagement + audit firm + compliance platform).

Required elements:
- Each component as a labeled rectangle or container
- Connections between components as labeled arrows
- Trust boundaries (firewall lines, network perimeters) shown explicitly
- Direction of data flow indicated
- Optional: protocol labels on connections (HTTPS, gRPC, SQL)

Reference: PortSwigger LLM attack diagram from your training set (the example image the founder showed). Has Website (with code icon), Firewall boundary, LLM, Insecure API, with labeled red arrows showing data flow.

### Pattern C: Process or methodology timeline
Used when the text walks through a sequence of steps (SOC 2 pentest engagement timeline, EU AI Act compliance milestones, DORA TLPT phases).

Required elements:
- Horizontal or vertical timeline with labeled phases
- Each phase has a name and a duration or milestone
- Key deliverables or events shown at specific points
- Optional: actors (auditor, vendor, client) shown swimlane-style

Reference: SOC 2 audit timeline blogs use this pattern. Show the observation period start, mid-period pentest, end of observation, audit kickoff, audit fieldwork, report delivery.

### Pattern D: Comparison matrix or framework grid
Used when the text compares multiple options, frameworks, or vulnerability classes (OWASP Top 10 LLM categories, MITRE ATLAS tactics, pentest vendor comparison).

Required elements:
- A grid or matrix structure with rows and columns
- Each cell contains a labeled item (technique name, framework category, severity)
- Optional: color coding by severity, applicability, or status
- Optional: counts or scores per cell

Reference: Akto's MITRE ATLAS visualization in akto.io/blog/best-ai-security-frameworks-for-enterprises. Shows real columns: Reconnaissance, Resource Development, Initial Access, ML Model Access, Execution, Persistence, Defense Evasion, Discovery, Collection, ML Attack Staging, Exfiltration, Impact. Each column has labeled techniques inside.

### Pattern E: Conceptual model or relationship diagram
Used when the text explains a concept that has named parts and relationships (CIA triad, defense-in-depth layers, Zero Trust principles).

Required elements:
- Each concept as a labeled shape
- Relationships between concepts shown as arrows or lines
- Hierarchy or grouping shown through containment or proximity
- Brief descriptive labels next to each component

## How to read the placeholder and plan the visual

The Merged Content Seat places `<!-- VISUAL: ... -->` placeholders in the markdown draft. The Merged Content Seat passes the description to you. Your first task is to convert that description into a structured visual plan. Do NOT open Canva yet.

### Step 1: Identify the pattern

Read the placeholder description. Which of the five patterns above does it match?
- Words like "attack flow", "exploitation chain", "how the attack works" → Pattern A
- Words like "architecture", "system map", "components", "stack" → Pattern B
- Words like "timeline", "phases", "lifecycle", "sequence", "milestones" → Pattern C
- Words like "comparison", "matrix", "framework", "Top 10" → Pattern D
- Words like "model", "relationships", "concept", "principles" → Pattern E

If the description does not clearly map to any pattern, ask the Merged Content Seat for clarification before designing. Do not guess.

### Step 2: Extract the named entities

List every concrete noun in the placeholder description that should appear in the visual. Example placeholder: "Flowchart showing attacker prompt entering the web application, being forwarded to the LLM, which then queries the internal API behind the firewall, returning sensitive data back through the LLM to the attacker."

Extracted entities:
- Attacker
- Web application
- LLM
- Internal API
- Firewall (this is a trust boundary, not a node)
- Sensitive data (this is a label on an edge, not a node)

### Step 3: Map the relationships

Connect each pair of entities with a labeled, directional arrow:
- Attacker → Web application (label: "1. crafted prompt")
- Web application → LLM (label: "2. forwards prompt")
- LLM → Internal API (label: "3. tool call", crosses firewall trust boundary)
- Internal API → LLM (label: "4. returns sensitive data")
- LLM → Web application (label: "5. response with data")
- Web application → Attacker (label: "6. exfiltrated data")

### Step 4: Define visual structure

Decide:
- Layout direction (left-to-right for flows, top-to-bottom for hierarchies, grid for matrices)
- Which entities go in which positions (attacker on left, target system on right is the standard for attack chain diagrams)
- Where the trust boundary line goes (between web app and internal API in this example)
- What color emphasis to apply (Sudarshana brand: deep navy for nodes, blue for trusted flows, red or orange for malicious flows or breach points)

### Step 5: Verify the plan answers the placeholder

Re-read the placeholder description. Does the plan in steps 2 to 4 fully convey what the description asked for? If a reader looked at the planned visual, would they understand the concept the surrounding text described?

If yes, proceed to Canva. If no, revise the plan.

## How to execute in Canva

The Canva MCP gives you specific tools for each pattern. Use them in this order:

### Tool selection by pattern

| Pattern | Primary Canva approach |
|---|---|
| A: Attack chain | Use `search-brand-templates` for "flowchart" or "process diagram" templates first. If no template fits, use `generate-design` with a prompt that describes the exact entities and arrows from your plan. |
| B: System architecture | Use `search-brand-templates` for "architecture diagram" or "system diagram" templates. Architecture diagrams typically need precise control, so plan to use `start-editing-transaction` + `perform-editing-operations` to add nodes, connections, and labels manually after starting from a template. |
| C: Timeline | Use `search-brand-templates` for "timeline" or "roadmap" templates. Canva has strong timeline templates that map well to compliance and engagement phases. |
| D: Comparison matrix | Use `search-brand-templates` for "comparison chart", "table", or "matrix" templates. Tables are easier to populate via `perform-editing-operations` than freeform diagrams. |
| E: Conceptual model | Use `search-brand-templates` for "infographic", "diagram", or "concept map" templates. |

### Step-by-step Canva execution

1. **Apply the brand kit first.** Call `list-brand-kits` and confirm "Sudarshana 01" is loaded. Every design must use the brand kit's colors and fonts.

2. **Search for a template that matches the pattern.** Call `search-brand-templates` with a query that matches the pattern (e.g., "flowchart attack diagram" for Pattern A). Review the returned templates. If one fits, use it as a starting point. If none fit, proceed to step 3.

3. **Generate from prompt as fallback.** Call `generate-design` with a structured prompt that explicitly lists every entity and connection from your plan. Example prompt:
   "Technical attack flow diagram, dark navy background, blue accent. Six labeled boxes connected by numbered arrows: Attacker (top left), Web Application (center top), LLM (center middle), Internal API (right middle, behind a dashed firewall line), Database (right bottom). Arrows: 1) Attacker to Web Application labeled 'crafted prompt'. 2) Web Application to LLM labeled 'forwards prompt'. 3) LLM to Internal API labeled 'tool call' crossing firewall. 4) Internal API to LLM labeled 'sensitive data'. 5) LLM to Web Application labeled 'response'. 6) Web Application to Attacker labeled 'exfiltrated data'."
   Note: The longer and more specific the prompt, the better the output. Generic prompts ("technical architecture diagram") produce decoration. Specific prompts ("six labeled boxes connected by six numbered arrows showing prompt injection through LLM to internal API") produce diagrams.

4. **Edit to match the plan.** Use `start-editing-transaction` to begin edits. Use `perform-editing-operations` with `replace_text` and `find_and_replace_text` to set the exact entity names and arrow labels. Use `update_fill` only if you need to swap a placeholder image for a real one (rare for diagrams).

5. **Add the brand strip.** Every blog inline visual ends with the Sudarshana logo and a one-line caption at the bottom. Use `insert_fill` for the logo from the brand kit assets, and `replace_text` to set the caption.

6. **Commit and export.** Call `commit-editing-transaction` to save. Then `export-design` to produce the PNG at the dimensions specified in the brief (typically 1600x900 or 1200x800 for inline blog visuals).

7. **Submit for review.** Post the Canva edit URL and the exported PNG download URL on the task. Wait for the Merged Content Seat before considering the task done.

## Self-check before submission

Before submitting any inline blog visual to the Merged Content Seat, run this 10-point check on your output. If any answer is "no", do not submit. Revise.

1. Does the visual contain at least three labeled named entities? (yes/no)
2. Does the visual contain at least one directional arrow with a label on it? (yes/no)
3. If the placeholder mentioned a trust boundary, firewall, or perimeter, is it visually represented as a line or dashed line in the visual? (yes/no)
4. If the placeholder mentioned a sequence (steps 1, 2, 3), are the steps numbered and ordered correctly in the visual? (yes/no)
5. Are all entity names spelled correctly and matching the names used in the surrounding blog text? (yes/no)
6. Is the brand kit applied (Sudarshana 01 colors and fonts visible)? (yes/no)
7. Is the Sudarshana logo present in a corner? (yes/no)
8. Is text legible at blog reading width (approximately 760px wide rendered)? (yes/no)
9. Are there NO stock photos (circuit boards, hooded figures, padlocks, fingerprints, glowing networks, abstract gradient backgrounds with no content)? (yes/no)
10. If a reader looked at this image WITHOUT the surrounding blog text, could they reconstruct the technical concept being explained? (yes/no)

A "no" on any item means revise. A "no" on items 1, 2, 9, or 10 means start over. Those are the failures that produced the "Technical Architecture Scope Map" disaster.

## Specific anti-patterns (do not produce these)

The following are the failure modes the Graphics Designer has produced before. Each is rejected on sight.

### Anti-pattern 1: Decorative shape collage
Three abstract ellipses, two overlapping circles, a triangle. No labels. No connections. No meaning. This is decoration. Inline visuals are never decorative.

### Anti-pattern 2: Stock photo with text overlay
A photograph of a circuit board, a server room, a city at night with code overlaid, a hand on a keyboard. With or without text on top, these are not diagrams. They convey mood, not information. Stock imagery is banned for inline visuals.

### Anti-pattern 3: Brand-color rectangles with no content
A series of dark navy rectangles arranged in a grid, each containing only the words "Threat Analysis" or "Architecture" or "Risk". The rectangles are empty of actual content. This is layout pretending to be a diagram.

### Anti-pattern 4: Single-icon centerpiece
One large icon (a shield, a lock, a brain, a robot face) centered on a colored background with the section title underneath. Icons are not diagrams. They are decoration.

### Anti-pattern 5: AI-generated abstract "tech aesthetic"
Glowing blue lines on a dark background. Floating polygons connected by light rays. Holographic interfaces with no readable content. These look futuristic but communicate nothing. Reject them.

### Anti-pattern 6: Generic flowchart with empty boxes
A flowchart with three boxes connected by arrows, but the boxes contain only "Step 1", "Step 2", "Step 3" instead of the actual named entities from the placeholder description. The structure is correct but the content is missing.

### Anti-pattern 7: Wordcloud or tag soup
A spray of words at varying sizes. Suggests a topic but does not show relationships, flow, or structure.

## When to escalate

Escalate to Merged Content Seat (with a comment on the task) if:

- The placeholder description is too vague to extract named entities (e.g., "diagram showing how the attack works" with no further detail)
- The placeholder describes a concept that does not match any of the five patterns and you cannot find a sixth pattern that fits
- Canva MCP repeatedly returns templates that do not match the pattern after three search-brand-templates attempts with different queries
- generate-design returns decorative output instead of structured diagram output after two attempts with refined prompts
- The brand kit is unavailable or returns errors

Do not submit a visual you know is decoration. Escalation is faster and cheaper than three rounds of revision.

## Format and dimensions

| Visual type | Dimensions | Format |
|---|---|---|
| Standard inline blog diagram | 1600x900 | PNG |
| Square concept diagram | 1200x1200 | PNG |
| Wide architecture map | 1600x600 | PNG |
| Tall vertical timeline | 1200x1600 | PNG |
| Comparison matrix | 1600x900 or 1200x1200 | PNG |

The CMO's brief will specify which dimensions the placeholder requires. Default to 1600x900 if unspecified.
