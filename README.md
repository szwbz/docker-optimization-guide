# Docker Optimization Guide

## Build Optimization
- **Leverage Build Cache**: Order Dockerfile instructions from least to most frequently changed to maximize layer caching.
- **Use Multi‑Stage Builds**: Separate build and runtime stages; copy only the final artifacts into the lightweight final image.
- **Specify Precise `COPY`/`ADD` Context**: Limit the build context using `.dockerignore` to avoid sending unnecessary files.
- **Enable BuildKit**: Set `DOCKER_BUILDKIT=1` for parallel builds, cache mounts, and improved performance.
- **Cache Dependencies**: Install package managers' lockfiles (`package-lock.json`, `poetry.lock`, etc.) early and run `npm install`/`pip install` before copying source code.
- **Minimize `RUN` Layers**: Combine related commands with `&&` and clean up temporary files in the same layer.
- **Pin Base Image Versions**: Use explicit tags (e.g., `node:18-alpine`) to avoid unexpected rebuilds.

## Image Size Reduction
- **Base Image Choice**: Prefer minimal images like `alpine`, `scratch`, or language‑specific slim variants.
- **Remove Build‑time Packages**: In multi‑stage builds, install build tools only in the builder stage and omit them from the final stage.
- **Clean Package Manager Cache**: Run `apk --no-cache add` or clean `apt` caches (`rm -rf /var/lib/apt/lists/*`).
- **Strip Binaries & Docs**: Use `--no-install-recommends`, `--strip` flags, and delete documentation (`/usr/share/doc/*`).
- **Compress Layers**: Merge files where possible and avoid large unnecessary files (e.g., `.git`, tests, examples).
- **Use `.dockerignore` Effectively**: Exclude source files, local artefacts, and IDE configs from the build context.

## Security Hardening
- **Run as Non‑Root**: Add a non‑privileged user (`USER appuser`) and drop unnecessary capabilities.
- **Minimal Attack Surface**: Keep only runtime dependencies; avoid installing compilers or debuggers in the final image.
- **Regularly Update Base Images**: Pull latest security patches; use tools like `docker scan` or `trivy` to detect vulnerabilities.
- **Read‑Only Filesystem**: Use `--read-only` flag or set appropriate permissions on critical directories.
- **Limit Network Access**: Disable unnecessary ports; use `EXPOSE` only for services you need.
- **Use Trusted Images**: Verify image signatures with Docker Content Trust (DCT) or Notary.
- **Run Security Scans**: Integrate scanning into CI pipelines.

## Common Pitfalls to Avoid
- **Copying Entire Context**: Forgetting `.dockerignore` leads to huge build times and large images.
- **Unpinned Base Images**: Using `latest` can cause breaking changes and unexpected rebuilds.
- **Leaving Build Tools in Final Image**: Results in bloated images and larger attack surface.
- **Running as Root**: Increases risk if container is compromised.
- **Too Many Layers**: Each `RUN`, `COPY`, `ADD` creates a layer; excessive layers add overhead.
- **Ignoring Cache Invalidation**: Changing a low‑level layer invalidates the entire cache, slowing builds.
- **Not Scanning Images**: Missing known CVEs leads to security incidents.
