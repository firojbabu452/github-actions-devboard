# Multi-stage: build with Go, then run the static binary in a minimal image.
FROM golang:1.26.10-alpine AS builder

WORKDIR /app

# Download deps first for better layer caching.
COPY go.mod go.sum ./
RUN go mod download

# Build the binary.
COPY . .
RUN CGO_ENABLED=0 go build -o devboard-backend .

FROM gcr.io/distroless/static-debian13:nonroot

WORKDIR /app
COPY --from=builder /app/devboard-backend /app/devboard-backend

EXPOSE 8080
ENTRYPOINT ["/app/devboard-backend"]
