# Req Steps Rules (req:steps)

## Extending Req with Steps
- `Req` executes requests through a pipeline of steps (request, response, error).
- Attach custom request steps using `Req.Request.append_request_steps(req, step_name: fn request -> ... end)`.
- Request steps accept a `%Req.Request{}` struct and must return a `%Req.Request{}` struct or `{req, resp}` tuple to halt early.

## Req v0.8+ Step Wrappers
- In Req v0.8+, standalone response and error steps are deprecated in favor of **step wrappers**.
- Step wrappers wrap the execution of the request phase and allow inspecting or transforming both the request before execution and the response/error after execution.
- Use `Req.Request.append_request_steps/2` or `Req.Request.prepend_request_steps/2` for modern step design.
