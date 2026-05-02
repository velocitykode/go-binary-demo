# go-binary-demo

Minimal Go HTTP server used as a deploy fixture for Velship's "Go binary" app type. Stdlib-only, single binary, single web process.

## Endpoints
- `GET /healthz` returns `200 ok`. Wire as the health check in Velship's app create form.
- `GET /` returns `pong from go-binary-demo @ <hostname>`. Useful smoke test after deploy.

## Run locally

```sh
go run .
# or build + run
go build -o app .
PORT=9000 ./app
```

## Deploy with Velship

In Velship's create-app form, pick **Go binary** as the App Type. Defaults:

- Build Command: `go build -o app .`
- Start Command: `./app`
- Port: `8080`

Velship binds `PORT` from the form to the process env, so the binary picks it up automatically.

## License
MIT (c) 2026 velocitykode
