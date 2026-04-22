<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.

# Project Rules

- No placeholders, stubs, mocks, fake data, or demo fallbacks in product code.
- If a feature depends on a real integration, wire the real integration or surface an explicit unavailable/error state.
- Do one concrete change at a time, finish it, verify it, then move to the next.
<!-- END:nextjs-agent-rules -->
