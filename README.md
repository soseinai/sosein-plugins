# Sosein Plugins

Official plugins for connecting Codex, Claude Code, and Google Antigravity to
Sosein production and staging environments.

The `sosein` plugin connects agents to the production Sosein MCP server. It
supports OAuth sign-in and lets an agent recall memories and search, read,
create, and edit Sosein's artifacts using the signed-in user's existing Sosein
permissions.

## Install in Codex

```sh
codex plugin marketplace add soseinai/sosein-plugins
codex plugin add sosein@sosein
```

Install the staging plugin when you explicitly want to work with non-production
Sosein data:

```sh
codex plugin add sosein-staging@sosein
```

Start a new Codex task after installation. Sosein will ask you to sign in when
the MCP connection is first used.

To fetch an updated marketplace snapshot and reinstall the latest plugin:

```sh
codex plugin marketplace upgrade sosein
codex plugin add sosein@sosein
```

## Install in Claude Code

```sh
claude plugin marketplace add soseinai/sosein-plugins
claude plugin install sosein@sosein
```

Install the staging plugin when you explicitly want to work with non-production
Sosein data:

```sh
claude plugin install sosein-staging@sosein
```

Run `/reload-plugins` or restart Claude Code after installation. Sosein will ask
you to sign in when the MCP connection is first used.

To update later:

```sh
claude plugin marketplace update sosein
claude plugin update sosein@sosein
```

## Install in Google Antigravity

Install from the Antigravity CLI using this repository (or from the Antigravity
Marketplace once published):

```sh
agy plugin install https://github.com/soseinai/sosein-plugins/tree/main/plugins/sosein
```

Install the staging plugin when you explicitly want to work with non-production
Sosein data:

```sh
agy plugin install https://github.com/soseinai/sosein-plugins/tree/main/plugins/sosein-staging
```

Sosein will prompt you to sign in via OAuth when the MCP connection is first
used. Both local Antigravity surfaces (CIMD / PKCE) and Antigravity Remote
Agents (RFC 7591 DCR / PKCE) are supported without manual client configuration.

## OAuth capabilities

New connections request the full supported MCP permission set at initial
OAuth consent: document read/search/write, review read/write, and memory
read/write. The exact scopes are:

```text
documents:read documents:search documents:write reviews:read reviews:write memories:read memories:write
```

These scopes do not bypass the user's account, workspace, artifact, or Memory
permissions. Existing grants keep their original scopes. If create/edit tools
are absent, inspect `sosein_profile.scopes` and `granted_tools`; re-authorize
with the full scope set, then refresh tools and start a new conversation.
Refreshing tools, refreshing a token, or updating a package does not add OAuth
permissions. When a host has an OAuth default-scopes setting, use the set above
before reconnecting. Do not ask the user for bearer tokens.

## Capabilities and access

The plugin can:

- inspect the delegated profile, account context, and workspace destinations;
- read maintained narrative context for the org, human owner, and relevant workspace;
- recall prior events, discussions, and decisions with citations;
- store finished episodic memories in an authorized Memory sphere;
- search documents, notes, records, and events;
- read artifacts, exact blocks, complete heading sections, and structured objects;
- observe bounded net changes after an artifact content sequence;
- create documents, notes, or records privately or in a workspace, from native
  agent Markdown or source Markdown;
- edit text, block structure, and object fields, and append to sections with current-content checks; and
- read and create reviews, comments, and suggestions; and
- open a live document panel in supporting hosts, with separate human sign-in
  and quiet autosave when the deployed server advertises the panel tool.

Each MCP identity is delegated from the signed-in human user in its respective
environment. Installing either plugin does not grant access to artifacts the
user cannot already access in that Sosein environment.

See [`plugins/sosein/README.md`](plugins/sosein/README.md) for the complete agent
surface and editing contract.

## Marketplace and host support

Production and staging are distributed from this Git-backed marketplace. Each
plugin bundles its MCP endpoint and prompted OAuth connection; users do not
need to register a separate ChatGPT connection or configure an MCP URL.
Installing a package does not grant access beyond the user's Sosein permissions.

The document panel requires a host with MCP UI support and a server deployment
that advertises the panel tool. CLI and IDE artifact tools remain available
without rendering the panel. GitHub-imported packages with MCP declarations are
currently desktop-only in ChatGPT; this release does not establish web or Dot
distribution. OpenAI directory publication and publisher verification are
separate from installing this marketplace in Codex.

## Maintaining MCP Alignment

The artifact and narrative guidance uses the merged Sosein Cloud contract at
commit `46f17c29603817dac7f146600b26be8721ab4939` (2026-09-21 UTC). This is a
source-contract baseline, not a claim that both hosted environments have
deployed that revision. The connected server's tool schemas
and delegated scopes determine what is available. Recall requires
`memories:read`, `documents:read`, and `documents:search`; reconnect or re-authorize
an older grant if one of those scopes is missing. Narrative reads require
`memories:read` and delegated sphere access; account and caller authority come
from the connected host. Use `delegated_access.accounts[].id` from the profile
when an artifact tool needs `account_id`, not a top-level profile field.
Missing narratives are coverage gaps; dependency failures remain failures.
Retain gaps and failures with the conversation context without claiming
complete coverage or widening scope. See each plugin skill for the fixed
conversation context rules.

When the server changes, compare the Harness catalog in
`strands/harness/crates/sosein-harness-core/src/catalog/{mod,definitions}.rs`
with both plugins' skills and README tables. Cloud's MCP endpoint delegates tool
discovery to Harness. Keep the two workflows identical except for
environment routing. Update Codex, Claude, and Antigravity package versions
together.

## Repository contents

This public repository contains the production and staging Sosein plugins. The
staging plugin is intended only for explicit testing and non-production work.
Internal engineering plugins are not distributed here.

Sosein is proprietary software. The plugin package is published here for use
with Codex, Claude Code, and Google Antigravity; no additional license is
granted beyond that use.
