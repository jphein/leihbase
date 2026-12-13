# PocketBase is built from source at a pinned release commit, with a current Go toolchain and golang.org/x modules,
# instead of downloading the release zip: the release binaries carry the Go stdlib and x/net of the day they were
# built, and image scanners flag those. Bump PB_VERSION + PB_COMMIT (and the digests) together in one commit.
FROM golang:1.26-alpine@sha256:d8fb4fff81351d1107e8cf6e1e542e556dcb78bb55e70631c65813e4a4e685dd AS pbbuild

ARG PB_VERSION=0.39.11
ARG PB_COMMIT=5d217ddb50cb144d80a5d0b0bdf11b52b2c3e457
# Set automatically by BuildKit, e.g. amd64 or arm64
ARG TARGETARCH

RUN apk add --no-cache git
RUN git clone --quiet --filter=blob:none https://github.com/pocketbase/pocketbase.git /src \
 && git -C /src -c advice.detachedHead=false checkout --quiet "$PB_COMMIT" \
 && test "$(git -C /src rev-parse HEAD)" = "$PB_COMMIT"
WORKDIR /src
# golang.org/x/net at v0.39.11 is v0.58.0; v0.62.0 carries the later security fixes
RUN go get golang.org/x/net@v0.62.0 && go mod tidy
RUN CGO_ENABLED=0 GOOS=linux GOARCH=$TARGETARCH go build -trimpath \
      -ldflags "-s -w -X github.com/pocketbase/pocketbase.Version=${PB_VERSION}" \
      -o /pb/pocketbase ./examples/base \
 && /pb/pocketbase --version

FROM alpine:3.24@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf AS base

RUN apk upgrade --no-cache \
 && apk add --no-cache ca-certificates

COPY --from=pbbuild /pb/pocketbase /pb/pocketbase

FROM base AS prod
ARG PORT="8090"
ENV PORT=${PORT}
# copy migrations
COPY ./pocketbase/pb_migrations /pb/pb_migrations
# copy hooks
COPY ./pocketbase/pb_hooks /pb/pb_hooks
# start pocketbase
CMD /pb/pocketbase serve --http=0.0.0.0:${PORT}

FROM base AS test
ARG PORT="8090"
ENV PORT=${PORT}
# start pocketbase
CMD /pb/pocketbase migrate up; \
  /pb/pocketbase superuser upsert test@example.com 1234567890; \
  /pb/pocketbase serve --http=0.0.0.0:${PORT}
