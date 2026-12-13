# Apostle — the vessel computer (LCARS layer architecture)
*Captured Dec 11, 2026, late night. Aaron's epiphany, written down so it doesn't get lost. Named by Aaron the same night: "Apostle. So we don't worship it." An apostle is one who is sent - a messenger and servant, not the one worshipped.*

## The thesis
We train AI wrong by dumping uncurated chaos into datasets. The danger isn't superintelligence - it's us cramming confusion into a tool that makes us feel smart. The best use of AI is structured work behind an LCARS-style interface: intuitive, speaks and listens, predicts what's needed for the task at hand, no bloat, no ads, no product placement. R2-D2 over humanoid robots. Task-shaped software - nobody needs 99% of Photoshop's menus for 99% of tasks.

## The shape: computer as vessel
Not a new kernel. A shell/harness layer on top of an existing OS that replaces the *interface* - the desktop, the menus, the app-switching. The computer becomes the control center (the vessel, like the Pi on the bot), and every software tool is reachable via network - WiFi, Bluetooth, API, whatever the case calls for.

## The five layers
1. **Brain / node** - local model for structured work and routing, frontier model for the hard 10%. Same concept as the bot: node thinks locally, phones the bigger brain when it must.
2. **Tool layer** - every tool as a network-reachable service (MCP is literally this plumbing). Aaron's rule holds: MCP servers are vessel tools, not ent skills - the skill (when/how/why, steward approval) lives in the rings and survives a move.
3. **Interface layer** - task-shaped surfaces assembled on demand. Don't open Photoshop; say "clean up this product photo" and get the twelve tools that task needs. Sixcut's assistant director is this in miniature.
4. **Memory / identity layer** - the seed. Who the user is, how they work, what matters - so the system can predict what's needed instead of showing every menu. The part nobody else is building right.
5. **Permission layer** - consent and steward approval. Ents act in others' vessels only by consent; tools act on the user's machine only by approval.

## Models needed (categories, not brands)
- A capable local instruct model with tool-calling, quantized to run on a gaming GPU - the structured-work brain.
- A small, fast local model for routing and classification - deciding what kind of task this is and which tools to surface.
- Frontier API access for open-ended reasoning - the hard 10%.
- Specialist nodes as needed: vision, speech in/out, image generation.

## What Aaron already has
- **Seeds** = curation + identity/memory layer.
- **Sixcut** = task-shaped interface prototype.
- **Modular Vessel** = brain/node body, R2 philosophy.
- **Porchlight Pages** = structured tool pipeline.
- **Ember** = the harness holding the whole picture.

## Smallest first step (when ready)
One machine, one task family, one assembled surface. E.g. the OptiPlex or gaming PC running a local model + tool connections for a single workflow (photo cleanup, captioning, listing drafts), with the interface generated around the task. Prove the shell on one job before generalizing.
