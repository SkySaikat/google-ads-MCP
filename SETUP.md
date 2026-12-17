# Setup: Google Ads review and sheet recommendations

The complete, current setup instructions are in [README.md](README.md). Use that guide as the source of truth for this handoff.

**Scope: read Google Ads and save findings/suggestions to Google Sheets. Do not change Ads.**

Follow these steps in order:

1. [Collect platform access and the existing deployment details](README.md#access-and-deployment-details-to-collect).
2. [Set the required permission boundaries](README.md#required-permissions): Google Ads read-only access, Google Sheets Editor access, and an empty `GOOGLE_ADS_WRITE_CUSTOMER_IDS`.
3. [Clone and install the project](README.md#local-checkout).
4. [Configure Google OAuth and API access](README.md#google-connection). Read the current Google onboarding notes and the repository's legacy developer-token compatibility gap before creating new credentials.
5. [Create the master Google Sheet](README.md#create-the-master-google-sheet), including Budget, Recommendations, and audit tabs; define any additional finance/reporting tabs.
6. [Configure environment variables](README.md#environment-variables).
7. [Create MCP users and run locally](README.md#create-mcp-users-and-run-locally). A user saving sheet suggestions needs the current `write` role, but the Ads write allowlist must remain empty.
8. [Add the additional Google Ads account](README.md#add-another-google-ads-account).
9. [Update the existing Vercel project](README.md#update-the-existing-vercel-deployment) and [connect the AI clients](README.md#connect-ai-clients).
10. [Complete the acceptance checks](README.md#verification-and-acceptance).

`npm run setup:check` contacts Google services and may create the audit tab; it does not mutate Ads. Its empty Ads write-list warning is expected here. Its legacy API Center/developer-token advice has not yet been modernized; use the compatibility guidance in the README.

No real credentials or account details belong in this file. Share operational details privately. The owner can use [HANDOVER-MESSAGE.md](HANDOVER-MESSAGE.md) to brief the developer.
