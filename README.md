# Error alerts without the noise, for n8n

One broken n8n workflow should not send you 200 messages. This free error workflow sends an alert for the first error, then counts the same error for 30 minutes.

![Cover of the free workflow](https://public-files.gumroad.com/6r6rddym5y5iwgcs5ir7fym7294l)

Each alert names the workflow, the node, the type of error and what to check first. It is formatted for Slack, Discord or Telegram. Any other address gets JSON.

Needs n8n 2.x. Tested on self-hosted n8n 2.49.9 with SQLite, using a test server in place of Slack, Discord and Telegram. Not tested on n8n Cloud. Built-in nodes only.

## Setup

1. Download [`error-alerts-without-the-noise.json`](error-alerts-without-the-noise.json).
2. In n8n, create a workflow, open the **...** menu, choose **Import from file** and pick it.
3. Run **Run once: create the table**.
4. Open **Settings** and paste a Slack or Discord webhook address. Telegram: `https://api.telegram.org/bot<TOKEN>/sendMessage?chat_id=<CHAT_ID>`.
5. Publish it.
6. In each workflow you want watched: **Settings > Error workflow** > pick this one.

n8n calls error workflows only for published runs, so a manual test will not send an alert.

## How it works

1. The failed workflow sends its error here.
2. A Code node works out the type of error and makes a fingerprint from the workflow, the node and the message. Ids, numbers and quoted values are ignored, so "order 41 failed" and "order 42 failed" count as the same problem.
3. The error is saved in an n8n data table called `rk_errors`.
4. The first one sends an alert. The rest are counted. If the alert could not be delivered, the next error tries again.

Want to build it yourself? Read [How to stop n8n from sending the same error alert over and over](guides/stop-repeated-n8n-error-alerts.md).

## Good to know

- Change `WINDOW_MINUTES` in **Describe the error** for a shorter or longer window.
- Obvious keys and tokens are hidden in logs and alerts, but an unusual format can slip through.
- Rows in `rk_errors` are not deleted automatically.

[`PRE-LAUNCH-CHECKLIST.md`](PRE-LAUNCH-CHECKLIST.md) is a list to go through before you publish any workflow.

## Get updates, or the full kit

- [Free download on Gumroad](https://philipnwoyi.gumroad.com/l/gecabc): the same files as a zip.
- [n8n Reliability Kit, $29](https://philipnwoyi.gumroad.com/l/xodai): adds retries that don't repeat a POST that may already have gone through, a queue for failed requests, signature and duplicate checks for webhooks, and a watchdog for workflows that quietly stop.

Found a bug? Open an issue.

Free to use and change in your own and your clients' n8n. Please don't resell it as a product or template pack.

Independent product. Not made or endorsed by n8n.
