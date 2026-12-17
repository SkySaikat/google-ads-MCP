Hi [Developer name],

I'm handing over the Google Ads MCP project I created:
https://github.com/SkySaikat/google-ads-MCP

It's already deployed on Vercel. Please review the README first, take over the existing deployment, and confirm that Vercel is connected to this repository. I'll share the project details and required access privately.

The goal is for AI assistants to review our Google Ads accounts, compare performance with our budgets/finance context, and save useful findings and suggestions in a master Google Sheet. **The AI must not make any changes to Google Ads.**

Please handle the following:

1. Connect the additional approved Google Ads account(s), preserving access to the existing accounts and using read-only Google Ads permissions.
2. Create and organize the master Google Sheet: account names/IDs, budget targets, currency and budget periods, relevant finance notes, a Recommendations tab, and the MCP audit log. Define any additional reporting tabs we need.
3. Connect the MCP to that sheet and configure the Google credentials and environment variables in the existing Vercel project. The README explains a Google onboarding compatibility issue in the current code that needs review.
4. Connect the MCP to our required AI assistants, such as ChatGPT and Claude, and set up the appropriate app users.
5. Make the workflow read account data, analyze results, and write evidence-based suggestions to the sheet for review. Do not implement automatic Ads changes or treat a sheet entry as permission to change an account.
6. Test each added account, a dated performance report, and saving a sample recommendation with an audit entry. Confirm that Ads changes remain blocked.

The repository contains existing Ads mutation tools, but they are outside this scope and must stay disabled. Keep `GOOGLE_ADS_WRITE_CUSTOMER_IDS` empty. The README explains how the current MCP `write` role can be used for sheet suggestions while Ads access remains read-only, and what permission/tool improvements should be made.

Once finished, please send me the production MCP URL, master-sheet link, instructions for connecting and using the AI assistants, confirmation of the read-only Ads setup, and any outstanding work. Please keep credentials and real client/finance details out of the public repository and exchange them securely.

Thanks!
