# Redis

[![Doc](https://pkg.go.dev/badge/github.com/gradii/redis)](https://pkg.go.dev/github.com/gradii/redis)
[![Go](https://img.shields.io/github/go-mod/go-version/gradii/redis)](https://go.dev/)
[![Release](https://img.shields.io/github/release/gradii/redis.svg)](https://github.com/gradii/redis/releases)
[![Test](https://github.com/gradii/redis/actions/workflows/test.yml/badge.svg)](https://github.com/gradii/redis/actions)
[![Report Card](https://goreportcard.com/badge/github.com/gradii/redis)](https://goreportcard.com/report/github.com/gradii/redis)
[![Codecov](https://codecov.io/gh/gradii/redis/branch/main/graph/badge.svg)](https://codecov.io/gh/gradii/redis)
![License](https://img.shields.io/github/license/gradii/redis)

Redis driver for `facades.Cache()`, `facades.Queue()` and `facades.Session()` of `github.com/gradii/framework`, a fork of
[goravel/redis](https://github.com/goravel/redis) published as `github.com/gradii/redis`.

## Install

Run the command below in your project to install the package automatically:

```
./artisan package:install github.com/gradii/redis
```

Or check [the setup file](./setup/setup.go) to install the package manually.

## Testing

Run command below to run test:

```
go test ./...
```
