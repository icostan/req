---
name: use-req
description: "Use this skill when developing with Req HTTP client, making HTTP requests, decoding responses, configuring Req.Test mocks/stubs, or writing step wrappers."
---

# Req Skill Guide

Req is a batteries-included HTTP client for Elixir.

## Quick Reference
- **GET Request**: `Req.get!("https://example.com").body`
- **POST JSON**: `Req.post!("https://example.com/api", json: %{name: "Alice"})`
- **Reusable Req**: `req = Req.new(base_url: "https://api.example.com")` -> `Req.get!(req, url: "/endpoint")`
- **Mocking**: `Req.Test.stub(MyStub, fn conn -> Req.Test.json(conn, %{ok: true}) end)` -> `Req.get!("https://example.com", plug: {Req.Test, MyStub})`

## Detailed Guidelines
- Consult `@deps/req/usage-rules.md` (or `usage-rules.md`) for core API rules, body encoding/decoding conventions, header downcasing rules, and error handling.
- Consult `@deps/req/usage-rules/testing.md` for `Req.Test` mocking patterns and simulating transport errors.
- Consult `@deps/req/usage-rules/steps.md` for writing request steps and v0.8+ step wrappers.
