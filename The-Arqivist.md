Welcome to The Arqivist's wiki!

# Some lore

Engineers don't like writing documentation, "you can always read the code" they told me.
I always found this an unacceptable answer, because the cognitive load of reading English (or any spoken language) is much lower than reasoning through code.
In any case, fellow engineers always answered my questions on Slack so I thought "why not turn their answers into documentation?".
If they don't write it, trick them into doing it anyways! And that's how The Arqivist started, a Slack bot to turn conversations into Confluence pages.

# Goals

Beyond creating ad-hoc documentation, the bot evolved from only working on [message threads](https://slack.com/help/articles/115000769927-Use-threads-to-organize-discussions-) to storing whole channels and beyond.

* Become a _complete_ backup solution for Slack messages (including one-time and continuous backup options)
* Backup files shared during conversations
* GPDR compliant and privacy focused
* Use Confluence pages as a "UI" for the backed up messages
* Provide users with multiple backup targets e.g. Google Drive, Dropbox, AWS S3/Glacier, FTP, etc
* First-class Slack interface, no need to switch between tools
* Monitor and report on the health of the active backups

# Workflow
Even though users interact with the bot via Slack, the distribution channel is the Atlassian Marketplace.

Users will install The Arqivist as a Confluence app first, then connect their Slack workspace and provide the required permissions (OAuth2) via a button in the "Get started" section of the app.

We can split actions by whether they are _ondemand_ or _continuous_.

## Ondemand
These actions happen when a user explicitly requests them.

### Create a Confluence page with contents of a message thread
Accessed via a [message shortcut](https://slack.com/help/articles/360004063011-Work-with-apps-in-Slack-using-shortcuts) ([slash commands](https://slack.com/help/articles/201259356-Slash-commands-in-Slack) are not usable from within message threads).

The bot calls the Slack API to retrieve all the messages in the thread, and creates a page in Confluence.

### Create a Confluence page with contents of a whole channel
Accessed via the `/arqive` slash command.

The bot calls the Slack API to retrieve all the messages in the channel, including all the messages in message threads.
The Confluence page will visually simulate the appearance of a thread.

![Screen Shot 2023-04-21 at 22 08 15](https://user-images.githubusercontent.com/789796/233725648-c16bbe8f-23c4-4188-a558-f576a2892bfe.png)

## Continuous

These actions repeat on a schedule.

### Create and update Confluence page with contents of a whole channel
Accessed via the `/arqive` slash command, when provided with a frequency e.g. `/arqive daily`.

Creates a new page in the Arqivist space, and adds new sub-pages according to the frequency requested.