# SavsoftQuiz 5.2.0 UI4

## Interface

- All five question types share a responsive editor for adding and editing questions. The navigation highlights the active step.
- Quiz settings, access, certificates, and question selection have their own sections. The start screen shows duration, attempt limits, passing score, and the availability period.
- Management forms use a muted blue-gray palette, alternating table and list rows, and locally hosted Lexend. On mobile, the menu slides over the page.

## Quizzes and participants

- The quiz list shows the start and end times. Editors can view settings, assigned groups, and participants with access.
- New quizzes start as drafts. Select questions manually with previews and an adjustable page size, or select them automatically by total, category, difficulty, and question type. Publish from the editor when ready.
- Finishing and pausing save the current answer. **Pause** stops the attempt timer. The scheduled closing time still applies. On sites that have yet to run the UI2 migration, pausing is enabled once for existing quizzes. Editors can set the option per quiz afterward.
- Create registration links for individual published quizzes that require sign-in. Grant or revoke access in bulk and create reusable groups.
- Archive selected questions and retain their historical results. Bulk participant removal closes and anonymizes participant accounts, retains results, and skips administrators.

## Payments

- Turn off **Enable payments** in **Settings → Server Settings → General** to hide payment controls, prices, history, and revenue cards. The application also blocks direct access to payment pages and actions.
- With payments disabled, users with quiz access can start their quiz without a payment step. Existing assignments still apply. Administrators can assign previously paid groups directly.
- Saved prices and transactions carry over when switching payment mode. When enabled, **Payment history** displays the site's own transactions and provides a CSV export. Administrators can record a manual quiz payment under **Manage quiz access**.

## Administration and upgrades

- Manage webcam use centrally. One setting controls the lifetime of new sign-in codes and password reset links. A second sign-in in the same browser keeps the pending code.
- Server Settings support Zoho EU SMTP presets and existing TLS-prefixed SMTP hosts. The setup wizard offers a test email. The contact form sends a message and a copy.
- The release includes the application, database schema, and cumulative upgrade code. See [Install or upgrade](INSTALL-UPGRADE.md). New installations default to English (US), and installed sites keep their selected language.
