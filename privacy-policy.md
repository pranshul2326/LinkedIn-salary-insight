# Privacy Policy — LinkedIn Salary Insight

**Last updated:** November 2026

## Overview

LinkedIn Salary Insight ("the extension") is a Chrome browser extension that estimates salary ranges for LinkedIn job postings using the Google Gemini AI API. This policy explains what data the extension accesses and how it is used.

## Data We Collect

**We do not collect any personal data.**

The extension does not collect, store, transmit, or share any user data with the extension developer or any third party.

## Data the Extension Accesses

The extension reads the following data from your browser **only to provide the salary estimation feature**:

| Data | Purpose | Stored? |
|---|---|---|
| Job title, company, location, job description | Sent to Google Gemini API to generate a salary estimate | No — sent in real time, not stored |
| Gemini API key | Authenticates your requests to Google Gemini API | Yes — stored locally on your device only via `chrome.storage.local` |
| Your market preference (e.g., India) | Included in the salary estimation prompt | Yes — stored locally on your device only |
| Selected AI model | Used to call the correct Gemini endpoint | Yes — stored locally on your device only |

## Third-Party Services

This extension communicates with one external service:

**Google Gemini API** (`generativelanguage.googleapis.com`)
- Job details (title, company, location, description excerpt) are sent to Google's Gemini API to generate salary estimates.
- Google's use of this data is governed by [Google's Privacy Policy](https://policies.google.com/privacy) and the [Gemini API Terms of Service](https://ai.google.dev/terms).
- Your API key is sent directly to Google — it never passes through any server operated by the extension developer.

## Data Storage

All settings (API key, model, market preference) are stored **locally on your device** using Chrome's `storage.local` API. This data:
- Never leaves your device except when authenticating with Google's Gemini API
- Is not synced to Chrome Sync or any cloud service
- Can be cleared at any time by removing the extension

## LinkedIn Data

The extension reads job posting information that is already publicly visible on your LinkedIn page. It does not:
- Log in to LinkedIn on your behalf
- Access your LinkedIn profile, messages, or connections
- Store or transmit any LinkedIn data to the developer

## Permissions Used

| Permission | Reason |
|---|---|
| `storage` | Saves your API key and preferences locally |
| `host_permissions: linkedin.com` | Allows the extension to read job details from LinkedIn pages |
| `host_permissions: generativelanguage.googleapis.com` | Allows the extension's service worker to call the Gemini API |

## Children's Privacy

This extension is not directed at children under 13 and does not knowingly collect data from children.

## Changes to This Policy

If this policy changes materially, the version number in the Chrome Web Store listing will be updated. Continued use of the extension after changes constitutes acceptance.

## Contact

For questions about this privacy policy, open an issue on the GitHub repository or contact via the Chrome Web Store support link.
