# Contributing to OpenWholesale

1. Read the README and the event repository's rules.
2. Choose or propose an issue, create a feature branch, and implement one focused change.
3. Test locally with synthetic data. Include screenshots or API test steps when relevant.
4. Submit a pull request with a description, issue reference, testing evidence, and any known limitations.

Suggested improvement areas:

- Input validation and authorization tests for all user roles.
- Stock reservation, low-stock alerts, and inventory history.
- Product filtering, accessibility, mobile layout, and search improvements.
- Order lifecycle, refund edge cases, and invoice consistency.
- Replace illustrative delivery tracking with authenticated API-backed tracking.
- Automated tests, CI, API documentation and error handling.
- Configurable store identity and contact details, safe payment test flows, localization.

Never commit `.env` files, real personal information, access tokens, private documents, or production database exports. Do not test with actual payments. Avoid destructive operations on shared services.

## Contributor Checklist

Before submitting a pull request, make sure you have completed the following:
- Followed the project's contribution guidelines.
- Created a separate branch for the changes.
- Tested the changes locally.
- Used only synthetic or sample data.
- Checked that no sensitive information or credentials are included.
- Added a clear description of the changes in the pull request.
