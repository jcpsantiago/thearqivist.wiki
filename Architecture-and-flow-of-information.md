# General flow of data
1. Collect attributes about the slack team [db io]
2. Collect attributes about the confluence tenant [db io]
3. Run checks before core logic [includes external api calls]
* If a check fails -> Follow unhappy path for specific check
* If all checks are green -> Follow happy path

## Checks before happy path
We must check that every Slack request meets some criteria, in this order:

1. Is it a thread?
2. Is it a private channel?
3. Is The Arqivist a member of the channel?
4. Is the channel already in Confluence?
5. Happy path :)

This order is important, because these steps are dependent on each other.
In addition, the user will have to do different actions depending on which check failed (except `is it a thread?`, which should inform the user they can only save _message threads_ when using the "Save thread" action).

