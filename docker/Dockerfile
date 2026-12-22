ARG BASE_REGISTRY=docker.io
FROM ${BASE_REGISTRY}/library/golang:1.24-alpine AS builder

WORKDIR /src
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

COPY . .
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -tags timetzdata -trimpath -ldflags="-s -w" -o /out/app .

FROM ${BASE_REGISTRY}/library/alpine:3.20
RUN addgroup -S -g 10001 app && adduser -S -u 10001 -G app app
COPY --from=builder /out/app /usr/local/bin/app
USER 10001:10001
EXPOSE 8080
ENTRYPOINT ["/usr/local/bin/app"]
