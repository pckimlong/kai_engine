# Changelog

## [0.2.0] - 2026-04-11

### Fixed
- remove nested changelog artifacts

### Changed
- format
- adjust spacing, add inline composer button and empty state support
- simplify timestamp formatting and fix error state handling
- bump version to 0.2.0 across all packages
- migrate KaiChatView to controller-based architecture with enhanced customization
- fix EdgeInsets notation in README table
- improve README with accurate API examples and architecture diagrams
- set all package versions to 0.1.0
- Merge branch 'main' into dev
- replace release-please with custom changelog and tagging workflows
- Merge pull request #20 from pckimlong/dev
- add pubspec_overrides.yaml for local dependency management

## [0.1.1] - 2025-12-31

### Changed
- Complete README rewrite with comprehensive documentation
- Fixed `KaiMessageBuilder` signature in examples (removed incorrect `isUser` parameter)
- Added custom message builder examples
- Added custom transient builder examples
- Added message filtering examples
- Added theming documentation with property table
- Added widget API documentation

### Dependencies
- Updated kai_engine dependency to ^0.1.1

## [0.1.0] - 2025-12-30

### Added
- Initial release of kai_engine_chat_ui
- KaiChatView widget for complete chat interface
- KaiMessageList for displaying messages
- KaiMessageBubble for individual message rendering
- KaiComposer for text input and send functionality
- KaiStreamingText for real-time streaming display
- KaiTypingIndicator for loading states
- KaiChatTheme for customizable theming
