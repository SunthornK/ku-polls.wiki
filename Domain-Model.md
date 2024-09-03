## Iteration 1 Domain Model
<img width="697" alt="image" src="https://github.com/user-attachments/assets/d8bde84f-b0a3-4bcd-b0ac-42fd97673626">
 
## Iteration 3 Domain Model

The domain model includes 4 key classes:Poll, Choice, Votes and User
- Choice represents each option in a poll.
- Vote records each user’s vote for a choice.
- User represents the individual casting the vote.
<img width="627" alt="image" src="https://github.com/user-attachments/assets/303e1794-8ab6-429a-8369-1db3312741e6">

```python
def votes(choice: Choice) -> int:
    """Return the total number of votes for a choice."""
    return Vote.objects.filter(question_choice=vote_choice).count()
```
