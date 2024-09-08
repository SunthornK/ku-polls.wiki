# KU Polls Requirements

## Functional Requirements
   1. Poll or survey questions have multiple choices where the respondent selects one option.
   2. Each poll question can have its own specific start and end date (the polling period). 
   3. Authenticated users can submit a response to any poll question during the polling period
   4. Users can revisit a poll page to view and change their response within the polling period.
   5. No responses or changes to responses are allowed after a poll's end date.
   6. Poll questions are not visible before the start date of the poll.
   7. Anyone can view the results of a poll question at any time after the starting date, but only authorized users can vote for a poll.
   8. Voting may be restricted to people with a KU login.
   9. The application will be portable with a simple installation procedure.
  10. Redirect users to the polls index page with an error message if they try to vote outside the allowed period.
  11. Each users cannot vote more than once per poll.
  12. After submitting a vote, a confirmation message is displayed on the results page, indicating the vote has been recorded.
  13. Use Django Messages Middleware to display user feedback, such as confirmation of vote submission and error messages.


## Nonfunctional Requirements
   1. Written in Python
   2. Uses the Django web framework
   3. Portable. Can be installed and run on Windows, Linux, or MacOS.