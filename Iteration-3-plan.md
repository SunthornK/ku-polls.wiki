
## Goal for the Iteration:
- Implement user authentication, manage voting permissions, and enhance the UI for a consistent experience across all pages.

## Milestones:
1. **Authentication**: Implement login/logout functionality and require users to authenticate before voting.
2. **Voting Management**: Ensure users can vote only once per poll, with the option to change their vote during the voting period.
3. **UI Improvements**: Create a base template for consistent headers/footers across pages, and display a confirmation message after voting.
4. **Logging Events**: Log important events like login, logout, failed login attempts, and vote submissions.
5. **Unauthenticated**: Bring unauthenticated visitors to “Login” or "Register" when they attempt to vote.

## Features to Implement and Major Work:
- **User Authentication**: Use Django’s built-in authentication to manage login and logout functionality.
- **One Vote Per User**: Ensure each user can only vote once per poll, and can change their vote during the voting period.
- **Show Previous Vote**: Display the user's previous vote when they revisit a poll.
- **UI Consistency**: Create a base template for consistent navigation links across all pages.
- 

## Acceptance Criteria:
- **Functionality**:
  - Users must authenticate to vote and can change their vote during the voting period.
  - A confirmation message is displayed after submitting a vote.
  - Login/logout links appear on all pages.
  - Important events (login, logout, vote submission) are logged with relevant details.

- **Usability**:
  - Navigation is consistent.
  - Users receive immediate feedback after voting via confirmation messages.

- **Code Quality**:
  - Code follows Django best practices, is well-documented, and is tested.
  - The implementation of the logging system correctly captures required events.
