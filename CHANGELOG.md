# Changelog

All notable changes to **Sheets Tab Manager** are documented in this file.

The same content is shown on the [Changelog page](https://ysskrishna.github.io/google-sheets-tab-manager/changelog.html) (GitHub Pages), loaded from this file in the default branch.

## Version 15 - 2026-12-05

### Added

- **Combine tabs into one** - select tabs and click **Combine** to stack their rows into a new tab. Your original tabs are not changed.
  - **Copy values now** copies the rows once into a tab named *Combined*. Columns are matched by header name and empty rows are skipped.
  - **Keep it live** creates a tab named *Combined (live)* with a formula, so new rows in the chosen tabs show up by themselves. Every tab needs the same columns. Tabs added later are not included; run Combine again to add them.
  - An optional **Source** column shows which tab each row came from.
  - Live combined tabs carry over each column's number format from the original tabs where those tabs agree.
- **Refresh** now resizes live combined tabs to fit their current data plus spare rows for new data.

## [1.0.0] - 2026-03-28

### Added

- Initial release of the add-on.
- **Bulk delete tabs** - multi-select and delete with confirmation
- **Bulk hide tabs** - hide selected tabs from the tab bar
- **Bulk unhide tabs** - unhide the selected hidden tabs from the tab bar
- **Bulk rename tabs** - rename one tab, or find/replace across several selected tab names
- **Bulk color tabs** - apply tab color to multiple tabs
- **Sort tabs** - reorder tabs A-Z or Z-A
- **Tab search/filter** - search bar to find tabs

[1.0.0]: https://github.com/ysskrishna/google-sheets-tab-manager
