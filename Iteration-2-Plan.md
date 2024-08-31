
## Goal for the Iteration:
- Enhance functionality by adding end dates to polls, improving navigation, externalizing configuration data, and automating tests.

## Milestones:
1. **End Date Feature**: Implement `end_date` in the `Question` model and update data.
2. **Navigation Improvements**: Enhance user navigation with improved links and redirects.
3. **Configuration Management**: Externalize sensitive settings using `python-decouple`.
4. **Testing Automation**: Set up GitHub Actions for automated testing and integrate a test badge into README.md.

## Features to Implement and Major Work:
- **Update Model**: Add `end_date` to Question and implement `is_published` and `can_vote` methods.
- **Improve Navigation**: Implement redirections and navigation links.
- **Externalize Configuration**: Use `python-decouple` to manage settings.
- **Automate Tests**: Set up GitHub Actions and create tests for new features.

## Acceptance Criteria:
- **Functionality**:
  - Polls must correctly handle `end_date` and voting permissions.
  - Navigation improvements are implemented, including redirects and consistent links.
  - Configuration is externalized and managed properly.

- **Usability**:
  - Improved navigation enhances user experience.
  - Configuration management does not affect application usability.

- **Code Quality**:
  - Code follows Django best practices, is well-documented, and is tested.
