# Organic Marketing Workspace

## Tables

### marketing_channels
One row per connected or manually tracked social channel. Supported platforms: Instagram, Facebook, TikTok, YouTube, LinkedIn, Pinterest and blog.

### marketing_content
Content pipeline fields:
- title, content_type, topic
- hook, caption, call_to_action, hashtags
- status: idea, draft, review, approved, scheduled, published, archived
- scheduled_for, published_at, published_url

A row marked published must have published_at set.

### marketing_metrics
Daily measurements per content item:
- impressions, reach
- likes, comments, shares
- clicks, leads
- followers_gained

Unique constraint: one metrics record per content item per measured date.

## Operating rules

- Do not auto-publish content before explicit approval.
- Do not scrape private data or send unsolicited bulk messages.
- Respect platform API terms, rate limits and consent requirements.
- Track qualified leads and sales alongside engagement.
- Keep AI generation optional until a free/low-cost provider is selected and usage limits are established.

## Next implementation milestones

1. Build authenticated marketing dashboard using the existing organization context.
2. Add content calendar and approval states.
3. Add a low-cost content drafting assistant with human review.
4. Add scheduled processing through GitHub Actions or Supabase Cron only after secrets and execution endpoint are configured.
5. Add platform-specific publishing only where official API permissions are available.
