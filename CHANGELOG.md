# Changelog

All notable changes to this extension are documented here. The format
is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.1.12] - 2026-11-29

### Added
- PHP 8.5 support. Magento 2.4.9 runs on PHP 8.5; the module was linted and its unit tests pass on PHP 8.5 with no deprecation notices.

### Fixed
- The attachment and attachment type edit forms no longer uses null as an array key when it reopens after a failed save, which PHP 8.5 deprecates.
- The sample data command no longer calls `imagedestroy()`, which has had no effect since PHP 8.0 and is deprecated in PHP 8.5.

## [1.1.11] - 2026-10-30

### Changed
- Released under the MIT License: this module is free and open-source software.

## [1.1.10] - 2026-10-07

### Changed
- Storefront greys follow the store palette: the Clear Search & Filters button has a white background, a #D4D4D4 border and #525252 text with a teal hover (on Luma it was #333333 text with a #CCCCCC border), and the file preview popup text, borders and backgrounds are #171717, #525252, #E5E5E5 and #FAFAFA (were #333333, #666666, #999999, #BDC3C7, #DDDDDD and #F9F9F9).
