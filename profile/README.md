<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/nocleye-hero-github-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/nocleye-hero-github-light.png">
    <img src="assets/nocleye-hero-github-light.png" alt="Nocleye: the control point for your API traffic">
  </picture>
</p>

<p align="center">
  <a href="https://nocleye.com">Website</a> ·
  <a href="https://nocleye.com/docs">Docs</a> ·
  <a href="https://nocleye.com/docs/releases/">Releases</a> ·
  <a href="https://hub.docker.com/r/nocleye/api-gateway">Docker Hub</a>
</p>

---

Hi, we are **Nocleye**: the control point for your API traffic.

We build tools for teams that run their own APIs and want a single, clear place to decide what gets in, who is calling, and how much they can call.

## How we work

- **Simple to use.** Our focus is to make the easiest API gateway to use. One file describes everything.
- **Mistakes caught before you ship.** One command tells you whether your config is correct before anything runs.
- **Self-hosted.** It runs on your own infrastructure, in front of your own services.
- **Clear priorities.** We deliver in this order: **Security → Ergonomics → New features → Performance.**

## What we make

The **Nocleye API Gateway** is a self-hosted entry point for your backend services, configured with one YAML file. It is in beta today, and we are working toward a stable release. Run it with Docker, as a Linux binary, or on Kubernetes with the Helm chart.

| Repository | What is in it |
|---|---|
| [api-gateway](https://github.com/nocleye/api-gateway) | Release notes, examples for the tutorials and a local Kubernetes lab |
| [api-gateway-helm](https://github.com/nocleye/api-gateway-helm) | The Helm chart, published at `oci://registry-1.docker.io/nocleye/api-gateway-chart` |

Learn more in the [documentation](https://nocleye.com/docs/).

## Get in touch

- Bugs, feature requests and questions: [open an issue](https://github.com/nocleye/api-gateway/issues/new/choose)
- Security issues: please email [contact@nocleye.com](mailto:contact@nocleye.com) instead of opening a public issue
- Anything else, or just to say hi: [contact@nocleye.com](mailto:contact@nocleye.com)
