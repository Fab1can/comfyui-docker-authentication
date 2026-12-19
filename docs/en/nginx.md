# Nginx Configuration

Source file: `nginx/default.conf`  
Image: `nginx:alpine`

---

## Complete annotated configuration

```nginx
server {
    listen 80;
    server_name localhost;
```

Nginx listens on port 80 inside the container.  
Docker Compose maps this to `HOST_PORT` on the host.

---

### 401 error handling — JSON or login form

```nginx
    proxy_intercept_errors on;
    error_page 401 = @auth_unauthorized;

    location @auth_unauthorized {
        if ($http_accept ~* "text/html") {
            return 302 /login;
        }
        default_type application/json;
        return 401 '{"error":"Unauthorized","message":"Missing or invalid auth cookie"}';
    }
```

`proxy_intercept_errors on` lets Nginx intercept the 401 errors raised by `auth_request` and replace them with a custom response.

When a protected request fails authentication, Nginx distinguishes the client type via the `Accept` header:
- **Browsers** (`Accept: text/html`) → `302` redirect to `/login`, the public OTP form page.
- **API / fetch / WebSocket clients** → unchanged `401` JSON response, so clients expecting JSON are not confused.

---

### `/login` — OTP login form page

```nginx
    location = /login {
        auth_request off;
        root /usr/share/nginx/html;
        try_files /login.html =404;
    }
```

The only public static location: it serves `nginx/www/login.html` (mounted read-only at `/usr/share/nginx/html` via Docker Compose) without requiring authentication.  
The page shows an OTP form and calls `GET /auth/login?otp=...` via `fetch`; on success it sets the `jwt` cookie and redirects to `/`.

---

### `/auth/` — public authentication routes

```nginx
    location /auth/ {
        auth_request off;

        # Let the auth-server's own error responses (401 "Invalid OTP",
        # 429 rate limit) pass through instead of applying error_page 401.
        proxy_intercept_errors off;

        proxy_pass         http://auth-server:3001/;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
```

`auth_request off` explicitly disables the JWT check for this prefix, so unauthenticated clients can reach the login endpoint.  
`proxy_intercept_errors off` is required so the global `error_page 401` does not replace the auth-server's own error responses (e.g. `401 Invalid OTP` or `429 Too many login attempts`): the login form must read the original JSON to show the right message.  
Requests to `/auth/login`, `/auth/logout`, etc. are proxied to port 3001 of the `auth-server` container.

---

### `/auth/health` — health probe

```nginx
    location /auth/health {
        proxy_pass       http://auth-server:3001/health;
        access_log       off;
    }
```

A dedicated block for the health endpoint with logging suppressed to avoid noise.

---

### `/_auth_request` — internal JWT validation

```nginx
    location = /_auth_request {
        internal;

        # Disable error interception here: if the auth-server's 401 went through
        # error_page it would become a 302, and auth_request would fail
        # with 500 "unexpected status".
        proxy_intercept_errors off;

        proxy_pass              http://auth-server:3001/verify;
        proxy_pass_request_body off;
        proxy_set_header        Content-Length   "";
        proxy_set_header        Authorization    "Bearer $cookie_jwt";
    }
```

`internal` prevents clients from calling this location directly (returns 404 if requested externally).  
`proxy_intercept_errors off` is essential: the 401 returned by `/verify` must reach `auth_request` unchanged (it is handled as a deny); if the global `error_page 401` intercepted it and turned it into a 302 redirect, `auth_request` would fail with 500.  
`proxy_pass_request_body off` and `Content-Length ""` avoid sending the original request body to the auth-server, which only needs to verify the token.  
`Authorization "Bearer $cookie_jwt"` translates the `jwt` HTTP-only cookie into the `Authorization` header expected by `verifyToken` middleware.

---

### `/` — protected ComfyUI reverse proxy

```nginx
    location / {
        auth_request /_auth_request;

        proxy_pass         http://comfyui:3000;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   Authorization     "Bearer $cookie_jwt";

        # WebSocket support
        proxy_http_version 1.1;
        proxy_set_header   Upgrade    $http_upgrade;
        proxy_set_header   Connection "upgrade";
        proxy_read_timeout 86400;
    }
}
```

`auth_request /_auth_request` fires a sub-request before passing traffic to ComfyUI:
- Sub-request returns **2xx** → Nginx continues to proxy the original request
- Sub-request returns **4xx/5xx** → Nginx returns the same status code to the client (401 by default)

**WebSocket handling**:
- `proxy_http_version 1.1` is required for the `Upgrade` handshake
- `proxy_set_header Upgrade $http_upgrade` forwards the `Upgrade: websocket` header
- `proxy_set_header Connection "upgrade"` keeps the connection persistent
- `proxy_read_timeout 86400` sets a 24-hour read timeout, preventing Nginx from closing long-lived WebSocket connections

---

## Request routing table

| Path pattern | Auth required | Upstream |
|---|---|---|
| `/login` | No | Static file `nginx/www/login.html` |
| `/auth/*` | No | `auth-server:3001` |
| `/auth/health` | No | `auth-server:3001/health` |
| `/_auth_request` | Internal only | `auth-server:3001/verify` |
| `/*` (everything else) | **Yes** (JWT cookie) | `comfyui:3000` |

---

## Security considerations

- The `/_auth_request` location is `internal`, so it is not reachable from the internet.
- The JWT cookie is `httpOnly` and `sameSite=lax`, limiting CSRF and XSS exposure.
- The `/login` page is the only public static content: every other path requires a valid JWT.
- All auth validation logic lives in the `auth-server`; Nginx only acts as a gate.
- If `auth-server` becomes unavailable, all requests to ComfyUI will return 500 (fail-closed behaviour).
