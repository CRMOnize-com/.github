<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/CRMOnize-com/.github/main/profile/assets/operations-compact.png">
  <img src="https://raw.githubusercontent.com/CRMOnize-com/.github/main/profile/assets/operations.png" alt="CRMOnize. Connected business operations." width="1000">
</picture>

# Modular Business Operating Platform

CRMOnize builds business software for the people who sell, support customers and plan work. We’re developing seven products around a shared foundation, starting with CRM. The aim is for a team to adopt the product it needs today and connect another when its work calls for it.

Based in Egypt, we design for teams working in Arabic and English across the Middle East and North Africa.

Alongside the platform, our engineering team releases open-source tools for developers, starting with **[ToolOnize](#open-source-from-our-team-toolonize)**.

## Product ecosystem

### Core products

| Product | Work it supports |
| --- | --- |
| [CRM](https://crmonize.com/product/crm)<br>In development | Track leads, customers and deals. Give every opportunity an owner and a next step. |
| [Contact Center](https://crmonize.com/product/contact-center)<br>Planned | Route customer conversations across channels, assign cases to agents and follow them through resolution. |
| [Human Resources](https://crmonize.com/product/hr)<br>Planned | Manage employee records, leave requests and approvals. |
| [Workforce Management](https://crmonize.com/product/wfm)<br>Planned | Plan staffing, publish shifts and manage schedule changes across teams. |

### Satellite products

| Product | Work it supports |
| --- | --- |
| [Salezy](https://crmonize.com/product/salezy)<br>In development | Track sales targets and performance, calculate commissions and review the statements behind each payout. |
| [Lead Miner](https://crmonize.com/product/lead-miner)<br>Planned | Discover and qualify B2B prospects for sales outreach. |
| [PulseOps](https://crmonize.com/product/pulseops)<br>Planned | Monitor uptime and latency, investigate alerts and follow incidents through recovery. |

## How the products fit together

The [Platform Layer](https://crmonize.com/platform) is the shared foundation in development. Its scope covers identity, tenant administration, permissions, product entitlements, subscriptions and auditing. Each product owns its domain records. Connections between products are designed around what an organization has enabled and what the person doing the work is allowed to do.

<img src="https://raw.githubusercontent.com/CRMOnize-com/.github/main/profile/assets/product-handoff.png" width="640" alt="Planned example. Lead Miner holds a qualified prospect. An authorized handoff can create a CRM record. Both products rely on the shared Platform Layer for identity, product access and permissions.">

In the planned Lead Miner–CRM workflow, a sales team can choose which qualified prospects to bring into its pipeline. The representative taking the next step must have access to the receiving CRM workspace.

## Engineering and trust

- **Tenant boundaries.** We design access around the organization, the person’s role and the records they are allowed to use. A product subscription and an individual permission answer different questions.
- **Reviewable changes.** We work in small increments, document the reason for a change and review evidence for the workflows it affects before describing it as released.
- **Bilingual by design.** Arabic right-to-left and English left-to-right layouts are part of interface design and review. Keyboard navigation, readable text and clear labels matter in both.

[Engineering principles](https://github.com/CRMOnize-com/.github/blob/main/docs/engineering.md) · [Security and trust](https://crmonize.com/security)

## Open source from our team: ToolOnize

<a href="https://github.com/CRMOnize-com/toolonize"><img src="https://raw.githubusercontent.com/CRMOnize-com/toolonize/main/docs/images/logo-512.png" width="80" align="left" alt="ToolOnize logo"></a>

**[ToolOnize](https://github.com/CRMOnize-com/toolonize)** is the developer workspace our engineering team uses every day to build CRMOnize's products. We release it free and open source for every developer. The terminals, SSH sessions and apps for each project live in one window that comes back exactly as you left it.

<br clear="left">

- **Survives anything.** Close the app, reboot or lose power: the same window, terminals, folders and output come back. Commands with side effects are never re-run on their own.
- **One workspace per project.** Dev server, tests, git and server logs side by side in Grid, Focus, Tabs or Master + Stack layouts. Switching projects takes one click.
- **SSH that just works.** Pick hosts from your `~/.ssh/config`, reconnect automatically when the connection drops, and copy and paste from tmux or vim on the server.
- **Safe by design.** It finds the tools already on your machine without running them, and anything unusual waits for your review. No account, no telemetry, and every update is signed.
- **Built for our region.** A full Arabic right-to-left interface next to English, on Linux and Windows.

<a href="https://github.com/CRMOnize-com/toolonize"><img src="https://raw.githubusercontent.com/CRMOnize-com/toolonize/main/docs/images/workspace.png" alt="ToolOnize: a project workspace with four terminals and a project note" width="100%"></a>

**[Download for Linux or Windows](https://github.com/CRMOnize-com/toolonize/releases/latest)** · [Source code](https://github.com/CRMOnize-com/toolonize) · [Report an issue](https://github.com/CRMOnize-com/toolonize/issues) · MIT / Apache-2.0

## Follow the first release

The corporate website carries the status of each product. Teams interested in the first CRM release can register their interest or contact us about a workflow they would like to discuss.

[Website in English](https://crmonize.com/) · [Website in Arabic](https://crmonize.com/ar) · [CRM early access](https://crmonize.com/early-access) · [Contact the team](https://crmonize.com/contact)
