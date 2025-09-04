FROM --platform=linux/amd64 golang:1.24.2-alpine3.21 AS builder

# Install CA certificates without cache to keep the image size minimal
RUN apk add --no-cache ca-certificates

WORKDIR /app

# Copy go.mod and go.sum into the working directory.
COPY . .

RUN go mod download