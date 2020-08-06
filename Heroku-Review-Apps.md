Review Apps are no-longer automatically generated on new PRs due to the dependency on the QuoteGuard add-on to serve a static IP address.

If you need to create a review app for testing, follow these instructions:

1. Open Heroku and manually create a review app, deploying from your branch.
2. Open the review app, and in the Resources tab, attach the QuoteGuard Static IP add-on.
3. Open QuotaGuard, accept the terms and conditions, and then copy the two static IPs shown.
4. Open MongoDB, click Network Access, and whitelist the two static IP addresses.