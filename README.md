# OpenFundraise for Claude, ChatGPT and Codex

OpenFundraise is a fundraising platform for nonprofits. This plugin connects Claude, Claude Code, ChatGPT and Codex to your OpenFundraise organization so you can ask about fundraising totals and trends, campaigns and goals, individual donations and supporters, events and ticket sales, recurring giving, donor traffic sources, checkout conversion, A/B experiments, peer-to-peer pages and payouts.

You sign in with your OpenFundraise account. The assistant sees only the organizations you belong to, limited to what your role can already see in the OpenFundraise dashboard, and can check all of them at once. With your approval it can resend a donation receipt to the donor's email on file or add a staff note to a supporter. In the ChatGPT, Codex and Claude directory apps it cannot refund gifts, change recurring plans, edit checkout settings or message donors. In Claude Code you can grant a separate Manage permission for refunds and checkout changes, each previewed and approved one at a time.

## What's in the plugin

- A remote MCP server at `https://openfundraise.org/mcp/dashboard`. It uses OAuth sign-in with your OpenFundraise account; no API keys are stored in the plugin.
- A skill that explains which tool answers which question and how OpenFundraise reports amounts.

The skill, the plugin manifests and `LISTING.md` are generated from the server's public tool catalog at `https://openfundraise.org/mcp/dashboard/catalog` by the Catalog GitHub workflow (`.github/workflows/catalog.yml`). Edit `scripts/SKILL.template.md`, not the skill, then run the workflow with regenerate to open a pull request. A daily check fails when the server's tools change and the plugin has not been regenerated.

## Install

**Claude Code**

```
claude plugin marketplace add OpenFundraise/openfundraise-plugin
claude plugin install openfundraise@openfundraise
```

Then run `/mcp` in Claude Code, choose **openfundraise** and sign in with your OpenFundraise account.

**Claude, ChatGPT and Codex**

Install OpenFundraise from the Claude directory or the ChatGPT plugin directory, then sign in when prompted.

## What the plugin sends and stores

The plugin talks only to `openfundraise.org`. Each tool call sends the tool's arguments to OpenFundraise, which checks your role and returns the requested data.

OpenFundraise records usage analytics for each call in PostHog: your OpenFundraise user ID, name and email, the organization, the tool name, how long it took, whether it failed, and the assistant app. Tool arguments and results, which contain donor data, are not sent to PostHog. Write actions are also recorded in your organization's audit log. See the [OpenFundraise privacy policy](https://openfundraise.org/privacy).

Sharing the assistant's model and a short reason for each call is off by default. An owner or admin can turn it on under Settings > Analytics tools > Share AI usage details with OpenFundraise. Until then the tools do not ask Claude for either one. When it is on, emails and phone numbers are removed from the reason before it is stored.

To disconnect, remove the connection in your assistant's settings.

## Support

Email support@openfundraise.org or visit [openfundraise.org/contact](https://openfundraise.org/contact). Documentation: [openfundraise.org/developers/mcp](https://openfundraise.org/developers/mcp).
