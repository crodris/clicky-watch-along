# full-send pipeline profile
verify: tools/swift-check.sh && (cd worker && pnpm test && pnpm run typecheck)   # asked
merge-method: squash   # asked
reviewers: spec=opus, final=sol   # Neon removed 2026-11-29 over Google account ban risk
