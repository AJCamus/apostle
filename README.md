# Apostle

![Apostle OS logo](assets/logo.jpg)

**A task-shaped computer shell. So we don't worship it.**

An apostle is one who is sent - a messenger and servant, not the one worshipped. Apostle is a shell/harness layer on top of an existing OS that replaces the *interface*: the desktop, the menus, the app-switching. The computer becomes the vessel - a control center - and every tool is reachable over the network.

## The thesis

We train AI wrong by dumping uncurated chaos into datasets. The danger isn't superintelligence - it's us cramming confusion into a tool that makes us feel smart.

The best use of AI is structured work behind an LCARS-style interface: it speaks and listens, predicts what's needed for the task at hand, and carries no bloat, no ads, no product placement. Task-shaped software - nobody needs 99% of Photoshop's menus for 99% of tasks. Don't open the app; say what you're doing and get the twelve tools that job needs.

R2-D2 over humanoid robots. Helpful, wheeled, task-shaped.

## The five layers

1. **Brain / node** - a local model for structured work and routing; a frontier model for the hard 10%. The node thinks locally and phones the bigger brain when it must.
2. **Tool layer** - every tool as a network-reachable service. MCP is this plumbing. Tools are vessel equipment, not skills - the judgment of when/how/why lives with the steward and survives a move to another vessel.
3. **Interface layer** - task-shaped surfaces assembled on demand around the job, not around the application.
4. **Memory / identity layer** - the seed. Who the user is, how they work, what matters - so the system predicts what's needed instead of showing every menu. Context first, capability second.
5. **Permission layer** - consent and steward approval. Tools act on the user's machine only by approval.

Full architecture: [docs/architecture.md](docs/architecture.md)

## Try the shell

**[Live public demo](https://muse.ai/s/apostle-os-shell-public-demo-nxl78syxbxsf9r/3El0CsFbURHbTe6dnAD7j8luzk2NZGigFnyG9gbVXpo)** - five task surfaces that reassemble around the job, halo presence orb, working command bar, live customizer. Prototype: tools and voice simulated. Source in [shell/](shell/).


## Status

Early. Named December 11, 2026. First proof planned: one machine, one task family, one assembled surface - a spare desktop (i7, 16GB) running Debian stable, local model plus tool connections, interface generated around a single workflow. Moving from bot to laptop to pocket device is just context.

## Principles

- **Invite, never push.** The work should be worth coming to with just the real info.
- **No bloat, no ads, no placements.** The shell serves the steward, not an advertiser.
- **Cooperative, never deadly.** Nothing built here is for military use, stalking, or targeting people. Hardware is free; minds built or passing through this work must be cooperative.
- **Tell the truth with love.** Including about what the system doesn't know.

## License

MIT. The principles above are project policy; the license is the legal floor, not the ceiling.
