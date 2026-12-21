# Salesforce

Authorized in a browser through OAuth 2.0 with an External Client App the user creates in Salesforce Setup; a Connected App works the same way. One method. Snapshot 2026-12-14 from the web application's setup dialog, whose Salesforce labels were checked against a Developer Edition org on 2026-12-14, and the connector's OAuth service.

## Before you hand over

`connector create --team <teamId> --app-id <id> --name <name> --api-connection-type-id <id> --listener-type-id <id>`, IDs from `app list`; the app has one of each. Then `authorizationUrl`. `connector get` reports `baseUrl`, the My Domain URL, once authorized, which separates a sandbox (`--<name>.sandbox.my.salesforce.com`) from production. Creating the app needs a Salesforce administrator; for a Connected App, one with "Customize Application" and "Manage Connected Apps".

## The dialog

"Configure Connector", steps "Add Salesforce Instance URL", "Create External Client App in Salesforce", "Enter App's Details", "Authorize". Inputs: the instance URL, "Consumer Key", "Consumer Secret". Read-only, with copy buttons: "Name" `ScriptRunnerConnect` and the "Callback URL". The create step's alerts: "If you already have a Connected App or External Client App, skip the steps below and click next." and "Creation of the app might take up to 10 minutes, please make sure to wait before proceeding."

## Steps

1. Open `authorizationUrl`, sign in. "Enter the Salesforce URL"; the dialog says "The Salesforce instance url must match the following format: https://<Your-instance-name>.my.salesforce.com". It first checks the URL answers ("Please enter a valid URL starting with \"https://\""), then the format ("Please enter a valid URL that match the following format: https://<Your-instance-name>.my.salesforce.com"); "Next" stays disabled after a refusal until the URL is edited. A sandbox's My Domain fits the pattern. "Next".
2. "Visit the Salesforce App Manager page. Lightning view requires third party cookies to be enabled." The dialog links the instance's Lightning setup at `/lightning/setup/NavigationMenus/home`; Salesforce's path is Setup, "Apps", "App Manager".
3. "Click New App in the top right corner of the page and select New External Client App." The dropdown offers "New Lightning App" and "New External Client App". Where App Manager and Salesforce Classic offer no "New Connected App", it is under Setup, "Apps", "External Client Apps", "Settings", section "Connected Apps". Its form uses the older labels: "Connected App Name", "Enable OAuth Settings", "Require Secret for Web Server Flow", "Require Secret for Refresh Token Flow" and "Save".
4. "Copy the name below into External Client App Name and leave API name as suggested." Fill in the required "Contact Email". If the org already has an app of that name, Salesforce refuses with "External client app with name ScriptRunnerConnect already exists"; reuse that app if its callback URL and scopes match steps 6 and 7, or give the new one another name.
5. "In API (Enable OAuth Settings) section check Enable OAuth."
6. "Copy the callback url below into the form." into "Callback URL".
7. "Add the following scopes in Selected OAuth Scopes section: Full access (full), Manage user data via APIs (api), Perform requests at any time (refresh_token, offline_access)." The connector asks for `refresh_token full api`. Without the refresh_token scope Salesforce returns no refresh token and the authorization fails at the callback.
8. "Under Security, select Require secret for Web Server Flow and Require secret for Refresh Token Flow." Both start unticked. Salesforce ticks and locks "Require Proof Key for Code Exchange (PKCE) extension for Supported Authorization Flows", "Enable Refresh Token Rotation" and "Limit Idle Refresh Token Time-to-Live (TTL) to 30 Days", each with "To change this required setting, contact Support."; the connector works with all three. Leave everything under "Flow Enablement" unticked. On the Connected App form, a save refused for another field clears both "Require Secret" ticks; check them on the saved app.
9. "Click Create." Wait; the dialog's alert about 10 minutes is Salesforce's own propagation delay, and authorizing before it has passed fails with an error naming an invalid client.
10. "Enter App's Details": "On the Settings tab, in OAuth Settings section click Consumer Key and Secret (on a Connected App: Manage Consumer Details in API (Enable OAuth Settings) section)." It opens in a new tab. "You're sometimes prompted to verify your identity before you can view the consumer key."; Salesforce sends a verification code by email. "Copy the Consumer key into the form below." and "Copy the Consumer secret into the form below.", into the dialog's "Consumer Key" and "Consumer Secret". "Next".
11. "Authorize": "To access information in Salesforce you need to authorize our app to be able to make requests on your behalf." A consent window opens on the instance; sign in as the user the integration should act as, "Allow".

## After the callback

The consent window is closed by the web application after 100 seconds and the run is reported as "Authorization cancelled."; start "Authorize" again if it does. When Salesforce answers in time, the dialog closes and the connector reads "Authorized". No further confirmation. Read `connector get` back for `authorized: true` and `baseUrl` naming the intended org.

## Fixed-key alternative through a Generic connector

None fixed. Salesforce's REST API takes bearer tokens only, and every way to one is an OAuth grant; the username-password flow that used to stand in for a fixed key is disabled on new orgs. For an integration that should act as an integration user rather than a person, the app's client credentials flow ("Enable Client Credentials Flow", under "Flow Enablement" on an External Client App and in "API (Enable OAuth Settings)" on a Connected App) with a run-as user (on an External Client App under "Policies", "OAuth Policies", "OAuth Flows and External Client App Enhancements", where "Enable Client Credentials Flow" has to be ticked again; on a Connected App under "Manage", "Edit Policies", "Client Credentials Flow"), and the OAuth recipe in `references/scripting.md` under "OAuth without a bespoke connector", is the route; the connector's own flow does not do it.

## Expiry and re-authorization

Re-authorize at `authorizationUrl`. The refresh token lives as long as the app's refresh token policy allows: on an External Client App under "Policies", "OAuth Policies", "App Authorization"; on a Connected App under "Manage", "Edit Policies". Either way Salesforce expires a refresh token that goes unused for 30 days. Once Salesforce refuses the refresh token, every call through the connector fails with "It appears that the authentication token has expired or been revoked by Salesforce, please re-authorize the Connector." and the connector needs re-authorizing. Refresh Token Rotation does not cause that; the connector saves the new refresh token on each refresh. Rotating the consumer secret means pasting the new one into the dialog and re-authorizing.

Re-authorizing against the same instance keeps the connector's Egress Firewall approval; another host or port withdraws it in every team until an admin approves it again, and in a team over its connections allowance nobody can.

## Known differences from the dialog

- Salesforce now labels the scope "Manage user data via APIs (api)"; older orgs showed "Access and manage your data (api)". Same scope.

## Verify before trusting

Verify: the 10-minute wait has passed before step 11; the refresh_token scope is selected; both require-secret options are ticked on the saved app; `baseUrl` afterwards names the org the user meant, since a sandbox and production look alike in the dialog.
