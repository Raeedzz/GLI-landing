<wizard-report>
# PostHog post-wizard report

The wizard has completed a full PostHog integration for the Goonware landing page. PostHog is initialized via `instrumentation-client.ts` (the Next.js 15.3+ client-side instrumentation approach), with environment variables stored in `.env.local`. Because the project uses `output: "export"` (static HTML generation), events are sent directly to the PostHog ingestion host rather than through a Next.js reverse proxy. Five events are now tracked across four components, covering the primary conversion action, feature engagement, social link clicks, and the socials CTA section.

| Event | Description | File |
|---|---|---|
| `download_clicked` | User clicked the "Download for Mac" button — the primary conversion event | `src/app/_components/DownloadButton.tsx` |
| `features_section_viewed` | The features carousel section entered the viewport — top of the conversion funnel | `src/app/_components/Features.tsx` |
| `feature_navigated` | User manually navigated to a feature slide (dot button, keyboard arrow, or swipe), with `feature_index`, `feature_title`, and `method` properties | `src/app/_components/Features.tsx` |
| `social_link_clicked` | User clicked a social icon (GitHub, LinkedIn, Instagram), with `href` and `label` properties | `src/app/_components/AsciiIcon.tsx` |
| `socials_section_viewed` | The socials/CTA section entered the viewport — fires once per visit via IntersectionObserver | `src/app/_components/Socials.tsx` |

## Next steps

We've built a dashboard and five insights to monitor user behavior based on the events we just instrumented:

- [Analytics basics (wizard) — Dashboard](https://us.posthog.com/project/458526/dashboard/1681457)
- [Downloads over time](https://us.posthog.com/project/458526/insights/piAOZIdI) — Daily download clicks as a line graph
- [Total downloads (30 days)](https://us.posthog.com/project/458526/insights/WcB8q78N) — Bold number of total download clicks
- [Features section → Download conversion](https://us.posthog.com/project/458526/insights/M6MfZldF) — Conversion funnel from feature engagement to download
- [Feature navigation by method](https://us.posthog.com/project/458526/insights/Nlu9J2ja) — How users navigate slides: dot, swipe, or keyboard
- [Full engagement funnel](https://us.posthog.com/project/458526/insights/mOZxvOzE) — End-to-end journey: features viewed → socials viewed → social link clicked

### Agent skill

We've left an agent skill folder in your project. You can use this context for further agent development when using Claude Code. This will help ensure the model provides the most up-to-date approaches for integrating PostHog.

</wizard-report>
