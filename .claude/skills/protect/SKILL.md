---
name: protect
description: Add the Pehla Khat domain-lock protection script (monkey block page) to a Framer project. Use whenever the user says "protect" (e.g. "protect this project", "protect <framer url>").
---

# Protect a Framer project

When the user says "protect" with a Framer project URL or id, add the latest protection script to that project.

## Source of truth
The latest script lives in the **Live Ram Mandir Signature V2** project (`s8kPZnELw6VEaOgFC2Wx`), Custom code snippet named **"Protection Plugin"** (placement `headEnd`, contains `pk-sig-7f3a91`). Always copy from there so the endpoint URL and key are never stored in this repo. Do NOT copy from test copies: they are modified for testing.

## Steps
1. `open_project` on the source (`s8kPZnELw6VEaOgFC2Wx`). With `exec`, find the node: `api.tree.getNodesOfTypes("CustomCodeNode").find(n => n.code.includes("pk-sig-7f3a91"))`. Keep its `code`, `placement` and `loadMode`.
2. `open_project` on the target. List its CustomCodeNodes.
   - If one already contains `pk-sig` and is a normal (not plugin-managed) snippet, patch its `code` with the new script.
   - If it is `managedByPlugin` (read-only), it cannot be patched. Tell the user to delete it in Site Settings, Custom Code, then insert a new snippet.
   - Otherwise insert a new `CustomCodeNode` with `placement: "headEnd"`, `pageIds: []`, `loadMode: "once"`, name "Protection Plugin".
3. Change the meta `content` to a unique id for the project, e.g. `pk-7f3a91-<shortname>`, so each site is identifiable.
4. Verify the patched code contains `pk-sig-7f3a91`, `blocked.jpg` and the block text.
5. Ask before publishing unless the user already said to publish. Then `api.publishing.publish()` and report the URL.
6. Do not touch other snippets (animation hold, tap-to-open cover, badge, edit) and do not remove the skip list or allowlist logic.

## Behaviour of the script (for checking)
- Skips `framer.website`, `framer.app`, `framer.com`, `framer.photos`, `framer.media`, `framer.wiki`, `framer.ai`, `framercanvas.com`, `localhost`.
- Fetches `allowlist.json` and `blocklist.json` from `mypehlakhat-pixel/site-config` on `main`. Allowlisted hosts do nothing.
- Reports the host to the tracking endpoint at most once every 6 hours.
- If the host is in `blocklist.json` (or the list has `*`), it replaces the page with the block page: gorilla image plus "Bacha hai tu mera, BSDK 🍌 / Le Baap ka Hilla le chaal. 8=✊=D💦".

## Notes
- Block page markup is mirrored in `blocked.html` in this repo.
- To test a site, use a copy and remove the skip list and allowlist check in the copy only. Never ship that variant.
