
## Goal for the Iteration:
- Produce a  app that others can install, run, and test. This iteration includes enhancing functionality, reviewing code, automating tests, and preparing for a peer review and release.

## Milestones:
1. **Poll Display**: Display all published polls sorted by date, with a status indicator showing whether the poll is open or closed using a colored circle icon.
2. **Code Review and Cleanup**: Review code, improve documentation, externalize settings, and clean up code using flake8.
3. **Fixtures and Release**: Create data fixtures for polls, votes, and user data; tag the release as `v1.0.0-rc1` for peer review.

## Features to Implement and Major Work:
- **Poll Status Display**: Add functionality to show whether a poll is open or closed.
- **Fixtures for Data**: Create fixture files for Question, Choice, Vote, and auth.user data, and ensure they can be loaded during installation.
- **Code Cleanup**: Review code and templates, use flake8 for cleanups, and improve the `README.md` and `Installation.md` files.

## Acceptance Criteria:
- **Functionality**:
  - Polls are listed in order of their publication date, with a status indicator.
  - GitHub Actions automatically run tests and show results via a status badge.
  - Data fixtures are available for easy setup of poll, vote, and user data.
- **Usability**:
  - The installation process is easy to follow with clear documentation.
  - Users receive immediate feedback after voting via confirmation messages.

- **Code Quality**:
  - The code is clean, follows Django best practices, and passes all checks.
  - GitHub Actions are correctly set up and display test results.
