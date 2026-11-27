# Privacy Policy: Policy-to-Proof Scanner

Version 1.0, November 27, 2026.

**Who we are.** Mostafa Ahmed Mohamed Kamel, an individual vendor on the Atlassian Marketplace (vendor ID 619261311), based in Egypt. Privacy and support contact: mostafa.k.career@gmail.com.

**What the app is.** A Jira Cloud app built on Atlassian Forge that reads a project's workflow configuration and reports routes that can reach protected statuses without an approval control. It is read-only.

**Data the app reads (only when a Jira site admin runs a scan).**
- The project key and id; the project's workflow definitions (statuses, transitions, validators, conditions, post-functions); the site's status list.
- Issue history for up to 100 issues in the project. The app asks Jira for each issue's status field and its changelog. Jira's changelog response is not limited to status changes: per Jira's REST documentation it can also contain history entries for other fields (their old and new values, which can include text such as a summary or description change) and the user who made each change (account id and display data, subject to that user's privacy settings). The app receives that response in memory. Its code uses only the entry timestamps and the status changes (from-status and to-status ids). Everything else in the response is ignored and discarded when the scan ends.
- What leaves the app function: findings, counts and, for confirmed routes, issue keys. Author data, other-field values, summaries and descriptions are not copied into results, reports or exports.
- The Atlassian account id of the admin running the scan. Forge supplies it with the request. The app sends it only to Jira's permission check, as the app, to verify the project-admin permission. It is not stored, not logged and not shared. The app does not read the admin's name or email.
- Licence state supplied by Forge. The app sees no payment data.

**What the app stores.** Nothing. The app declares no storage, no external network access (no Forge egress or remotes) and no analytics. Scan results are held in the admin's browser. Reports the admin downloads (.md, .csv, .json) are created in the browser and saved by the admin; they contain issue keys, workflow and status names, and finding text.

**Where and how data is processed; roles.** The app's code runs on Atlassian's Forge platform. Atlassian hosts and executes the code and provides the infrastructure under the Forge terms and Forge Data Processing Addendum (https://developer.atlassian.com/platform/forge/developer-terms/). The vendor does not copy customer data to any system of its own, and the app has no storage and no external network access, so no customer data is stored by the app or the vendor in any country. During a scan data is held transiently in Forge's compute memory. Atlassian states that Forge aims to execute invocations from the same location as the host Atlassian product (https://developer.atlassian.com/platform/forge/data-residency/). Under the Atlassian Marketplace Partner Agreement the vendor, not Atlassian, is responsible for the app's own processing of end user data; this policy is that statement. Atlassian is responsible for its platform and hosting.

**Sharing.** The app shares nothing with anyone. Atlassian, as the hosting platform, is the only other party involved in the processing. No data is sold.

**Retention and deletion.** The app retains nothing. The app code contains no logging statements, so the app writes no application log lines of its own. Atlassian's developer console shows Forge app logs for 30 days (https://developer.atlassian.com/platform/forge/view-app-logs/); Atlassian's platform may record its own invocation errors, and the vendor does not control platform-side records. Uninstalling the app removes it from your site.

**Security.** Four read-only scopes (read:jira-work, read:user:jira, read:workflow:jira, read:status:jira); a project-administrator check on every scan; no known vulnerabilities in the shipped dependencies at release. Report vulnerabilities to mostafa.k.career@gmail.com.

**Your rights and requests.** The vendor holds no personal data about site users. Requests about data in Jira go to your site administrator or Atlassian. Requests to the vendor go to mostafa.k.career@gmail.com. Your organisation is the controller of its Jira data; the vendor does not process personal data on its own systems; Atlassian provides the processing platform.

**Changes.** Changes are posted at this URL with a new version date. For material changes, we will notify Atlassian and show the new version on the Marketplace listing before it applies to new installs.
