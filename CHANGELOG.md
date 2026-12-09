# Changelog

## [0.2.0](https://github.com/altertable-ai/altertable-lakehouse-php/compare/altertable/lakehouse-php-v0.1.0...altertable/lakehouse-php-v0.2.0) (2026-12-09)


### Features

* bootstrap lakehouse php sdk ([#2](https://github.com/altertable-ai/altertable-lakehouse-php/issues/2)) ([03f39a3](https://github.com/altertable-ai/altertable-lakehouse-php/commit/03f39a307215dfe28890e47cafb33de6c5800a00))


### Bug Fixes

* **api:** remove upsert content type option ([#4](https://github.com/altertable-ai/altertable-lakehouse-php/issues/4)) ([5de84e7](https://github.com/altertable-ai/altertable-lakehouse-php/commit/5de84e7fad8d95701a8a3487003c428c974dcdcd))
* synchronize issue and PR templates ([#7](https://github.com/altertable-ai/altertable-lakehouse-php/issues/7)) ([c88d380](https://github.com/altertable-ai/altertable-lakehouse-php/commit/c88d38064b2d0551a0731d34b2551d7a75768819))


### Miscellaneous Chores

* initial commit ([dbd056b](https://github.com/altertable-ai/altertable-lakehouse-php/commit/dbd056bd7d7914c6c479e45bdd3700d290d969ea))
* update client specs to v0.12.0 ([#5](https://github.com/altertable-ai/altertable-lakehouse-php/issues/5)) ([6ef04a5](https://github.com/altertable-ai/altertable-lakehouse-php/commit/6ef04a53552483de4ababf35cd1a48085deb0a46))

## 0.1.0 (2026-05-14)

- Initial PHP client library for the Altertable Lakehouse API
- Full endpoint coverage: `append`, `query`, `queryAll`, `getQuery`, `cancelQuery`, `upload`, `upsert`, `validate`
- Typed models with PHP 8.1 enums (`ComputeSize`, `UploadMode`)
- NDJSON streaming for `query` with row iterator
- Configurable auth support: direct credentials, pre-encoded tokens, and environment variable discovery
- Typed error hierarchy with retriable classification
- Configurable timeouts, retries with exponential backoff, and connection keep-alive via Guzzle
- Unit tests with mocked HTTP client
- Integration tests against `altertable-mock`
- CI pipeline with lint + unit + integration tests
