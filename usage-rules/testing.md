# Req Testing Rules (req:testing)

## Plug-Based HTTP Mocks & Stubs with Req.Test
- Use `Req.Test` to stub HTTP requests without external network access or external mock servers.
- In `test/test_helper.exs` or test setup, call `Req.Test.verify_on_exit!(context)` or register `Req.Test.stub/2`.
- Define stubs with `Req.Test.stub(PlugName, fn conn -> ... end)` or named atom stubs `Req.Test.stub(:my_stub, fn conn -> ... end)`.
- Configure `Req` to route requests through the stub by passing `plug: {Req.Test, PlugName}` or `plug: {Req.Test, :my_stub}` in request options or `Req.new(plug: {Req.Test, PlugName})`.

## Response Helpers
- Use `Req.Test.json(conn, %{status: "ok"})` to send a 200 JSON response from a stub.
- Use `Req.Test.html(conn, "<p>hello</p>")` or `Req.Test.text(conn, "hello")` for HTML/text responses.
- Use `Plug.Conn.put_status(conn, 404)` before returning or sending responses to simulate HTTP error statuses.

## Simulating Network Failures
- To test retry logic or connection failure handling, use `Req.Test.transport_error(conn, :econnrefused)` or `:timeout`.
