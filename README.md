# ComfyUI Docker Authentication

A Docker Compose stack that runs [ComfyUI](https://github.com/comfyanonymous/ComfyUI) behind an Nginx reverse proxy protected by JWT-based authentication.  
A lightweight Node.js auth server handles login via a rotating OTP and issues signed JWT tokens stored as HTTP-only cookies.

## Features

- **OTP login form**: unauthenticated browser visitors are redirected to `/login`, where they can enter the current OTP; API clients still receive a JSON `401`.
- **Rotating OTP** (5 digits, 30 s by default) printed in the auth-server logs.
- **JWT sessions** stored in HTTP-only cookies, validated by Nginx via `auth_request`.
- **Full ComfyUI support**, including WebSocket proxying.

## Quick start

```bash
# 1. Clone and configure
git clone https://github.com/Fab1can/comfyui-docker-authentication.git
cd comfyui-docker-authentication
cp auth-server/.env.example auth-server/.env
# Set JWT_SECRET in auth-server/.env

# 2. Start
docker compose up -d

# 3. Open the login page
open http://localhost:8188
```

Unauthenticated visitors are redirected to `/login`, a web form where they enter the current OTP:

```bash
# Get the OTP (rotates every 30 seconds by default)
docker compose logs auth-server | grep OTP
```

Enter the OTP in the form and you're in.  
CLI alternative: `curl -c cookies.txt "http://localhost:8188/auth/login?otp=<OTP>"` sets the same JWT cookie.

## Prerequisites

- Docker ≥ 24 + Docker Compose ≥ 2
- NVIDIA Container Toolkit (GPU support)

## Documentation

Full documentation (English & Italiano) is available in the [`docs/`](docs/README.md) folder.
