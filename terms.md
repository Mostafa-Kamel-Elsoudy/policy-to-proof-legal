# Provider-Specific Terms: Policy-to-Proof Scanner

Version 1.0, November 27, 2026.

When you obtain the app through the Atlassian Marketplace, the Atlassian Standard End User Agreement (https://www.atlassian.com/licensing/marketplace/end-user-agreement-v1) applies together with these Provider-Specific Terms. If they conflict, these Provider-Specific Terms apply first, as that agreement provides.

1. **Provider.** Mostafa Ahmed Mohamed Kamel, an individual. Support: mostafa.k.career@gmail.com.

2. **Product scope.** Read-only analysis of Jira Cloud workflow configuration for company-managed projects. Findings are informational. They are not an audit, a compliance certification or a security guarantee. "Confirmed" means an issue's recorded history followed the route.

3. **Licensing.** Licences, trials and renewals are managed by the Atlassian Marketplace and follow Atlassian's licensing rules. The app refuses to scan when the installation has no active licence or trial.

4. **Data.** The app stores nothing and calls no outside service. See the Privacy Policy. Atlassian Forge hosts the app.

5. **Support.** By email at mostafa.k.career@gmail.com during normal business hours (Cairo time). The vendor will respond within 24 hours to any support request that Atlassian identifies as critical, and within five business days to any other request from an end user or Atlassian. We name no other service level. A security incident is notified to Atlassian within 48 hours.

6. **Platform quotas and limits.** The app runs on Atlassian Forge and is subject to Atlassian's quotas and limits, which can affect how it works for you: (a) each scan must finish within the Forge function runtime limit (25 seconds per invocation); on very large projects a scan can fail or be cut short, and the app then reports an error or an incomplete result; (b) the app reads the history of at most 100 issues per scan and reports when that sample is truncated; (c) Forge limits invocations per user and per installation; (d) Jira Cloud API rate limits can delay or stop a scan; (e) Forge limits the size of a function response (about 5 MB); on very large projects the app shortens the list of findings and says so, while counts stay complete; (f) Atlassian can change these limits. Sources: https://developer.atlassian.com/platform/forge/limits-invocation/ , https://developer.atlassian.com/platform/forge/platform-quotas-and-limits/ , https://developer.atlassian.com/cloud/jira/platform/rate-limiting/ .

7. **Liability, governing law and other terms.** These are as set out in the Atlassian Standard End User Agreement; these Provider-Specific Terms add nothing to them.
