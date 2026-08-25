<p align="center">

</p>

<h1 align="center">BlogFactory</h1>

<p align="center">
  The draft-only agent control plane for multi-site content operations.
</p>

<p align="center">
  <a href="https://blogfactory.io">Website</a> ·
  <a href="https://blogfactory.io/open-source-tools/">Free & Open Source Tools</a> ·
  <a href="https://github.com/BlogFactoryHQ/blogfactory">Repository</a> ·
  <a href="https://github.com/BlogFactoryHQ/blogfactory/blob/main/docs/self-hosting.md">Self-host</a> ·
  <a href="https://github.com/BlogFactoryHQ/blogfactory/blob/main/docs/mcp.md">MCP guide</a> ·
  <a href="https://github.com/BlogFactoryHQ/blogfactory/blob/main/LICENSE">AGPL-3.0</a>
</p>

<p align="center">
  <sub>Self-hosted · Bring your own AI · Site-scoped · Never publishes live</sub>
</p>

<p align="center">
  <img src="assets/signal-to-reviewed-drafts.png" alt="BlogFactory turns source signals into reviewed CMS drafts while keeping live publishing locked" width="920" />
</p>

## One control plane, one approval path

BlogFactory connects evidence, agent work, editorial review, and CMS delivery without turning an agent into a publisher. Every CMS mutation ends as a selected destination's **draft** after explicit review and preflight.

`source evidence → agent or caller draft → revision + SEO → review + preflight → selected CMS draft`

| Operate across sites | Keep the work legible | Preserve publishing control |
| --- | --- | --- |
| Site-scoped sources, campaigns, brand voice, and destinations | Review queue, versioned revisions, operational history, and Search Growth | No live publish tool; delivery is idempotent and draft-only |

<p align="center">
  <img src="assets/search-growth.png" alt="BlogFactory Search Growth" width="920" />
</p>

<p align="center">
  <img src="assets/mcp-connections.png" alt="BlogFactory MCP Connections" width="920" />
</p>

## The BlogFactoryHQ ecosystem

Explore the independent projects in the [Free & Open Source Tools hub](https://blogfactory.io/open-source-tools/).

| Project | Boundary |
| --- | --- |
| [BlogFactory](https://github.com/BlogFactoryHQ/blogfactory) | Self-hosted, multi-site control plane for evidence, agent work, human review, and draft-only CMS delivery |
| [Ghost Publisher MCP](https://github.com/BlogFactoryHQ/ghost-publisher-mcp) | Independent local MCP server for Ghost drafts, diagnostics, scheduling, and separately approved publishing |
| [Source-Backed Blog Writer](https://github.com/BlogFactoryHQ/source-backed-blog-writer-skill) | Portable Agent Skill for researching, drafting, refreshing, and auditing evidence-backed articles |

The projects work independently or together. Installing one does not install the others or widen their authority boundaries.

## Build with us

The self-hosted release is currently being prepared in public. BlogFactory Cloud is coming soon; the roadmap records the remaining launch gates.

- [Run BlogFactory locally](https://github.com/BlogFactoryHQ/blogfactory#quick-start)
- [Read the self-hosting guide](https://github.com/BlogFactoryHQ/blogfactory/blob/main/docs/self-hosting.md)
- [Explore the release plan](https://github.com/BlogFactoryHQ/blogfactory/blob/main/FEATURE_PLAN.md)
