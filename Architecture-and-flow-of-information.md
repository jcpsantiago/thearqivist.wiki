# General flow of data
1. Collect attributes about the slack team [db io]
2. Collect attributes about the confluence tenant [db io]
3. Run checks before core logic [includes external api calls]
* If a check fails -> Follow unhappy path for specific check
* If all checks are green -> Follow happy path

## Checks before happy path
We must check that every Slack request meets some criteria, in this order:

1. Is it a thread?
* If no, and the user is requesting saving a thread, show a modal informing the user the action is only possible in message threads

2. Is it a private channel?
* The Arqivist can't save a private channel, without being in the channel first, so the user must be asked to invite the bot first. We should also _warn_ the user that they are potentially making a private channel public in Confluence/backup destination.

3. Is The Arqivist a member of the channel?
* The Arqivist must be a member to get access to the messages. We can add the bot via the API (won't work in private channels).

4. Is the channel already in Confluence?
* If the channel/thread is already in Confluence we should inform the user and ask if they want to overwrite/append etc

5. Happy path :)

This order is important, because some steps are dependent on each other.

