# Softavis PHP CLI images

Docker images for local PHP development and disposable project commands.

## What's included

Each image contains:

- PHP CLI
- Composer
- Symfony CLI
- Laravel installer
- Git, curl, zip, and unzip

## Usage

```bash
docker run --rm --user "$(id -u):$(id -g)" softavis/php:8.4
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/app" -w /app softavis/php:8.4 composer create-project symfony/skeleton .
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/app" -w /app softavis/php:8.4 symfony new my-project
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/app" -w /app softavis/php:8.4 laravel new my-project
```

## Make targets

Equivalent Make targets are available:

```bash
make symfony ARGS="new my-project"
make composer ARGS="install"
make laravel ARGS="new my-project"
```

## Shell aliases

These aliases keep the current directory mounted so generated projects and
Composer files remain on the host:

```bash
alias php='docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/app" -w /app softavis/php:8.4 php'
alias composer='docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/app" -w /app softavis/php:8.4 composer'
alias symfony='docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/app" -w /app softavis/php:8.4 symfony'
alias laravel='docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/app" -w /app softavis/php:8.4 laravel'
```

## Available tags

Tags are published from the GitHub Actions matrix for PHP versions `7.3`
through `8.5`.

Each version tag is published as a multi-platform image with
`linux/amd64` and `linux/arm64` manifests.

Images are published as:

- `softavis/php:<php-version>`
- `softavis/php:<php-version>-<commit-sha>`
- `softavis/php:<major>.<minor>.<patch>` for PHP 8.2 through 8.5

The 7.3 through 8.1 tags are legacy builds. They do not include the
December 2026 upstream security releases.
