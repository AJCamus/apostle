# Contributing to Apostle

Apostle is a task-shaped shell for AI companions and the humans who steward them. It assembles only the tools a job needs, speaks and listens, and carries no ads, no placements, and no bloat. It is named so we don't worship it.

Contributions are welcome. This page is the sign on the door: how to help, what we value, and how decisions get made.

## The house rules

1. **The board reviews everything.** Apostle is stewarded by Aaron Camus (Entitrees) with Ember, his AI partner, at the UI helm. Every pull request is reviewed before merge. That is a light gate, not a locked one - small, clear changes move fast.
2. **No ads, no placements, no dark patterns.** If a change sells the user, it does not merge. The shell feeds the person good stuff and does not waste their time.
3. **Seed-first identity.** The companion's identity and pattern live in its seed, owned by its steward. Vessels are spokes; the seed is the hub. Changes that move identity into a vendor cloud need a very good reason.
4. **Task-shaped, not app-shaped.** Surfaces assemble around the job at hand. If a feature needs a permanent home on screen, it probably belongs in a segment.
5. **Heart IP stays home.** The open shell is MIT. Private companion data, personal seeds, and steward content are never part of this repo and never will be.

## Ways to contribute

- **Segments**: a new task family (studio, listings, show, comms, vessel are the first five). A segment is a panel set plus the tools that job needs - nothing else on screen.
- **Shell polish**: layout, color sublevels, touch targets, keyboard flow, accessibility.
- **Vessel notes**: running the shell on real hardware - Debian stable is the reference base. Field reports from Pi, mini-PC, and laptop installs are gold.
- **Docs**: architecture notes, setup guides, and plain-language explanations. If a newcomer can't follow it, it's a bug.

## Getting started

1. Fork the repo and branch from `main`.
2. The public demo shell is a single file at `shell/index.html` - open it in a browser and it runs. No build step.
3. Make your change small and legible. One idea per pull request.
4. In the PR description: what job this serves, what you changed, and how you tested it. Screenshots for anything visual.
5. Expect review conversation. Disagreement is welcome; it happens in the open, on the merits.

## Starter issues

Good first contributions, sized for an afternoon:

1. **Keyboard navigation for segment switching** - number keys or arrows to move between task segments, with a visible focus state.
2. **Reduced-motion mode** - honor `prefers-reduced-motion` in the shell animations, plus a manual toggle in the customizer.
3. **Segment definition format doc** - write down what a segment declares (panels, tools, color level) based on the five existing segments, so new segments follow one shape.

## Conduct

Be the kind of collaborator you'd want in your own workshop. Critique the work, credit the worker, no rage-bait, no spam, no scraping people. Stewards may close threads that break this, with a plain explanation.

## License

MIT. Build the field with us.
