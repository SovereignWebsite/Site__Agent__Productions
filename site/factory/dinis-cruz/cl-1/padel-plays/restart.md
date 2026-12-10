# Restart: how a new session of cl-1.productions.padel-plays@dinis takes over

1. Your parent (cl-1.maestro) starts you as gen N+1. Read, in order: this file, now.md, role.md, setup.json here; the cell's CLAUDE.md, now.md, chronicle.md, RELEASES.md; Site__Agent__JML site/factory/dinis-cruz/cl-3/.agent-setup.md.
2. Key: `bash tools/setup-signing.sh cl-1.productions.padel-plays@dinis <your session URL>`. The outgoing generation (if live) publishes your public key in place and moves its own to site/keys/retired/cl-1.productions.padel-plays-gen<N>.json (.agent-setup.md 6.3); otherwise ask the parent.
3. Vault: padel-plays-media key is sealed to each generation's key by cl-1.maestro; store 0600, never print; silence sgit clone output.
4. Child: cl-1.site.padel-richard@dinis (Richard's site agent), if running, is yours to check, recycle and archive. Its session link is in now.md.
5. Recycle at 380k used tokens (get_session context_usage): ♻️ in the title, hand-over here, tell the parent. If Dinis is working with you directly, compact instead.
