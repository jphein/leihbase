# Build on the native platform of the build machine, the build output is
# platform independent, so no emulation is needed for the slow build steps
# The base is pinned by digest (node 22.24.0 on Alpine 3.24) so a build is reproducible; bump it in its own commit.
FROM --platform=$BUILDPLATFORM node:22-alpine3.24@sha256:c61d3350ca158f233d0089b94230c2225bbad04cf25d7c7b9f7dd1a113ff8a75 AS build

ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
RUN corepack enable

ENV NODE_ENV=production

WORKDIR /app

COPY . .
RUN --mount=type=cache,id=pnpm,target=/pnpm/store pnpm install --frozen-lockfile
RUN pnpm --filter @leihbase/web run build

FROM node:22-alpine3.24@sha256:c61d3350ca158f233d0089b94230c2225bbad04cf25d7c7b9f7dd1a113ff8a75 AS prod

# Alpine security updates, and no package managers at runtime: the server is the built .output alone, and npm,
# corepack and yarn bundle their own dependency trees (tar, cross-spawn, ...) that only add CVEs to the image.
RUN apk upgrade --no-cache \
 && rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack /opt/yarn-* \
           /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack /usr/local/bin/yarn /usr/local/bin/yarnpkg

ENV NUXT_PORT=3000
ENV NITRO_PORT=3000
ENV NITRO_HOST=0.0.0.0
ENV NUXT_HOST=0.0.0.0

ENV NODE_ENV=production

WORKDIR /app

COPY --from=build /app/web/.output /app/.output
CMD node .output/server/index.mjs
