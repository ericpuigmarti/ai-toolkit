# Grok Build Agents Window / Projects

Use the currently available native surfaces; names and controls may differ by version, plan and Maple admin policy. Do not fabricate tool calls or claim the agent can operate UI controls it cannot access. Give the user a short manual step when needed.

- **Project coordinator:** use the member's coordinator chat for setup decisions and bounded delegation. Use native task board for active work, not an additional task tracker file. Do not use side chats for operations requiring permissions, repository connections or task changes.
- **Context:** inspect the actual shared Project store. Documentation currently describes `/cursor/stores/self` for shared context and `/cursor/stores/user` for personal context. Confirm these in the runtime; do not write project files into the personal store. Use existing `preferences.md`, `notes.md`, `workflows/` or `principles/` if present. Link initiative instructions instead of duplicating native rules.
- **Team:** confirm correct Maple team, invite-based membership, approved cloud agent use and any enterprise restrictions. Each teammate must join, independently read shared context and contribute from their own coordinator. Verify required private repo and integration access per person; account connection alone is insufficient. A personal skill is not automatically shared; use approved team distribution and verify availability.
- **Cloud workers:** distinguish independent VM checkouts from shared context. Prefer isolated workers for independent work, same-VM only when the task requires that checkout and the environment supports it. Keep setup tasks bounded, report evidence back to the coordinator, avoid overlapping writes. Confirm repository connections and base revisions before running workers.
- **MCP and permissions:** inspect actual tools and approval mode in the Agents Window. Team MCP availability, personal authentication and cloud worker access can differ. OAuth may be per-user. Route missing team connections to admins; do not change approvals, grant scopes or embed credentials. Use approved configuration rather than copying personal settings. Agents Window and Terminal UI may use different configuration conventions; do not assume one applies to the other.
- **Preview:** use approved native preview or environment-sharing capability if available. Record URL, route, branch/commit, worker/environment and restart method. If preview is required now, verify every collaborator can independently open and use the same running experience with approved test data; record each result. Desktop or Try Live access alone is insufficient. If only a private/local preview exists, mark shared preview unverified or blocked. Do not expose ports publicly or bypass authentication.

## Sources (consult when needed)
- Projects: https://docs.grok.com/build/agents-window/agent/projects
- Project context and coordinator practices: https://grok.com/help/ai-features/projects
- Agents Window MCP: https://docs.grok.com/build/agents-window/mcp
- Cloud agent capabilities: https://docs.grok.com/build/agents-window/cloud-agent/capabilities

Platform guidance checked against public documentation on 2026-12-15; Maple-specific availability must be verified during execution.

- **Notifications:** native task assignments and @mentions are not proof of delivery. Agree claim, handoff, notification and acknowledgement conventions; verify delivery with consent or use an agreed fallback.
