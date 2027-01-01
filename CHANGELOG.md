# Changelog

## [java/v0.2.1](https://github.com/runapi-ai/qwen-2.1-sdk/releases/tag/java%2Fv0.2.1) - 2027-01-01

### Removed
- Remove the retired enable_safety_checker option from request parameter types and comments.
  Migration: Omit enable_safety_checker from requests; the API silently ignores it for existing callers.


## [java/v0.2.0](https://github.com/runapi-ai/qwen-2.1-sdk/releases/tag/java%2Fv0.2.0) - 2026-12-21

### Removed
- Remove the retired enable_safety_checker option from request parameter types and comments.
  Migration: Omit enable_safety_checker from requests; the API silently ignores it for existing callers.


## [js/v0.2.0](https://github.com/runapi-ai/qwen-2.1-sdk/releases/tag/js%2Fv0.2.0), [go/v0.2.0](https://github.com/runapi-ai/qwen-2.1-sdk/releases/tag/go%2Fv0.2.0) - 2026-12-17

### Removed
- Remove the retired enable_safety_checker option from request parameter types and comments.
  Migration: Omit enable_safety_checker from requests; the API silently ignores it for existing callers.


## [python/v0.4.0](https://github.com/runapi-ai/qwen-2.1-sdk/releases/tag/python%2Fv0.4.0) - 2026-11-30

### Breaking
- Require Python 3.10 or newer.
  Migration: Upgrade the Python runtime to 3.10 or newer before installing or upgrading this package.


## [python/v0.3.0](https://github.com/runapi-ai/qwen-2.1-sdk/releases/tag/python%2Fv0.3.0) - 2026-11-30

### Breaking
- Require Python 3.10 or newer.
  Migration: Upgrade the Python runtime to 3.10 or newer before installing or upgrading this package.


## [python/v0.2.0](https://github.com/runapi-ai/qwen-2.1-sdk/releases/tag/python%2Fv0.2.0) - 2026-11-04

### Breaking
- Require Python 3.10 or newer.
  Migration: Upgrade the Python runtime to 3.10 or newer before installing or upgrading this package.


## [js/v0.1.1](https://github.com/runapi-ai/qwen-2.1-sdk/releases/tag/js%2Fv0.1.1) - 2026-10-28

### Changed
- Update development test tooling to Vitest 3 with Vite 6.
- Update development test tooling to Vitest 4.1.11 with Vite 6.4.4.


## [js/v0.1.0](https://github.com/runapi-ai/qwen-2.1-sdk/releases/tag/js%2Fv0.1.0), [ruby/v0.1.0](https://github.com/runapi-ai/qwen-2.1-sdk/releases/tag/ruby%2Fv0.1.0), [go/v0.1.0](https://github.com/runapi-ai/qwen-2.1-sdk/releases/tag/go%2Fv0.1.0), [python/v0.1.0](https://github.com/runapi-ai/qwen-2.1-sdk/releases/tag/python%2Fv0.1.0) - 2026-10-22

### Added
- Add text-to-image and image editing with Qwen 2.1, including transparent backgrounds and mask-based local edits; the content safety toggle is available on text-to-image only.

## [java/v0.1.0](https://github.com/runapi-ai/qwen-2.1-sdk/releases/tag/java%2Fv0.1.0) - 2026-10-22

### Added
- Add text-to-image and image editing with Qwen 2.1, including transparent backgrounds and mask-based local edits; the content safety toggle is available on text-to-image only.
- Add seed(long) overloads for text-to-image and edit-image requests while retaining seed(int) compatibility.
