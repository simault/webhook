# Simault Webhook

A Kubernetes and OpenShift admission webhook. It adds the [Simault proxy](https://github.com/simault/proxy) as a sidecar to pods that ask for it with the annotation `simault.com/inject-proxy: "true"`.

**Image:** `ghcr.io/simault/webhook:1.0.2` for linux/amd64 and linux/arm64. It runs as a non-root user and has no shell.

## Use it

```bash
docker run --rm ghcr.io/simault/webhook:1.0.2 --help
```

By default it adds `ghcr.io/simault/proxy` with its own version. `--proxy-image` sets another. Version `1.0.1` needs `--proxy-image=ghcr.io/simault/proxy:1.0.1`.

It needs a Simault server. Start one with the [quickstart](https://github.com/simault/releases#readme).

## Verify it

You need [cosign](https://github.com/sigstore/cosign) 3 or later.

```bash
cosign verify ghcr.io/simault/webhook:1.0.2 \
  --certificate-identity-regexp='^https://github.com/simault/releases/.github/workflows/publish-image.yml@' \
  --certificate-oidc-issuer='https://token.actions.githubusercontent.com'
```

## Without access to ghcr.io

Each [release](https://github.com/simault/webhook/releases) has the same image as a file:

```bash
skopeo copy --all oci-archive:simault-webhook-1.0.2-image.oci.tar docker://registry.example.com/simault/webhook:1.0.2
```

## About this repository

It holds the releases of this image, not its source code. Releases, known gaps, security reports and licence information are in [simault/releases](https://github.com/simault/releases). The licence text is also in the image, under `/usr/share/licenses/simault/`.
