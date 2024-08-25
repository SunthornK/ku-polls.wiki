# Iteration 1 Plan

## Goal for the Iteration:
To implement the basic functionality of the polling application as outlined in the Django tutorial. 
This includes:
- Displaying a list of poll questions.
- Allowing users to vote on poll questions.
- Showing the total number of votes for each choice.
- Ensuring polls are only visible after their publication date.
- Using the Django admin interface to manage poll questions and choices.

## Milestones:
1. **Basic Polls Display**: The application shows a list of poll questions on the homepage.
2. **Voting Functionality**: Users can vote on poll questions, and votes are recorded.
3. **Results Display**: The application displays the total votes for each choice.
4. **Admin Interface Setup**: The admin interface is functional for managing poll questions and choices.

## Features to Implement and Major Work:
- **Poll Question Listing**: Create views and templates to list poll questions.
- **Voting Mechanism**: Implement forms and views for user voting.
- **Results Page**: Develop functionality to display voting results.
- **Publication Date Check**: Ensure polls are visible only after their publication date.
- **Admin Management**: Set up Django admin for poll management.

## Acceptance Criteria:
- **Functionality**:
  - The homepage lists all published poll questions.
  - Users can vote on each poll, and votes are recorded accurately.
  - The results page shows the total votes for each choice.
  - Polls are hidden before their publication date.

- **Usability**:
  - The interface is user-friendly and facilitates easy voting and result viewing.
  - The admin interface is intuitive for managing poll questions and choices.

- **Code Quality**:
  - Code is organized, follows Django best practices, and includes proper documentation.
