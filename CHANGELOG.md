# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.4.0] - 2026-11-29

### Changed
- `NOT_FOUND` and `TEMPLATE_NOT_FOUND` map to JSON-RPC `-32602` (invalid
  params), no longer `-32002`. MCP 2026-07-28 moved its own "resource not
  found" there and says `-32002` must not be sent. A client that matched
  on `-32002` reads the error's `code` text (`NOT_FOUND`) instead.

### Fixed
- The README's table of JSON-RPC codes had three numbers the code never
  returned (access denied, rate limited, timeout). It lists them all now.

### Added
- A test that no error maps to a number the MCP specification keeps for
  itself (`-32020` to `-32099`, `-32002`, `-32042`).

## [1.3.0] - 2026-06-12

### Changed
- `mcp/sdk` is optional; 0.2.2 through 0.6 are supported.

## [1.2.3] - 2026-01-09

### Fixed
- Achieve 100% test coverage by excluding optional dependency guards
- Remove unreachable code branch in `toJsonRpcError()`

## [1.2.0] - 2025-01-09

### Added
- `McpError` fluent builder class with 15+ factory methods
  - `notFound()`, `accessDenied()`, `validation()`, `rateLimited()`, etc.
  - `withSuggestion()`, `withContext()`, `withDetail()` for adding metadata
  - `toArray()`, `toToolResult()`, `toJsonRpcError()` conversion methods
  - `retryAfter()` for rate limiting hints
- `ErrorBag` class for collecting multiple errors
  - `add()`, `addValidation()`, `merge()` for building error collections
  - `forField()`, `byCategory()` for filtering errors
  - `toToolResult()` for MCP responses
  - Implements `Countable` and `IteratorAggregate`
- `ErrorCode::getJsonRpcCode()` for JSON-RPC 2.0 error code mapping

### Changed
- Updated composer.json description to reflect new features

## [1.1.0] - 2025-01-08

### Added
- Additional domain-specific error codes
- `isRecoverable()` helper method
- `getHttpStatus()` for HTTP status code mapping

## [1.0.0] - 2025-01-07

### Added
- Initial release with `ErrorCode` constants
- Error categorization (access, resource, validation, operation, domain)
- Helper methods: `getCategory()`, `isValid()`, `getAllCodes()`
