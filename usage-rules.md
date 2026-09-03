# Req Usage Rules

## Core API Usage
- Use high-level functions `Req.get!/2`, `Req.post!/2`, `Req.put!/2`, `Req.delete!/2`, or `Req.request!/1` for standard HTTP calls.
- To share configuration across multiple requests, build a reusable `req` struct using `Req.new(base_url: "https://api.example.com", auth: {:bearer, token})` and pass it as the first argument: `Req.get!(req, url: "/users")`. Options passed to `Req.get!(req, opts)` merge with and override `req` struct defaults.

## Body Encoding & Decoding
- **JSON Requests**: Pass `json: %{key: "value"}`. Req automatically sets header `content-type: application/json` and encodes the map/struct to JSON.
- **Form Requests**: Pass `form: [key: "value"]` for URL-encoded forms, or `form: [file: {:file, "path/to/file"}]` for multipart forms.
- **Response Decoding**: `Req.Decode` automatically decodes response bodies based on `content-type` (JSON maps/lists, CSV, NDJSON, tar, zip, gzip, brotli, zstd). Access the decoded payload directly in `resp.body`.

## Headers Handling
- Header names in `Req.Response` maps are normalized to downcased strings (e.g., `resp.headers["content-type"]`).
- Always use `Req.Response.get_header(resp, "content-type")` or `Req.Request.get_header(req, "content-type")` for case-insensitive header lookup/manipulation.
- Do NOT assume headers are represented as lists of tuples `[{"Header", "Val"}]`. If interoperability requires a tuple list, use `Req.get_headers_list(resp)`.

## Error Handling & Status Expectations
- `Req.get/2` returns `{:ok, %Req.Response{status: status}}` for all HTTP responses, including 4xx/5xx status codes. It only returns `{:error, %Req.TransportError{}}` or exception structs on connection failure or network errors.
- `Req.get!/2` returns `%Req.Response{}` for 2xx/3xx/4xx/5xx statuses, but raises `Req.TransportError` or network exceptions on failure.
- To raise an error on 4xx/5xx HTTP status codes, set `http_errors: :raise` or use the `:expect` option (e.g. `expect: :success` or `expect: 200..299`).
