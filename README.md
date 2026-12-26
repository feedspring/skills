<p align="center">
  <a href="https://www.feedspring.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/logo-dark.svg">
      <img src=".github/logo-light.svg" alt="FeedSpring" width="236" height="48">
    </picture>
  </a>
</p>

# FeedSpring Agent Skill

Official [FeedSpring](https://www.feedspring.com) skill for AI coding agents. It teaches your agent to add live **Instagram, Google Reviews, TikTok and Dribbble** feeds to a website or app, with a design you fully control.

With the skill installed, your agent can:

- Pick the right delivery method for your stack: HTML attributes, a pre-made component or the GraphQL API
- Generate feed markup with the correct script and field names
- Start from responsive templates and adapt them to your site
- Troubleshoot a feed that renders nothing or looks wrong

For a full walkthrough, see [Build with AI agents](https://docs.feedspring.com/build-with/ai-agents/) in the FeedSpring docs.

## Install

Using the [skills CLI](https://github.com/vercel-labs/skills) (requires Node.js):

```bash
npx skills add feedspring/skills
```

The CLI asks which agents to install it for. By default the skill is added to the current project; add `-g` to make it available in all your projects.

### Manual install

Clone the repository into your agent's skills folder:

```bash
# Claude Code
git clone https://github.com/feedspring/skills.git ~/.claude/skills/feedspring

# Codex, Cursor
git clone https://github.com/feedspring/skills.git ~/.agents/skills/feedspring
```

To update a manual install, run `git pull` inside that folder.

## Use

Restart your agent or start a new session, then ask for what you need in plain language:

> Add an Instagram feed with the 6 latest posts to my homepage.

> Build a Google Reviews section for my Next.js site. The review text should be indexed by search engines.

> My TikTok feed renders nothing. Can you find out why?

The agent loads the skill when a request matches it. You can also call it by name: `/feedspring` in Claude Code and Cursor, `$feedspring` in Codex.

### Your Feed ID

To show your own content, create a feed in the [FeedSpring dashboard](https://app.feedspring.com) and give your agent the Feed ID. The prefix shows the source:

| Prefix | Source |
|---|---|
| `inst_` | Instagram |
| `google_` | Google Reviews |
| `tiktok_` | TikTok |
| `dribbble_` | Dribbble |

Feed IDs are public and safe to use in browser code. No API key is needed.

No Feed ID yet? The agent uses a placeholder feed so you can see the layout working. Replace the placeholder with your own ID before publishing.

## What's in this repository

| Path | Contents |
|---|---|
| [`SKILL.md`](SKILL.md) | Instructions the agent follows |
| [`references/attributes.md`](references/attributes.md) | Attribute options, rendering modes and loading states |
| [`references/feed-fields.md`](references/feed-fields.md) | Every field for every source |
| [`references/graphql-api.md`](references/graphql-api.md) | GraphQL endpoint, queries and errors |
| [`assets/templates/`](assets/templates) | Starting layouts |
| [`agents/openai.yaml`](agents/openai.yaml) | Display metadata for Codex |

## Links

- [Documentation](https://docs.feedspring.com/)
- [Components](https://www.feedspring.com/components)
- [Pricing](https://www.feedspring.com/pricing)
