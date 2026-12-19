<p align="center"><img src="https://raw.githubusercontent.com/cloud-boot/brand/main/social/cloud-boot.png" alt="cloud-boot/cloud-boot.github.io" width="720"></p>

# cloud-boot/cloud-boot.github.io

Sources for [cloud-boot.github.io](https://cloud-boot.github.io), the
cloud-boot landing page, built by [Hugo](https://gohugo.io).

## Layout

```text
.
├── hugo.toml                       Site config, hero buttons, brand colours
├── go.mod, go.sum, kit.go          Pin of the shared landingkit module
├── content/_index.md               Homepage marker (empty)
├── layouts/
│   ├── index.html                  Page body
│   └── partials/
│       └── hero-terminal.html      Terminal shown in the hero
└── static/favicon.svg              Logo
```

## Build locally

Hugo resolves the landingkit module with the `go` command, so both are needed:

```sh
hugo server                         # live reload at http://localhost:1313/
hugo --gc --minify                  # production build in ./public/
```

The version CI builds with is pinned in `.github/workflows/hugo.yml`.

## Edit the content

- Hero buttons: `[[params.cta]]` in [`hugo.toml`](hugo.toml).
- Sections: [`layouts/index.html`](layouts/index.html).
- Terminal: [`layouts/partials/hero-terminal.html`](layouts/partials/hero-terminal.html).

## Deploy

`.github/workflows/hugo.yml` builds every pull request, and builds and deploys
every push to `main`.

## The design is not here

It comes from the shared Hugo module
[`go-fleettools/landingkit`](https://github.com/go-fleettools/landingkit),
pinned in `go.mod` (Renovate bumps it); `kit.go` keeps `go mod tidy` from
deleting that requirement. `[params.brand]` in `hugo.toml` is read from the logo by
`landingkit brand`. A file under `layouts/partials/` with the name of one of the
kit's would silently override it.
