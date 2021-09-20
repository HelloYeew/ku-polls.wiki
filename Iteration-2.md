# Goal

1. A poll has a puclication date and end date and the end date is the lasy date when voting is permitted.
2. The page has better UI navigation
3. The poll results and poll detail have better formatting.

# Features

1. Question class has an end date that is the last date when voting is allowed.
2. Question class has a method that the views need:
   * `is_published` returns True if current date is on or after question’s publication date
   * `can_vote` returns True if voting is currently allowed for this question
3. If the user tries to access the question detail for the poll that is not published or already closed, redirect to the polls index with the error message.

# Acceptance Criteria

1. All feratures has been implemented and perform as described.
2. The polls cannot vote when the poll is not open or already close.
3. User who tried to access the polls that is not open or already closed are redirect to the index page with the error message.
4. The index page has a button to vote and a button to see the results.
5. A poll that is not publish are not appear on the index page.
6. A poll that is already closed are show in the index page but disable the vote button.
7. In the question detail and polls result page has a buutton to go back to the index page.