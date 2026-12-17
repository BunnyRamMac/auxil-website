# Auxil staging (Render free)
25-page static site + POST /api/enquiry. Build reassembles bundle/ (split base64 tar.gz, SHA-256 f1cb1b5d345b6b2a227618f3cb1247dc90ebfc169c59d0e195b6a25da1f775ed).
Env: ZOHO_SMTP_HOST=smtp.zoho.in, ZOHO_SMTP_USER=hr@auxilitsolutions.com, ZOHO_SMTP_PASS (Zoho app-specific password, Render env only), ENQUIRY_FROM/ENQUIRY_INTERNAL_TO=partnerships@auxilitsolutions.com, ADMIN_TOKEN.
Without SMTP pass: leads recorded ephemeral, API 503 email_not_configured, simulation labels remain.
