# Changelog

## 0.1.4

- Color `else:` and `finally:` keyword lines using the state of the first measured statement of their block; coverage.py never measures the keyword line itself.
- Add the `paintClauseLines` setting (on by default).

## 0.1.3

- Add an extension icon showing complete statements and coverage states.

## 0.1.2

- Fill blank lines at transitions between different coverage states with the previous statement's color.
- Keep comments, unmeasured code and file boundaries unpainted.
- Update Marketplace installation instructions and coverage screenshots.

## 0.1.1

- Fill blank lines between statements with matching coverage states.
- Add the `fillBlankLines` setting.
- Prepare standalone repository, documentation and CI packaging.
- Add VS Code screenshots, GitHub Releases and OIDC Marketplace publishing setup.

## 0.1.0

- Highlight complete Python logical statements from Cobertura XML.
- Display covered, uncovered and partial branch states.
- Reload reports automatically and hide stale or unsaved files.
- Add status bar percentage and show/hide commands.
