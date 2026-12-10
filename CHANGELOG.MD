# Release notes for Craft DeepL plugin

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/) and this project adheres to [Semantic Versioning](http://semver.org/).

## Unreleased
### Fixed
- The entry and asset sidebars no longer crash with a `TypeError` (`Sites::getSiteByHandle(null)`) when the edit URL has no `site` query parameter. The selected site now comes from the element being edited.

## 5.1.3 - 2026-11-10 [CRITICAL]
### Security
- Fixed a missing authorization check in the translation controller actions.
- Translation controller actions now require a valid CSRF token.

## 5.1.2 - 2026-09-14
### Added
- Fields with script tags would sometimes break the translation. Now those fields are skipped.

## 5.1.1 - 2026-06-11
### Added
- `ModifyTranslateOptionsEvent` exposes `$sourceSite` and `$targetSite` (Craft `Site` models) so listeners can apply per-site rules. Set by the CP translation controllers via the new `ApiService::setSiteContext()` method.

## 5.1.0 - 2026-06-08
### Added
- New `ApiService::EVENT_BEFORE_TRANSLATE` event lets projects mutate the DeepL request options on a per-translation basis. Listeners receive a `ModifyTranslateOptionsEvent` and can inject [custom instructions](https://developers.deepl.com/docs/best-practices/custom-instructions), `context`, `formality`, `style_id` or any other [`TranslateTextOptions`](https://github.com/DeepLcom/deepl-php/blob/main/src/TranslateTextOptions.php) value. See README for an example.

### Changed
- Bumped `deeplcom/deepl-php` minimum to `^v1.18.0` (adds `custom_instructions` support).

## 5.0.8 - 2026-04-09
### Fixed
- Added batch translations to prevent crashing when translating pages with lots of blocks.


## 5.0.7 - 2026-03-30
### Fixed
- Better handling of different English variants 

## 5.0.6 - 2026-03-30
### Fixed
- More robust check for &


## 5.0.5 - 2026-03-30
### Fixed
- Fixed a regression where accents weren't encode for HTML

## 5.0.4 - 2026-03-26
### Fixed
- Fixed an error that happened with strings containing ampersands. ([#29](https://github.com/statikbe/craft-deepl/issues/29))

## 5.0.3 - 2025-06-11
### Fixed
- Fixed some minor styling issues in the latest Craft version ([#25](https://github.com/statikbe/craft-deepl/issues/25))

## 5.0.2 - 2025-01-30
### Fixed
- Hyper: use source element instead of target

## 5.0.1 - 2024-12-21
### Fixed
- Added install migration for Glosssaries

### Added
- Added support for table fields

## 5.0.0 - 2024-10-25
### Added
- Stable release for Craft 5
- Added support for DeepL Glossaries
- Added copy function

## 5.0.0-alpha.5 - 2024-07-30
### Fixed
- Fixed error on null values with Position field.

## 5.0.0-alpha.4 - 2024-05-30
### Fixed
- Fixed error on entry types that don't belong to a section

## 5.0.0-alpha.3 - 2024-02-05
### Fixed
- Only render templates when there are multiple sites

## 5.0.0-alpha.2
### Added
- Translate the Title of a Matrix Block

## 5.0.0-alpha.1
### Added
- Support for Craft 5.0.0-alpha

## 1.2.0 - 2024-02-05
### Fixed
- Only render templates when there are multiple sites

## 1.1.0 - 2024-01-02
### Added
- Assets can now be translated ([#6](https://github.com/statikbe/craft-deepl/issues/6))
- Translation of slugs can now be turned off in settings ([#5](https://github.com/statikbe/craft-deepl/issues/5))

## 1.0.0 - 2023-01-04
### Added
- Initial release! 🎉 
