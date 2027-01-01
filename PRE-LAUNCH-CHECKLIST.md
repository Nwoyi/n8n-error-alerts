# Before you publish an n8n workflow

Copy this for each workflow.

## When it fails
- [ ] An error workflow is set
- [ ] You made it fail once and the alert arrived
- [ ] Someone specific reads that alert
- [ ] Nodes set to continue on error are followed by a check

## When it stops
- [ ] It leaves a heartbeat at the end
- [ ] The allowed silence is longer than the normal gap
- [ ] The workflow's time zone is right

## When it runs twice
- [ ] Running it twice on the same data does no harm
- [ ] Repeated webhooks are blocked
- [ ] Payments, emails and orders are not repeated after a timeout

## When the data is strange
- [ ] Tried with no items, one item and many items
- [ ] Tried with a missing field and with an empty one
- [ ] Tried with accents, emoji and very long text

## When the other service is slow
- [ ] Every request has a timeout
- [ ] Rate limits are respected
- [ ] Failed requests are saved somewhere

## Access
- [ ] Keys are in credentials, not in nodes or notes
- [ ] Webhooks check a signature or a login
- [ ] You know when each token expires

## Looking after it
- [ ] Nodes have names that say what they do
- [ ] A copy of the workflow is stored outside n8n
- [ ] Old executions are deleted automatically
- [ ] Someone else could find and fix it
