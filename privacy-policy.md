# Privacy Policy

_Last updated: 2025-11-23_

This Privacy Policy describes how this repository (“n8n Automation Workflows”) and its featured automation system, LINFO (Local Information Notification Framework), handle information and data relevant to its operations. The repository is public and open-source.

## Data Collection & Usage

### LINFO (Earthquake Notification System)
LINFO is designed to monitor real-time earthquake data from the USGS Earthquake API, focusing on seismic events occurring in the Philippines.  
The system operates as follows:
- **Event Monitoring:** Collects publicly available earthquake data from USGS APIs.
- **Data Processing:** Filters, summarizes, and transforms earthquake reports using an AI chatbot model (OpenRouter).
- **Notifications:** Sends automated alerts and summaries to subscribed users (e.g., via Messenger).

### User Information
- **Subscription Data:** If you use LINFO in production, the workflow may require you to specify user identifiers (such as Messenger user IDs or handles) strictly for delivering notifications. No additional personal information is collected or tracked by default.
- **No Local Storage:** The workflows do **not** store, share, or transmit user data outside of the notification process.
- **Third-Party APIs:** Data sent via Messenger or through OpenRouter is subject to those services’ privacy policies and terms.

## Data Sharing & Disclosure

- This repository itself does **not** collect, store, or share personally identifiable information.
- All processed data is either publicly sourced from the USGS or non-identifiable notification metadata (e.g., event summaries).
- No data is shared with unauthorized third parties.

## Security

- Data handling follows standard n8n workflow security practices.
- No sensitive user credentials are exposed within published workflow files.

## Your Rights & Contact

- You remain in control of adding, removing, or updating subscriber identifiers in your self-hosted LINFO instance.
- For concerns, questions, or requests regarding privacy in these automation workflows, please open an issue in this repository or contact the maintainer.

## Changes to This Policy

This privacy policy may be updated as the repository and automation workflows evolve. Changes will be documented in this file.

---

_Repository Maintainer: [@kenthzy](https://github.com/kenthzy)_
