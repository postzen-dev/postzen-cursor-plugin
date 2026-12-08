# Changelog

All notable changes to this plugin will be documented here.

## 1.2.7 — README cleanup

- Claude Code: removed the README's Development section, which showed a clone-and-run command. Contributors work in `postzen-dev/postzen-plugins`. No changes to skills or the MCP connection.
- Grok, Cursor and Codex: version bump only.

## 1.2.6 — AI content labels

The `post` skill now sets each platform's AI label when the media is AI-generated or AI-edited: `settings.isAiGenerated` on Instagram targets (feed, reel, story, carousel) and `settings.isAigc` on TikTok direct posts. Neither label can be added after publishing, so the skill asks when it's unclear whether the media is AI-made. No changes to packaging or the MCP connection.

## 1.2.5 — MCP signup attribution

The hosted MCP server URL is `https://mcp.postzen.dev/mcp?ref=cursor-plugin`. PostZen reads the `ref` query parameter to attribute signups that start from this plugin. The server name stays `postzen`.

## 1.2.4 — wording cleanup

- Claude Code: removed the README's headless setup section.
- All hosts: the `connect` skill rewords the Bluesky step and the rule against handling login details in chat. Behaviour is unchanged.

## 1.2.3 — directory listing fixes

- Claude Code: the README's headless setup section now links to the PostZen docs. The plugin connects with OAuth.
- Claude Code: added a plugin icon and a privacy policy link to the manifest. No changes to skills or the MCP connection.
- Grok, Cursor and Codex: version bump only.

## 1.2.2 — tagged links

Links to postzen.dev and the PostZen dashboard in the README and the connect skill now carry UTM parameters naming the plugin, so PostZen can tell which plugin a sign-up came from. No changes to skills, commands or the MCP connection.

## 1.2.1 — skill corrections

Factual fixes to the four skills, verified against the MCP tool schemas. No packaging changes.

- `queue`: `updateQueueSlot` replaces a queue's whole slot list (it does not move one slot), and `deleteQueueSlot` without `queueId` deletes every queue on the profile. The skill now reads the queue, edits the list, and sends it back with `queueId`; deleting a queue requires an explicit `queueId` and the user's confirmation by name. Placed posts keep their times instead of "redistributing". `previewQueue` returns free upcoming slots only; queued posts come from `listPosts` with `status: "queued"`. Profiles have no timezone, so the skill no longer refers to one.
- `analytics`: `getDailyMetrics` aggregates post metrics by publish or received date; it is not account-level data. Added the `attribution` modes and the UTC/`post_count` caveats for `getBestTimeToPost`.
- `post`: `scheduledFor` accepts any ISO 8601 offset, not only UTC. Documented the `queuedFromProfile` + `queueId` mode as the fourth creation mode, the mode combinations that return 400, and the 100 MB / direct-URL rule for external media.
- `connect`: PostZen's own OAuth callback completes the connection; `completeConnect` is not part of this flow. Added `profileId` and the 10-minute expiry to the start step, the 30-minute Pinterest board-selection window, and Telegram's access-code flow alongside Bluesky's hosted sign-in page.

## 1.2.0 — OpenAI Codex plugin

- Added the OpenAI Codex plugin (`postzen-dev/postzen-codex-plugin`): same hosted MCP server and four skills, packaged in the `.codex-plugin/plugin.json` format. No changes for other hosts.

## 1.1.0 — generated from the unified source repository

- The plugin is now generated from `postzen-dev/postzen-plugins`, with no functional changes.
- The Claude Code plugin version jumps from 0.1.0 to align with the other hosts.

## 1.0.0 — initial release

- Added the `postzen` MCP server pointing at `https://mcp.postzen.dev/mcp?ref=cursor-plugin` (OAuth 2.1 with dynamic client registration — nothing to configure).
- Added four skills: `postzen-post`, `postzen-queue`, `postzen-analytics`, `postzen-connect`.
- Logo: PostZen's official mark.
