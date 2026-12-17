# Existing Vercel deployment handoff

The owner reports that this project is already deployed. The full deployment procedure is in [README.md](README.md#update-the-existing-vercel-deployment); use it as the source of truth.

## Before changing the deployment

- Obtain access to the current Vercel team/project and record its production URL, deployed commit, and production branch privately.
- Confirm which Git repository the existing project actually deploys. Copying files to `SkySaikat/google-ads-MCP` did not automatically reconnect Vercel.
- Preserve the working configuration and identify the last successful deployment.
- Confirm the developer's GitHub/Vercel access before switching a repository connection.

## Configure and verify

1. Use the [environment-variable reference](README.md#environment-variables), with the stable HTTPS production URL ending in `/api/mcp` as `MCP_RESOURCE_URL`.
2. Keep `GOOGLE_ADS_WRITE_CUSTOMER_IDS` empty in every environment. Google Ads must remain read-only; the reviewer's app role can still permit writing suggestions to the sheet.
3. Configure the new workbook ID and tab names. Use separate test data/workbooks when testing sheet writes in Preview.
4. Deploy the intended reviewed commit to the existing project. Redeploy after environment-variable changes.
5. Check build/runtime logs and confirm the domain serves the intended deployment. Resolve any Deployment Protection interception for the intended clients while retaining app authentication.
6. Follow the [AI connection instructions](README.md#connect-ai-clients) and [acceptance checks](README.md#verification-and-acceptance).

Do not create a replacement production project or rotate the existing `SESSION_SECRET` casually. A new endpoint or secret can require every client to reconnect. If a replacement deployment is agreed, follow the new-project contingency in the README and transfer configuration securely.

The endpoint is `<production-base-url>/api/mcp`; manual app sign-in is `<production-base-url>/login`. Google OAuth credentials belong on the server, not in the AI connector. Use the built-in app OAuth/DCR flow or an app bearer token supported by the client.

These instructions document the handoff; the current project/domain and live environment settings have not been verified or modified as part of this documentation update.
