# Tree-Plenish Wiki

Welcome to the Tree-Plenish wiki. This space is the central reference for how Tree-Plenish works, how teams use the platform, and how contributors maintain the tools that support Tree-Plenish events.

Tree-Plenish is a youth-led nonprofit that helps schools organize community tree-planting events. Students partner with their schools, local volunteers, nurseries, sponsors, and community members to offset paper usage by planting native saplings.

## What This Wiki Covers

Use this wiki to understand the major parts of the Tree-Plenish system:

- Event websites for school-specific ordering, volunteering, sponsorship, sapling information, organizers, and event details
- Dashboards for school teams to manage event planning, orders, volunteers, sponsors, and communications
- Admin tools for Tree-Plenish staff to monitor progress, manage schools, support events, and run operational workflows
- Typeform and webhook automations that collect event information and keep records in sync
- Email, SMS, certificate, reminder, refund, and outreach workflows
- Supabase data tables, edge functions, and migrations that support the platform

## Main Project Areas

The repository is organized around several connected applications and services:

| Area | Purpose |
| --- | --- |
| `tree-plenish-event-website` | Public event website shown to communities for school-specific campaigns |
| `dashboardFrontend` | School-facing dashboard for event teams |
| `dashboardBackend` | Backend API for school dashboard features |
| `adminFrontend` | Tree-Plenish admin dashboard |
| `adminBackend` | Backend API for admin operations |
| `supabase` | Database migrations and edge functions |
| `email_automation` | Email and messaging scripts |
| `emailScraping` | School outreach and contact discovery tooling |
| `form_templates` | Typeform templates and form generation assets |

## Common Workflows

Start here when learning or documenting a workflow:

- Creating or updating a school event website
- Collecting logistics, sapling, sponsor, volunteer, and order information
- Managing event progress from the school dashboard
- Sending reminders and transactional communications
- Processing photo submissions and certificates after an event
- Reviewing outreach records and school contacts
- Updating Supabase schema, functions, or webhook behavior

## For Contributors

Before changing production workflows, check the relevant frontend, backend, Supabase function, and automation paths together. Many Tree-Plenish features cross application boundaries, so a change in one place can affect forms, dashboards, event websites, emails, or admin operations.

Use this wiki as the shared map of those connections.
