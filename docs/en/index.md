# **Server Administrator & Self-Hosting Manual**

Welcome to the official **Coneshare Admin Docs**. This handbook is written for **system administrators and DevOps engineers** deploying, securing, and operating self-hosted Coneshare instances.

!!! info "Audience & Scope"
    This site covers server infrastructure: Docker Compose deployment, `app.env` configuration, Nginx reverse proxies, Fail2ban hardening, OAuth integrations, backups, and version upgrades.  
    For product overview, live demos, and pricing, visit **[www.coneshare.com](https://www.coneshare.com/)**.

<div class="cs-card-grid">
  <a class="cs-card" href="quick-start/">
    <span class="cs-card-eyebrow">Deploy</span>
    <span class="cs-card-title">Quick Start &amp; Installation</span>
    <span class="cs-card-desc">System requirements, Docker Compose installation, initial <code>SITE_DOMAIN</code> setup, and superuser creation.</span>
  </a>
  <a class="cs-card" href="settings/">
    <span class="cs-card-eyebrow">Configure</span>
    <span class="cs-card-title">Settings &amp; Environment</span>
    <span class="cs-card-desc">Manage <code>app.env</code> variables, SMTP email, preview engines, quotas, and optional Remote MCP Server flags.</span>
  </a>
  <a class="cs-card" href="reverse-proxy/">
    <span class="cs-card-eyebrow">Security</span>
    <span class="cs-card-title">Nginx, Fail2ban &amp; Virus Scan</span>
    <span class="cs-card-desc">Configure HTTPS reverse proxying, automated scanner blocking, file-request embedding CSP, and ClamAV scanning.</span>
  </a>
  <a class="cs-card" href="upgrade/">
    <span class="cs-card-eyebrow">Operations</span>
    <span class="cs-card-title">Backups, Upgrades &amp; Logs</span>
    <span class="cs-card-desc">Safely back up storage volumes and Postgres, upgrade between releases, inspect logs, or view release notes.</span>
  </a>
</div>

## **Common Administrator Workflows**

- **Connect AI Assistants (MCP):** Configure OAuth client allowlists and reverse proxy headers in [Remote MCP Server](mcp-server.md).
- **Cloud Storage Import:** Set up OAuth credentials for [Google Drive](google-drive-integration-guide.md), [Dropbox](dropbox-integration-guide.md), or [Nextcloud](nextcloud-integration-guide.md).
- **Safe File Reception:** Follow [File Request Embedding](file-request-embedding.md) and [File Request Virus Scan](file-request-virus-scan.md) when accepting uploads from external parties.

## **Featured Operational Guide**

- [How to Receive Large Files Securely from Clients (Self-Hosted Guide)](https://www.coneshare.com/blog/how-to-receive-large-files-securely-from-clients-self-hosted-guide)  
  A practical guide for business and IT teams to receive large files securely with File Request links, including policy controls, expiration, auditability, automated notifications, and a live embedding page.
