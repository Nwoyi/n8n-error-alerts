# How to stop n8n from sending the same error alert over and over

The usual n8n error setup is an Error Trigger followed by a Slack node. It works until something breaks that runs every minute. Then you get a message every minute, you mute the channel, and you miss the next real problem.

This guide builds an error workflow that sends one alert per problem and counts the repeats. You can build it yourself from the steps below or [download the finished workflow](../error-alerts-without-the-noise.json).

It uses built-in nodes only and needs an n8n version with data tables. I tested it on self-hosted n8n 2.49.9.

## The idea

1. Save every error to a table.
2. Give each error a fingerprint, so two failures with the same cause look the same.
3. Alert only if no earlier error with that fingerprint has alerted in the last 30 minutes.

## Step 1: create a table for errors

Create a data table called `rk_errors` with these text columns:

`fingerprint`, `workflow_id`, `workflow_name`, `node_name`, `category`, `message`, `execution_url`, `alert_status`

n8n adds `id` and `createdAt` by itself. Both matter later.

## Step 2: give each error a fingerprint

Comparing raw error messages doesn't work well, because they often contain something that changes every time:

```
Order 41 could not be saved
Order 42 could not be saved
```

Those are one problem. Replace the parts that change before comparing. In a Code node after the Error Trigger:

```js
const input = $input.first().json;
const execution = input.execution ?? {};
const error = execution.error ?? input.trigger?.error ?? {};
const message = String(error.message ?? 'Unknown error');

const shape = message.toLowerCase()
  .replace(/[0-9a-f]{8}-[0-9a-f-]{27,}/g, '#') // UUIDs
  .replace(/"[^"]*"|'[^']*'/g, '#')            // quoted values
  .replace(/\b[0-9a-f]{12,}\b/g, '#')          // long ids
  .replace(/\d+/g, '#');                       // numbers

const node = execution.lastNodeExecuted ?? 'Unknown node';

return [{ json: {
  fingerprint: [input.workflow?.id, node, shape].join('|'),
  message,
} }];
```

Note the `input.trigger?.error` part. When a trigger itself can't start, n8n sends the error there, and `execution.error` is empty. Workflows that only read `execution.error` end up alerting "undefined".

The downloadable version also hashes the fingerprint, hides obvious keys and tokens in the message, and adds a hint such as "reconnect the credential" for a 401.

## Step 3: save first, then decide

The natural order is to check the table, send the alert, then save the row. That breaks when ten executions fail in the same second: all ten check an empty table and all ten send an alert.

Turn it around:

1. Insert the row with `alert_status` set to `pending`.
2. Wait 2 seconds so that other failures from the same burst are saved too.
3. Read the rows with the same fingerprint.
4. Alert only if yours is the earliest.

The check in a Code node:

```js
const WINDOW_MINUTES = 30;
const me = $('Log the error').first().json;
const windowStart = Date.now() - WINDOW_MINUTES * 60000;

const alreadyAlerted = $input.all()
  .map((item) => item.json)
  .some((row) =>
    row.id < me.id &&
    ['pending', 'sent'].includes(row.alert_status) &&
    new Date(row.createdAt).getTime() >= windowStart);

return [{ json: { row_id: me.id, should_alert: !alreadyAlerted } }];
```

`Log the error` is the name of the node that inserted the row. In my test, ten failures at once gave ten saved rows and one alert.

## Step 4: send the alert and save what happened

Use an IF node on `should_alert`.

- **True:** post to your Slack or Discord webhook with an HTTP Request node. Set its **On Error** option to continue, then update the row to `sent` or `failed`.
- **False:** update the row to `repeat`.

Saving `failed` matters. The check above only looks for `pending` and `sent`, so if Slack was unreachable for the first alert, the next error tries again and the problem isn't lost.

## Step 5: turn it on

1. Publish the error workflow.
2. In each workflow you want watched, open **Settings > Error workflow** and pick it.

To test it, make a published workflow fail through its real trigger. n8n doesn't call the error workflow when you press **Execute workflow** in the editor, which makes a working setup look broken.

## What this doesn't catch

- A workflow that stops running without failing, for example because its schedule was switched off. There is no error, so there is no alert.
- A workflow that succeeds with wrong or empty data.
- n8n itself being down. Use an uptime monitor outside n8n for that.

Old rows also stay in the table until you delete them.

## Get the finished version

- [The free workflow](../error-alerts-without-the-noise.json), with the [setup steps](../README.md#setup)
- [The same files as a zip on Gumroad](https://philipnwoyi.gumroad.com/l/gecabc), free
- [n8n Reliability Kit, $29](https://philipnwoyi.gumroad.com/l/xodai), which adds safe retries, a queue for failed requests, webhook signature and duplicate checks, and a watchdog for the first gap in the list above

Independent guide. Not made or endorsed by n8n.
