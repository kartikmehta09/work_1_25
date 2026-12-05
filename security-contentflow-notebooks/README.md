# Security ContentFlow Notebooks

Local teaching notebooks for security content-processing triage: collect security information, extract evidence, classify into buckets with an LLM-ready step, route by severity/confidence, and create incident reports.

Notebooks:
- 01-security-phishing-triage-contentflow.ipynb
- 02-security-identity-theft-kyc-triage-contentflow.ipynb
- 03-security-scam-message-link-triage-contentflow.ipynb
- 04-security-intrusion-evidence-report-contentflow.ipynb
- 05-security-data-leak-compliance-triage-contentflow.ipynb

Safety and runtime notes:
- These are Muse-created local teaching notebooks, not Azure/contentflow repository files.
- Local cells run without Azure.
- HTTP/API, Service Bus, and Azure LLM calls are included as code paths but disabled by default.
- Use managed identity/RBAC and private networking for real security content; do not put credentials in notebooks.
