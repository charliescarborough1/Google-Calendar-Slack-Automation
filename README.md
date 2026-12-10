# Calendar Order Alerts

A Google Apps Script that monitors store calendars for cake and pie orders, posts alerts to Slack, tracks confirmations and production stages, and escalates unconfirmed orders during store hours. It can also maintain a dashboard and Slack canvases. An optional Claude classifier categorizes other calendar entries.

## Setup

1. Create a Google Apps Script project and paste `code.js` into `Code.gs`.
2. Set the project time zone and add the Google Calendar API under **Services**.
3. In the `CAKE` configuration, replace the alert email and store calendar ID placeholders, and adjust store names, matching patterns, hours, and time zone. Share each calendar with the script's Google account with permission to edit events.
4. Create a Slack app, install it to your workspace, and grant the scopes listed in the script's setup comments. Add the bot token and channel IDs to Apps Script **Script Properties** using the names listed there. Optionally add `ANTHROPIC_API_KEY` to enable classification.
5. Run `previewCakes()` to check calendar matching, then `testSlack()` to check delivery. If using the classifier, run `testClaude()` and `previewClassifier()`.
6. Deploy as a web app and save its URL as `CAKE_WEBAPP_URL` in Script Properties. Run `setupCakeAlerts()` to create the tracking sheet and install triggers. The initial sync records existing calendar entries without posting them. Optionally run `setupCanvases()` and `boardUrl()` for the Slack canvases and embedded board.

The setup comments at the top of the script contain more details. Review the configuration and permissions before deploying. Web app confirmation links use per-order tokens; anyone with a link can use it. Calendar details may be sent to Slack and, when enabled, to the Claude API.

## Configuration and secrets

Keep real calendar IDs, email addresses, tokens, and deployment URLs out of your public repository. Store Slack and API credentials in Apps Script Properties, not in source code. Anyone with edit access to the Apps Script project can read its script properties.
