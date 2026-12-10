# llama-swap WoL proxy (dev)

This image builds `wol-proxy` from the `dev` branch of
[cbrherms/llama-swap](https://github.com/cbrherms/llama-swap/tree/dev).
Unlike the [release image](../llama-swap-wol-proxy/README.md), it supports
running a command instead of sending a Wake-on-LAN packet.

The image is published as `ghcr.io/cbrherms/llama-swap-wol-proxy-dev:rolling`.
Changes to the upstream branch do not automatically trigger a build: run the
Release workflow for `llama-swap-wol-proxy-dev` with release enabled to rebuild
and publish the current branch. Local Docker builds should use `--no-cache` to
pick up changes to the branch.

## Run

```sh
docker run --rm --name llama-swap-wol-proxy-dev \
  --env LS_WOL_UPSTREAM=http://192.168.1.13:8080 \
  --env LS_WOL_WAKE_COMMAND='/scripts/wake-server.sh' \
  --volume /path/to/wake-server.sh:/scripts/wake-server.sh:ro \
  --publish 8080:8080 \
  ghcr.io/cbrherms/llama-swap-wol-proxy-dev:rolling
```

Provide exactly one of `LS_WOL_MAC` (`-mac`) or `LS_WOL_WAKE_COMMAND`
(`-wake-command`), and set `LS_WOL_UPSTREAM` (`-upstream`). Other options,
including `LLAMA_SWAP_API_KEY`, are described in the
[release image documentation](../llama-swap-wol-proxy/README.md). Arguments
after the image name override their matching environment variables.

The command runs through `sh -c` as UID/GID `65532:65532`, with the container's
environment. Mount scripts and provide any executables, credentials, network
access, or permissions they need. Besides Alpine's basic tools, the image
includes `curl`.
Commands can run more than once for concurrent requests and must succeed within
`LS_WOL_TIMEOUT` seconds (default 60). Failure or timeout returns HTTP 502.
Avoid putting secrets in the command itself, as it may be visible in process
listings. See the [fork's documentation](https://github.com/cbrherms/llama-swap/blob/dev/cmd/wol-proxy/README.md)
for details.
