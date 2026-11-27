# Atrium agent docs (Docusaurus) on the Atrium VPS, moved from Vercel on 27 Nov 2026.
# bun installs and builds the static site; nginx serves it with the same headers Vercel used.
FROM node:22-bookworm-slim AS build
COPY --from=oven/bun:1.3.2 /usr/local/bin/bun /usr/local/bin/bun
WORKDIR /site
COPY . .
RUN bun install --frozen-lockfile && bun run build

FROM nginx:1.27-alpine
COPY deploy/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /site/build /usr/share/nginx/html
