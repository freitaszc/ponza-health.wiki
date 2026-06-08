diff --git a//Users/gabriel/Projects/TreePlenish/Tree-Plenish/docs/Home.md b//Users/gabriel/Projects/TreePlenish/Tree-Plenish/docs/Home.md
new file mode 100644
--- /dev/null
+++ b//Users/gabriel/Projects/TreePlenish/Tree-Plenish/docs/Home.md
@@ -0,0 +1,85 @@
+# Tree-Plenish Wiki
+
+Welcome to the Tree-Plenish wiki. This space is the central reference for how Tree-Plenish works, how teams use the platform, and how contributors maintain the tools that support Tree-Plenish events.
+
+Tree-Plenish is a youth-led nonprofit that helps schools organize community tree-planting events. Students partner with their schools, local volunteers, nurseries, sponsors, and community members to offset paper usage by planting native saplings.
+
+## What This Wiki Covers
+
+Use this wiki to understand the major parts of the Tree-Plenish system:
+
+- Event websites for school-specific ordering, volunteering, sponsorship, sapling information, organizers, and event details
+- Dashboards for school teams to manage event planning, orders, volunteers, sponsors, and communications
+- Admin tools for Tree-Plenish staff to monitor progress, manage schools, support events, and run operational workflows
+- Typeform and webhook automations that collect event information and keep records in sync
+- Email, SMS, certificate, reminder, refund, and outreach workflows
+- Supabase data tables, edge functions, and migrations that support the platform
+
+## Main Project Areas
+
+The repository is organized around several connected applications and services:
+
+| Area | Purpose |
+| --- | --- |
+| `tree-plenish-event-website` | Public event website shown to communities for school-specific campaigns |
+| `dashboardFrontend` | School-facing dashboard for event teams |
+| `dashboardBackend` | Backend API for school dashboard features |
+| `adminFrontend` | Tree-Plenish admin dashboard |
+| `adminBackend` | Backend API for admin operations |
+| `supabase` | Database migrations and edge functions |
+| `email_automation` | Email and messaging scripts |
+| `emailScraping` | School outreach and contact discovery tooling |
+| `form_templates` | Typeform templates and form generation assets |
+
+## Common Workflows
+
+Start here when learning or documenting a workflow:
+
+- Creating or updating a school event website
+- Collecting logistics, sapling, sponsor, volunteer, and order information
+- Managing event progress from the school dashboard
+- Sending reminders and transactional communications
+- Processing photo submissions and certificates after an event
+- Reviewing outreach records and school contacts
+- Updating Supabase schema, functions, or webhook behavior
+
+## Key Data Flow
+
+Most Tree-Plenish workflows follow this pattern:
+
+1. A school or organizer submits information through a form.
+2. Webhooks and backend services validate and normalize the submission.
+3. Supabase stores school, event, sapling, organizer, sponsor, volunteer, and order data.
+4. Frontend apps read that data to power event websites, dashboards, and admin views.
+5. Automations send follow-up emails, reminders, certificates, and operational updates.
+
+## Documentation Standards
+
+When adding wiki pages, keep them practical and easy to maintain:
+
+- Start with the user or maintainer goal the page supports.
+- Link to relevant code paths, forms, tables, or scripts.
+- Document required environment variables and external services.
+- Include known edge cases and failure modes.
+- Keep step-by-step workflows current when product behavior changes.
+
+## Suggested Wiki Pages
+
+These pages are useful next additions:
+
+- `Event Website Guide`
+- `User Dashboard Guide`
+- `Admin Dashboard Guide`
+- `Supabase Data Model`
+- `Typeform Webhook Guide`
+- `Email Automation Guide`
+- `Outreach Workflow`
+- `Deployment Guide`
+- `Testing Guide`
+- `Troubleshooting`
+
+## For Contributors
+
+Before changing production workflows, check the relevant frontend, backend, Supabase function, and automation paths together. Many Tree-Plenish features cross application boundaries, so a change in one place can affect forms, dashboards, event websites, emails, or admin operations.
+
+Use this wiki as the shared map of those connections.
