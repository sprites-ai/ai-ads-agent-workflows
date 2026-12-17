# AI ads agent workflows for Claude, ChatGPT and Cursor

An AI ads agent workflow is a prompt you paste into an AI assistant that runs a real ad task: a report, a waste check, a competitor scan, a forecast, a campaign change or a finished video ad. This repo has 76 of them, including finished video ads with Director. Each one works through the [Sprites MCP server](https://www.sprites.ai/mcp), a hosted ads MCP for Google, Meta, LinkedIn, TikTok, Reddit, Microsoft and Apple Ads, GA4 and Shopify. The prompts work in Claude, ChatGPT, Cursor, Codex, Gemini CLI and n8n.

Every change is an approval card. Sprites proposes it with the before and after, and you edit, approve or decline it. A declined card changes nothing.

## Set up in one line

In Claude Code:

```bash
claude mcp add --transport http sprites https://mcp.sprites.ai/mcp
```

Then type `/mcp` inside Claude Code to sign in. Server URL for every other client: `https://mcp.sprites.ai/mcp`. Per-client steps are in [setup](setup/):

[Claude Code](setup/claude-code.md) | [Claude and Claude Desktop](setup/claude.md) | [ChatGPT](setup/chatgpt.md) | [Cursor](setup/cursor.md) | [Codex](setup/codex.md) | [Gemini CLI](setup/gemini-cli.md) | [VS Code and GitHub Copilot](setup/vscode.md) | [Windsurf](setup/windsurf.md) | [Cline](setup/cline.md) | [Google Antigravity](setup/antigravity.md)

You need a Sprites account with your ad accounts connected. Every plan starts with a 7-day trial for $1, paid by card.

## All workflows

| Workflow | Channel | Schedule |
|---|---|---|
| [How do I see ad performance across every channel with an AI agent](workflows/cross-channel-ad-performance-last-30-days.md) | Cross-channel | On request |
| [How do I compare Google and Meta CPA with Claude or ChatGPT](workflows/compare-google-and-meta-cpa-with-ai.md) | Cross-channel | On request |
| [How do I find wasted ad spend with an AI agent](workflows/find-wasted-ad-spend-with-ai.md) | Cross-channel | On request |
| [How do I move ad budget from the weakest campaign to the best one with AI](workflows/move-ad-budget-to-best-campaign-with-ai.md) | Cross-channel | On request |
| [How do I find which campaigns caused a drop in GA4 conversions](workflows/find-why-ga4-conversions-dropped-with-ai.md) | Cross-channel | On request |
| [How do I check which ad accounts are connected to my AI ads agent](workflows/check-connected-accounts-and-credits.md) | Cross-channel | On request |
| [How do I get an AI agent weekly ad report across every channel](workflows/ai-agent-weekly-cross-channel-ad-report.md) | Reporting | On request |
| [What is an AI agent weekly ad performance brief](workflows/weekly-ad-performance-brief-autopilot.md) | Reporting | Mondays, 9am |
| [How do I get a weekly ad account audit across every channel](workflows/weekly-ad-account-audit.md) | Reporting | Mondays, 7am |
| [n8n AI ads automation workflows](workflows/n8n-ai-ads-automation-workflows.md) | Reporting | Mon 8:00, daily 7:00, Thu 9:00, chat |
| [How do I compare Google Ads performance month over month with Claude](workflows/google-ads-last-30-days-vs-previous-with-ai.md) | Google Ads | On request |
| [How do I find Google Ads search terms that spend with no conversions](workflows/google-ads-search-terms-with-no-conversions.md) | Google Ads | On request |
| [How do I find Google Ads negative keywords with AI](workflows/google-ads-negative-keywords-ai.md) | Google Ads | Weekly (Thursdays, 9am in the prompt) |
| [How do I find Google Ads campaigns losing impression share to budget](workflows/google-ads-impression-share-lost-to-budget.md) | Google Ads | On request |
| [How do I audit a Performance Max campaign with AI](workflows/audit-google-ads-performance-max-with-ai.md) | Google Ads | On request |
| [How do I see which products a Performance Max campaign spends on without purchases](workflows/google-pmax-ecommerce-products-without-purchases.md) | Google Ads | On request |
| [How do I build a Google Ads search campaign with Claude or ChatGPT](workflows/build-google-ads-search-campaign-with-ai.md) | Google Ads | On request |
| [How do I change a Google Ads budget and get the reason first](workflows/google-ads-budget-change-with-reasoning.md) | Google Ads | On request |
| [How do I write Google Ads headlines from the ads that convert](workflows/write-google-ads-headlines-from-converting-ads.md) | Google Ads | On request |
| [How do I pause Google Ads keywords that spent with zero conversions](workflows/pause-google-ads-keywords-with-no-conversions.md) | Google Ads | On request |
| [How do I get a Google Ads waste check every Monday with AI](workflows/google-ads-weekly-waste-check.md) | Google Ads | Mondays, 8am |
| [How do I find Meta ad creative fatigue with AI](workflows/meta-ads-creative-fatigue-ai.md) | Meta Ads | Twice a week (Monday and Thursday, 9am) |
| [How do I compare Meta ROAS this month against last month by ad set](workflows/compare-meta-roas-by-ad-set-with-ai.md) | Meta Ads | On request |
| [How do I find Meta ad sets stuck in learning](workflows/meta-ads-stuck-in-learning.md) | Meta Ads | On request |
| [How do I get a daily Meta Ads spend check with an AI agent](workflows/meta-ads-daily-spend-guard.md) | Meta Ads | Every morning, 8am |
| [How do I get new Meta ad hooks from my best-performing ad](workflows/meta-ads-new-hooks-for-best-ad.md) | Meta Ads | On request |
| [How do I launch a Meta Ads campaign with Claude or ChatGPT](workflows/launch-meta-ads-campaign-with-ai.md) | Meta Ads | On request |
| [How do I shift Meta budget from a weak ad set to a strong one](workflows/move-meta-ad-set-budget-with-ai.md) | Meta Ads | On request |
| [How do I pause Meta ads with high frequency and low CTR](workflows/pause-meta-ads-high-frequency-low-ctr.md) | Meta Ads | On request |
| [How do I get a Meta Ads performance summary every Monday](workflows/meta-ads-weekly-performance-summary.md) | Meta Ads | Mondays |
| [How do I find LinkedIn Ads CPL by job function and saturated audiences](workflows/linkedin-ads-cpl-and-audience-saturation.md) | LinkedIn Ads | On request |
| [How do I forecast LinkedIn reach and cost per lead with AI before launch](workflows/linkedin-ads-forecast-ai.md) | LinkedIn Ads | On request |
| [How do I build a LinkedIn ABM campaign with an AI agent](workflows/linkedin-abm-campaign-with-ai.md) | LinkedIn Ads | On request |
| [How do I pause LinkedIn ABM audiences that spend and never lead](workflows/linkedin-abm-audiences-with-no-leads.md) | LinkedIn Ads | On request |
| [How do I draft LinkedIn Sponsored Content and cut budget on high-CPL campaigns](workflows/linkedin-sponsored-content-intros-and-budget-cuts.md) | LinkedIn Ads | On request |
| [How do I get a LinkedIn Ads leads and CPL report every Friday](workflows/linkedin-ads-weekly-leads-and-cpl-report.md) | LinkedIn Ads | Fridays |
| [How do I find TikTok ads with the lowest CPA and ad groups wasting spend](workflows/tiktok-ads-cpa-and-wasted-spend-ai.md) | TikTok Ads | On request |
| [How do I write new TikTok ad hooks and scripts with AI](workflows/tiktok-ad-hooks-and-scripts-with-ai.md) | TikTok Ads | On request |
| [How do I pause expensive TikTok ads and raise budget on the best ad group](workflows/tiktok-ads-budget-and-pause-rules-with-ai.md) | TikTok Ads | On request |
| [How do I check TikTok creative fatigue every morning with an AI agent](workflows/tiktok-creative-fatigue-daily-check.md) | TikTok Ads | Every morning |
| [How do I see which Reddit ad groups and communities convert](workflows/reddit-ads-community-cpa-and-converting-ad-groups.md) | Reddit Ads | On request |
| [How do I write Reddit ads that read native and launch across communities](workflows/reddit-ads-native-copy-and-community-launch.md) | Reddit Ads | On request |
| [How do I pause Reddit ad groups with no conversions and cap budget](workflows/reddit-ads-pause-and-budget-rules.md) | Reddit Ads | On request |
| [How do I get a Reddit Ads summary every Monday](workflows/reddit-ads-weekly-summary.md) | Reddit Ads | Mondays |
| [How do I remove Reddit communities that spend with no conversions](workflows/reddit-ads-communities-to-exclude.md) | Reddit Ads | On request |
| [How do I compare Microsoft Ads and Google Ads CPA with AI](workflows/microsoft-ads-vs-google-ads-cpa-with-ai.md) | Microsoft Ads | On request |
| [How do I find wasted Microsoft Ads keywords and add a negative list](workflows/microsoft-ads-wasted-keywords-and-negative-list.md) | Microsoft Ads | On request |
| [How do I get a weekly Microsoft Ads summary next to Google Ads](workflows/microsoft-ads-weekly-summary-next-to-google.md) | Microsoft Ads | Weekly |
| [How do I launch a Microsoft Ads search campaign from the Google campaigns that convert](workflows/microsoft-ads-search-campaign-from-google-winners.md) | Microsoft Ads | On request |
| [How do I find Apple Search Ads keywords with the best cost per install](workflows/apple-search-ads-cost-per-install.md) | Apple Ads | On request |
| [How do I exclude Apple Search Ads search terms that spent with no installs](workflows/apple-search-ads-search-terms-no-installs.md) | Apple Ads | On request |
| [How do I compare app install cost on Apple Ads and Meta](workflows/app-install-cost-apple-ads-and-meta.md) | App installs | On request |
| [How do I set up Google Ads and a Google Business Profile post for a plumber](workflows/plumber-google-ads-and-business-profile.md) | Local services | On request |
| [How do I build seasonal Google Ads for an HVAC company](workflows/hvac-seasonal-google-ads.md) | Local services | On request |
| [How do I run Google Ads for a dental practice](workflows/dentist-google-ads-new-patients.md) | Local services | On request |
| [How do I structure Google Ads for a law firm by practice area](workflows/law-firm-google-ads-by-practice-area.md) | Local services | On request |
| [How do I get local leads from Google Ads for a chiropractic clinic](workflows/chiropractor-google-ads-local-leads.md) | Local services | On request |
| [How do I explain a GA4 conversion drop or traffic spike with AI](workflows/ga4-conversion-drop-and-traffic-spike-with-ai.md) | SEO and analytics | On request |
| [How do I find top GA4 landing pages and compare organic and paid revenue](workflows/ga4-landing-pages-and-organic-vs-paid-revenue.md) | SEO and analytics | On request |
| [How do I get a Monday GA4 brief on traffic and conversions](workflows/ga4-weekly-traffic-and-conversions-brief.md) | SEO and analytics | Mondays |
| [How do I find Search Console keywords I could push into the top 5](workflows/search-console-keywords-ranking-8-to-20-with-ai.md) | SEO and analytics | On request |
| [How do I rewrite low-CTR titles and write an SEO post with an AI agent](workflows/optimize-page-titles-and-write-seo-posts-with-ai.md) | SEO and analytics | On request |
| [How do I get one SEO post a month from my best ranking opportunities](workflows/monthly-seo-post-from-ranking-opportunities.md) | SEO and analytics | Monthly |
| [How do I check whether ChatGPT mentions my brand for buying queries](workflows/ai-visibility-check-chatgpt-mentions.md) | SEO and analytics | Weekly (Tuesdays, 9am in the prompt) |
| [How do I audit AI visibility and draft the answer pages we are missing](workflows/aeo-audit-and-answer-pages.md) | SEO and analytics | On request |
| [How do I draft ChatGPT ads that fit the published spec](workflows/chatgpt-ad-concepts-from-the-spec.md) | ChatGPT ads | On request |
| [How do I monitor competitor ads with an AI agent every week](workflows/competitor-ad-monitoring-with-ai.md) | Competitor research | Wednesdays (starter); Mondays (digest) |
| [How do I see what my competitors are running on Meta and Google](workflows/what-are-my-competitors-running-on-meta-and-google.md) | Competitor research | On request |
| [How do I turn competitor hooks into new Meta ad concepts](workflows/meta-ad-concepts-from-competitor-hooks.md) | Competitor research | On request |
| [How do I see who ChatGPT recommends and which pages it cites](workflows/find-which-pages-chatgpt-cites-for-my-category.md) | Competitor research | On request |
| [How do I make AI UGC video ads for my Shopify store?](workflows/ugc-video-ads-for-shopify-store-with-ai.md) | Video ads | On request |
| [How do I turn product photos into video ads for Instagram?](workflows/product-photos-to-video-ads-with-ai.md) | Video ads | On request |
| [How do I make video ads from my own product footage and brand kit?](workflows/video-ads-from-my-own-footage-with-ai.md) | Video ads | On request |
| [How do I make talking-head UGC video ads for a SaaS product?](workflows/talking-head-ugc-video-ads-for-saas.md) | Video ads | On request |
| [How do I get fresh video ads every week without writing prompts?](workflows/weekly-video-ads-with-ai.md) | Video ads | Weekly |
| [How do I make video ad hooks from what competitors run?](workflows/video-ad-hooks-from-competitor-ads.md) | Video ads | On request |

## Tips

- Name the campaign, ad set or page in full. Sprites receives only the request, not the earlier chat.
- Say the period ("last 30 days", "this quarter").
- Working on several businesses? Say "switch to <business name>" first.
- To compare channels, ask about them in one request.

## Make a workflow recurring

Add the schedule to the prompt ("every Monday at 8am"). Sprites runs it as a recurring task, called an autopilot. Starters on the [autopilots page](https://www.sprites.ai/autopilots) propose only and do not apply changes.

## Links

- [Sprites AI ads agent](https://www.sprites.ai/ai-agent-ads)
- [Sprites Ads MCP](https://www.sprites.ai/ads-mcp) and [the MCP server](https://www.sprites.ai/mcp)
- [Google Ads MCP](https://www.sprites.ai/google-ads-mcp), [Meta Ads MCP](https://www.sprites.ai/meta-ads-mcp), [LinkedIn Ads MCP](https://www.sprites.ai/linkedin-ads-mcp), [Microsoft Ads MCP](https://www.sprites.ai/microsoft-ads-mcp), [Apple Ads MCP](https://www.sprites.ai/apple-ads-mcp), [Reddit Ads MCP](https://www.sprites.ai/reddit-ads-mcp), [Google Analytics MCP](https://www.sprites.ai/google-analytics-mcp)
- [ChatGPT ads](https://www.sprites.ai/chatgpt-ads), [AEO grader](https://www.sprites.ai/tools/aeo-grader)
- [Claude Ads](https://www.sprites.ai/claude-ads) and [AI media buyer](https://www.sprites.ai/media-buyer)
- [Autopilots](https://www.sprites.ai/autopilots)
- GitHub: [ads-mcp-servers](https://github.com/sprites-ai/ads-mcp-servers), [google-ads-mcp-server](https://github.com/sprites-ai/google-ads-mcp-server), [meta-ads-mcp-server](https://github.com/sprites-ai/meta-ads-mcp-server), [linkedin-ads-mcp-server](https://github.com/sprites-ai/linkedin-ads-mcp-server), [n8n-workflows](https://github.com/sprites-ai/n8n-workflows), [claude-plugins](https://github.com/sprites-ai/claude-plugins)

MIT licensed.

---

## Related guides from Sprites

- **Competitor ads:** [Best ad spy tools (2026), compared](https://www.sprites.ai/blog/facebook-ad-spy-tool) · [Ad spy](https://www.sprites.ai/ad-spy) · [Best Facebook ad spy tool](https://www.sprites.ai/best/best-facebook-ad-spy-tool) · [Sprites Ads Library](https://www.sprites.ai/ads-library)
- **ChatGPT ads:** [ChatGPT ads guide](https://www.sprites.ai/chatgpt-ads) · [ChatGPT Ads Manager setup](https://www.sprites.ai/chatgpt-ads-manager) · [ChatGPT ad formats and targeting](https://www.sprites.ai/blog/chatgpt-ad-formats-and-targeting) · [ChatGPT ads library](https://www.sprites.ai/chatgpt-ads-library) · [State of ChatGPT ads 2026](https://www.sprites.ai/research/state-of-chatgpt-ads-2026)
- **Read the terms before you connect your ad account:** [Pencil](https://www.sprites.ai/pencil-terms-review) · [Madgicx](https://www.sprites.ai/madgicx-terms-review) · [Ryze](https://www.sprites.ai/ryze-terms-review) · [AdCreative.ai](https://www.sprites.ai/adcreative-terms-review) · [Zeely](https://www.sprites.ai/zeely-terms-review) · [Omneky](https://www.sprites.ai/omneky-terms-review) · [WASK](https://www.sprites.ai/wask-terms-review)
