# PixelNave / ClientFlow AI

Workspace for the PixelNave business platform.

## Current backend

Supabase project: `cwecuzecwwyrztcddddv`

Existing business modules:
- Organizations and team membership
- Leads and customers
- Tasks and proposals
- Website analysis
- Organization billing

Automation foundation:
- `automation_events`: event history for lead, customer, task and proposal changes
- `automation_jobs`: queue for future background workers
- Trigger function permissions restricted; only `service_role` can invoke it directly

Organic marketing foundation:
- `marketing_channels`: social and publishing channels per organization
- `marketing_content`: ideas, drafts, review, approval, scheduling and published content
- `marketing_metrics`: daily reach, impressions, engagement, clicks, leads and follower gains

## Security

- Row Level Security is enabled on organization data.
- Authenticated users only access rows belonging to an organization they are members of.
- Never commit Supabase service-role keys, access tokens, API keys, or OAuth secrets.
- Use GitHub Actions secrets for CI credentials; do not put secrets in workflow files.

## Organic marketing workflow

1. Define target audience, offer and content pillars.
2. Create content ideas and drafts in `marketing_content`.
3. Review and approve content before publication.
4. Schedule and publish through platform-approved APIs or manual publishing.
5. Record daily performance in `marketing_metrics`.
6. Use qualified leads and conversions—not views alone—to evaluate results.

## Status

Database foundations have been applied and verified. Application UI, AI generation, platform publishing integrations, scheduled workers and end-to-end tests are not yet implemented. The repository is being used to track the implementation without pretending those integrations already exist.
