# DHARM BILL MAKER

Modern White & Royal Blue billing app for Dharm Collection. The invoice footer and WhatsApp message include Gujarati thank-you wording.

## Cloud builds
This repository includes GitHub Actions workflows:
- **Actions → Build Android APK → Run workflow**
- **Actions → Build Windows EXE → Run workflow**

When a workflow finishes, open its run and download the artifact from **Artifacts**.

## Important limitations
- Bills are stored locally in each installation/browser. Android and Windows do not sync with each other.
- WhatsApp sharing opens WhatsApp with a pre-filled Gujarati text summary. To send the actual invoice PDF, use Print / Save as PDF, then attach that PDF in WhatsApp.
- Android workflow currently creates a debug APK for testing. A signed release APK requires a signing key and GitHub Secrets.
