# Awesome-Marketing-CRM

# Top Marketing CRM Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Marketing Automation, Lead Nurturing & Self-Hosted CRM Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Marketing CRM**. These tools help marketing and sales teams capture leads, automate multi-channel campaigns, score engagement, and nurture contacts toward conversion—connecting marketing activity to revenue outcomes.

**Examples** include HubSpot CRM, Salesforce Marketing Cloud, ActiveCampaign, Keap, Zoho CRM, Pipedrive, Klaviyo, Freshmarketer, Brevo, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine and active open-source presence**, led by **Mautic**—the most mature open-source marketing automation platform with **8,700+ GitHub stars**, visual campaign builder, behavioral triggers, smart segmentation, and native CRM integrations . **Frappe CRM** (4,100+ stars) provides a modern, agent-first CRM with MCP support . **Twenty** (45,000+ stars) is the open-source Salesforce alternative with custom objects, workflows, and full GraphQL/REST APIs . **EspoCRM** (3,100+ stars) and **Krayin CRM** (8,800+ stars) offer PHP/Laravel-based CRM foundations . The gap versus SaaS is **managed deliverability infrastructure and pre-built marketing content**—ActiveCampaign and Klaviyo bundle email sending with deliverability optimization, while open-source tools require you to connect your own SMTP infrastructure .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[HubSpot CRM](https://www.hubspot.com/)**  
  **All-in-one CRM and marketing platform**—contacts, deals, email marketing, automation, and reporting. Free tier available; paid tiers scale by contacts and features. The benchmark for SMB and mid-market CRM.

- **[Salesforce Marketing Cloud](https://www.salesforce.com/)**  
  **Enterprise marketing automation**—email, mobile, social, and advertising on one platform. Deep integration with Salesforce CRM and Commerce Cloud. Quote-based enterprise pricing.

- **[ActiveCampaign](https://www.activecampaign.com/)**  
  **Marketing automation and email marketing**—behavioral triggers, segmentation, and CRM integration. Positioned for SMBs and mid-market businesses wanting automation without enterprise complexity.

- **[Keap](https://www.keap.com/)**  
  **CRM and marketing automation for small businesses**—email campaigns, automation, and sales pipeline management. Positioned for service-based SMBs.

- **[Zoho CRM](https://www.zoho.com/crm/)**  
  **CRM with marketing automation**—leads, contacts, deals, email, and workflow automation. Integrated with Zoho's broader business suite.

- **[Pipedrive](https://www.pipedrive.com/)**  
  **Sales-focused CRM**—pipeline management, email integration, and automation. Positioned for sales teams wanting simplicity over marketing breadth.

- **[Klaviyo](https://www.klaviyo.com/)**  
  **Marketing automation for ecommerce**—email, SMS, and segmentation tied to Shopify and ecommerce data. Positioned for DTC brands.

- **[Freshmarketer (Freshworks)](https://www.freshworks.com/)**  
  **Marketing automation within Freshworks CRM**—email campaigns, automation, and lead management. Integrated with Freshsales and Freshdesk.

- **[Brevo (formerly Sendinblue)](https://www.brevo.com/)**  
  **Email marketing and CRM platform**—campaigns, automation, SMS, and transactional email. Positioned for SMBs wanting email and CRM in one.

## Open-Source GitHub Projects

- **[Mautic](https://github.com/mautic/mautic)**  
  **The most mature open-source marketing automation platform**—PHP/Symfony, **8,700 GitHub stars**, 9,000+ active community members, ~1,300–1,500 monthly downloads . **Core capabilities**: **visual campaign builder** with drag-and-drop nodes, triggers, and conditions; **behavioral triggers** based on page visits, email opens, form submissions, or API calls; **smart segmentation** with real-time database queries that automatically move contacts; **dynamic content blocks** personalizing headlines by contact properties; **progressive profiling** forms that adapt based on existing data . **Multi-channel**: email, SMS, social media, and web notifications from one dashboard . **CRM integrations**: native HubSpot, Salesforce, Zoho CRM, and Microsoft Dynamics . **Data ownership**: self-hosted keeps contacts, campaigns, and analytics on your infrastructure; **no per-seat pricing**—scale from 100 to 100,000 contacts without license fees . **GDPR compliance**: consent management, data reports, erasure requests, data retention policies, and audit logs . **Best for**: marketing teams wanting enterprise-level automation with full data ownership and no per-seat pricing.

- **[Frappe CRM](https://github.com/frappe/crm)**  
  **Fully featured open-source CRM**—**4,123 GitHub stars**, AGPL-3.0, JavaScript/Vue . **Agent-first**: MCP support, agentic CRM capabilities, and skill integrations . **Features**: leads, contacts, pipelines, account workflows, and sales management . Part of the Frappe/ERPNext ecosystem with shared infrastructure . **Best for**: teams already in the Frappe ecosystem wanting a modern, agent-ready CRM with marketing and sales modules.

- **[Twenty](https://github.com/twentyhq/twenty)**  
  **Open-source Salesforce alternative**—**45,000+ GitHub stars**, AGPL-3.0, TypeScript/NestJS/React . **Modern UI**: Notion-like interface with Airtable-style tables and Kanban pipelines . **Custom objects and fields** with no SQL migrations—model "Properties," "Legal Cases," or any domain object in the Data Model UI . **Workflow automation** with triggers and actions . **Full RBAC** and **GraphQL + REST API** where every object you create is instantly available . **Native MCP server** on Twenty Cloud for direct agent integration . **Self-hosted**: no per-seat license—flat compute cost regardless of team size . **Limitations**: reporting and forecasting are basic compared to Salesforce; workflow engine handles standard automation but not Salesforce Flow-level complexity . **Best for**: technical teams wanting a modern CRM they can extend as code, with full data ownership and no per-seat fees.

- **[EspoCRM](https://github.com/espocrm/espocrm)**  
  **Open-source PHP CRM platform**—**3,081 GitHub stars**, AGPL-3.0, PHP 8.3–8.5 . **Features**: lead, contact, sales, marketing, and support case management with full customization via extensions and custom entities . **Metadata-driven** via JSON Schema; REST API backend with SPA frontend . **Best for**: mid-market on-premise deployments needing full transparency and control over data location—accepting AGPL copyleft obligations.

- **[Krayin CRM](https://github.com/krayin/laravel-crm)**  
  **Free and open-source Laravel CRM**—**8,800+ GitHub stars**, Laravel + Vue.js . **Features**: CRM dashboard with real-time record monitoring, lead and opportunity management, email interaction tracking, **ACL** for role-based access, activities management, **Kanban visual leads**, unlimited custom fields, product creation, contact management, and **modular design** for customization . **Best for**: SMEs and enterprises wanting a Laravel-based CRM with complete customer lifecycle management.

- **[Listmonk](https://github.com/knadh/listmonk)**  
  **Self-hosted newsletter and mailing list manager**—single binary alongside PostgreSQL, **v7.0.0-beta.3** . **Features**: one-way mailing lists with single/double opt-in, SQL-based subscriber segmentation, built-in analytics, Go templating with 100+ functions, **visual drag-and-drop email builder**, multi-threaded high-throughput multi-SMTP queues, transactional mails via API, messenger webhooks (SMS, WhatsApp, FCM), OIDC SSO, granular roles, and built-in media library with S3 support . **Privacy**: full control for subscribers including data export and complete removal . **Best for**: newsletter publishers and marketing teams wanting high-performance self-hosted email campaigns without per-subscriber fees.

### Additional Strong Open-Source Options

- **Postal** — Open-source, self-hosted mail server providing transactional and marketing email capabilities as an alternative to Sendgrid, Mailgun, or Postmark . **Best for**: teams wanting full control over email sending infrastructure with SMTP server, background workers, and Prometheus metrics .
- **Dittofeed** — Customer messaging automation across email, SMS, push, WhatsApp, and Slack . **Best for**: teams wanting multi-channel messaging automation beyond email alone.
- **Mailtrain** — Self-hosted newsletter platform for campaign sending and subscriber lists . **Best for**: simple newsletter campaigns without the full Mautic feature set.

**Frameworks for building custom systems**: For **mature marketing automation with visual campaign builder and behavioral triggers**, **Mautic** provides the deepest open-source feature set—8,700+ stars, multi-channel campaigns, smart segmentation, and native CRM integrations . For **a modern, agent-first CRM with custom objects and full API**, **Twenty** offers Salesforce-alternative capabilities with no per-seat fees . For **Laravel-based CRM with Kanban leads and ACL**, **Krayin CRM** provides 8,800+ stars and modular design . For **high-performance self-hosted email campaigns**, **Listmonk** delivers a single-binary newsletter manager with visual drag-and-drop builder and SQL segmentation . For **email sending infrastructure**, **Postal** provides a self-hosted SMTP server alternative to Sendgrid/Mailgun . **No open-source project matches HubSpot's or ActiveCampaign's managed deliverability and pre-built marketing content**—open-source gives you the automation engine; commercial SaaS gives you the sending infrastructure and content library.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Marketing automation vs. CRM are distinct layers**: Mautic is a **marketing automation platform**—campaigns, behavioral triggers, segmentation, and email journeys . Twenty, EspoCRM, and Krayin are **CRMs**—contacts, deals, pipelines, and sales workflows . Listmonk and Postal are **email infrastructure**—newsletter sending and SMTP delivery . These solve different problems and are often combined (e.g., Mautic for automation + Twenty for CRM + Listmonk for newsletters).
- **Mautic requires your own email sending infrastructure**: It does not bundle SMTP deliverability—you connect your own mail server or SMTP provider . Listmonk and Postal can fill that gap, but deliverability optimization is your responsibility.
- **AGPL copyleft applies to Twenty and EspoCRM**: AGPL-3.0 requires source disclosure for derivative works and hosted instances . SaaS providers must review AGPL terms carefully—commercial support or licensing alternatives may be necessary if AGPL is incompatible .
- **Twenty's reporting is basic compared to Salesforce**: Reporting and forecasting are limited, and the workflow engine handles standard automation but not Salesforce Flow-level complexity . For advanced automation, teams often pair Twenty with n8n or Zapier .
- **Odoo CRM Community vs. Enterprise**: Odoo Community provides basic CRM functionality; **mass mailing, marketing automation, and A/B testing are Enterprise-only** . Community users must perform marketing tasks manually or use third-party modules .

---

**Made for marketing operations leaders, growth teams, and developers evaluating marketing CRM and automation infrastructure.**  
Let's make marketing CRM choices more open, automation-aware, and honestly scoped.
