# My Personal Portfolio

A clean, minimal, and mobile responsive portfolio website built with Next.js and Tailwind CSS, self-hosted on my home server.

## Live Demo

🌐 Check it out here: **[www.jacobkly.com](https://www.jacobkly.com)**

![Portfolio Screenshot](public/jacobkly-com.png)

## Development

```sh
npm ci
npm run dev    # http://localhost:4000
npm run lint
npm run build  # static export to out/
```

## Deployment

The site is a fully static export (`output: "export"`), served by nginx in a container.

1. A push to `main` runs [`.github/workflows/image.yml`](.github/workflows/image.yml): it lints and builds, then pushes `ghcr.io/jacobkly/jacobkly-web` tagged `:latest` and `:sha-xxxxxxx`.
2. On the server, [`deploy/docker-compose.yml`](deploy/docker-compose.yml) runs that image on the shared `edge` Docker network, with no published ports.
3. Watchtower sees the new `:latest` within a minute and restarts the container.
4. The Cloudflare tunnel routes `jacobkly.com` to `http://jacobkly-web:8080`.

To test the image locally:

```sh
docker build -t jacobkly-web .
docker run --rm -p 8099:8080 jacobkly-web   # http://localhost:8099
```
