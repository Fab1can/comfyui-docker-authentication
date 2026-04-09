Every time you learn something useful about this project, write it down at the bottom of this file. It can be information about the code structure, tips or guidance given by the developer, or how to solve a specific problem. The goal is to create a practical guide that helps you and others understand the project better and work more efficiently.

- In this stack, the ComfyUI frontend JSON parse error `Unexpected token '<'` can be caused by Nginx returning HTML error pages for API failures.
- During image generation, `POST /api/prompt` may fail if the Nginx `auth_request` subrequest to `/verify` times out; check Nginx logs for `subrequest: "/_auth_request"` and `auth request unexpected status: 504`.
- For Nginx `auth_request` locations, disable body forwarding with `proxy_pass_request_body off;` and clear `Content-Length` to prevent auth subrequest hangs on POST requests.
- Keep API error responses JSON-shaped (not default HTML pages) to avoid frontend JSON parsing failures.