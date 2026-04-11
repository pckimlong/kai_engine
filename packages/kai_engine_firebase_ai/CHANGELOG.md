# Changelog

## [0.2.0] - 2026-04-11

### Added
- Timestamp preservation logic when converting Content to CoreMessage
- Timestamp parsing from stored content with fallback handling
- Timestamp storage in extensions for future round-trip conversions

### Changed
- Improved code formatting (multi-line getters, factory methods, class declarations)
- Extracted contentJson variable for better readability
- Updated kai_engine dependency to ^0.2.0

## [0.1.1] - 2025-12-31

### Changed
- Complete README rewrite with comprehensive documentation
- Fixed `FirebaseAiToolSchema` usage examples with correct class extension pattern
- Fixed `ToolResult.success` examples to use correct two-parameter signature
- Added tool/function calling examples
- Added streaming response examples
- Added configuration options table

### Dependencies
- Updated kai_engine dependency to ^0.1.1

## [0.1.0] - 2025-08-16

### Added
- Initial release of Kai Engine Firebase AI Adapter
- FirebaseAIGenerationService implementation
- Integration with Kai Engine's GenerationServiceBase
- Support for streaming responses from Firebase AI
- Authentication and error handling

### Changed

### Fixed

### Deprecated

### Removed
