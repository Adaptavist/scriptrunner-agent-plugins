# Salesforce

Listener type WEBHOOK, 1 event type: "Generic Event". Salesforce delivers through an Outbound Message action fired from a record-triggered flow. Snapshot 2026-12-14 from the web application's setup dialog, whose Salesforce labels were checked against a Developer Edition org on 2026-12-14; the address list is from https://ip-ranges.salesforce.com/ip-ranges.json.

## Before you hand over

`event-listener get -e <env> <listenerId>` for `webhookUrl` and `setupUrl`; `connector get <connectorId>` for `baseUrl`, the org's My Domain, `https://<org>.my.salesforce.com`. `connectionRequired` is false.

## Deep links

Off `baseUrl`, with `.my.salesforce.com` replaced by `.lightning.force.com` and any trailing slash removed:

- Outbound messages: `<lightning>/lightning/setup/WorkflowOutboundMessaging/home`
- Flows: `<lightning>/lightning/setup/Flows/home`

Without a base URL: "Setup", "Process Automation", "Workflow Actions", "Outbound Messages", and "Setup", "Flows".

## Steps

Part one, the outbound message:

1. Open "Outbound Messages", "New Outbound Message".
2. Select the object whose records should fire the listener, "Next".
3. Name it. Paste the webhook URL into "Endpoint URL". Pick the "User to send as"; a field that user cannot read is left out of the message without an error.
4. Under the fields to send, add every field the script will read. Only these arrive.
5. "Save".

Part two, the flow that sends it:

6. Open "Flows", "New Flow", "Record-Triggered Flow".
7. Select the same object. Configure the trigger: created, updated, or created or updated. Once entry conditions are set, also choose when it runs for updated records; see below.
8. "Set Entry Conditions" is the filter; see below.
9. Under "Optimize the Flow for" choose "Actions and Related Records".
10. "+" under "Run Immediately". "Add to Flow" opens with a search box: type the outbound message's name and select it. Searching "Outbound" does not find it. Give the action a "Label".
11. "Save" with a label, then "Activate".

## Filter on the app side

Three layers, all worth using. The object, on both the message and the flow. The trigger, created against updated. The flow's entry conditions, which are the real filter: a record type, a status value, a field change. The dialog calls them optional; for an update flow Salesforce itself recommends defining them. Under "When to Run the Flow for Updated Records", "Only when a record is updated to meet the condition requirements" sends when a record starts matching; "Every time a record is updated and meets the condition requirements", the default, sends on every matching update. A flow that fires on every update of a busy object is the usual source of noise. In the script, check the object type and the same field against parameters; the payload is the outbound message's SOAP envelope parsed by the platform, and the fields you chose in step 4 arrive under `notifications.Notification.sObject`, keyed with an `sf:` prefix (`sf:Id`, `sf:Name`), with the object type in `sObject.$["xsi:type"]`. When one message carries several records, `Notification` is an array of them.

## Secure it

Outbound messages carry no secret and no signature, and a Salesforce listener receives the body only, so there is nothing to check in code; keep the webhook URL private and add nothing. Hardening is possible through a Generic listener, which receives `sourceIp`: a script behind one checks the sender against the ranges Salesforce publishes at https://ip-ranges.salesforce.com/ip-ranges.json. Flag that at the end of the handoff block and build it only when the user asks; see Hardening in `cli-workflow.md`. Salesforce retries an outbound message that is not acknowledged for up to 24 hours; the platform acknowledges on receipt, so a throwing script does not cause a resend.

## Known differences from the setup dialog

- The dialog's step 13 reads "Set Entry Conditions are optional." They are optional, and they are also the only vendor-side filter worth the name; the block should recommend one.
- The dialog does not mention "User to send as"; it is required and starts as the signed-in user.
- The dialog names no security measure; the one to use is the address list, which only a Generic listener can check.

## Verify before trusting

Every label in parts one and two against the org, since the Flow Builder UI is revised with each Salesforce release, and the Lightning host substitution for orgs on an unusual domain.
