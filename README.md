# SavsoftQuiz Wootje Edit 5.2.0 UI4

SavsoftQuiz is a self-hosted web application for building quizzes, managing participants, and reviewing results. It supports five question types, user groups, public quizzes, study materials, printable certificates, and question imports from spreadsheets and Word documents.

UI4 brings the approved blue-gray interface to the question editors, quiz editor, quiz start screen, and older management forms. The interface uses locally hosted Lexend, alternating table rows, and a slide-out menu on mobile. Quiz editors can choose whether participants may pause and resume an attempt.

## Download

**[Download the full release](https://github.com/wootje/savsoftquiz_v5.1_wootje-edit/releases/download/v5.2.0-ui4/SavsoftQuiz-5.2.0-UI4-Full-Release.zip)**

The ZIP contains the complete PHP application source, dependencies, and database schema. See the [5.2.0 UI4 release](https://github.com/wootje/savsoftquiz_v5.1_wootje-edit/releases/tag/v5.2.0-ui4) for this version or [browse all releases](https://github.com/wootje/savsoftquiz_v5.1_wootje-edit/releases) for newer versions.

## Screenshots

Screenshots show the English interface with example users and questions.

![Quiz overview with scheduled start and end times](screenshot-quiz-overview.png)

<details>
<summary>Question bank and editors</summary>

![Question bank with search, filters, and bulk selection](screenshot-question-bank.png)

![Question editor with category, difficulty, and rich text fields](screenshot-question-editor.png)

![Quiz editor with grouped settings and date and time fields](screenshot-quiz-editor.png)

</details>

<details>
<summary>Starting a quiz, answering questions, and reviewing results</summary>

![Quiz start screen with duration, attempts, passing score, and dates](screenshot-quiz-start.png)

![Quiz attempt on mobile with a timer, pause button, and question navigation](screenshot-quiz-mobile.png)

![Results with score, category breakdown, and charts](screenshot-quiz-result.png)

</details>

<details>
<summary>Server settings and payment mode</summary>

![Server settings with the payment switch set to Disabled](screenshot-server-settings.png)

</details>

## Install or update

Use the **Full Release** ZIP linked above. Extract it into the directory that should contain `index.php`. PHP 8.5 with `mysqli` and `mbstring` is the tested setup. Use MySQL or MariaDB, with any optional PHP extensions listed in the [installation and upgrade guide](INSTALL-UPGRADE.md).

| Starting point | What happens when you open the site |
| --- | --- |
| New site | The installer asks for the site URL, an empty database, administrator details, language, branding, and mail settings. |
| Existing site | SavsoftQuiz reads `application/config/sq_config.php` and applies any pending database migrations. Back up your files and database before replacing application files. |
| SavsoftQuiz 5.2.0 with UI2, UI3, or UI4 | Existing settings carry over. The database tracks whether the one-time pause migration already ran. |

Keep `application/config/sq_config.php`, uploaded files, and any root `.htaccess` on your server. Preserve the package’s internal `.htaccess` files on Apache or LiteSpeed. Database changes are applied by the application on first use. The installer uses `database/schema.sql` for an empty database.

## Quiz management

The quiz list shows the start and end times. Authorized editors can open **Details** to see a quiz’s settings, assigned groups, and participants with access. Build a draft with manually selected questions or random questions by category, level, and type. Preview and save your selection before publishing.

The quiz editor uses local dates and times, and duration is entered in whole minutes. When pausing is enabled, participants can use **Pause** to save their answer and stop the timer. The quiz’s scheduled closing time still applies.

Use **Manage quiz access** to generate a quiz-specific registration link, bulk grant or revoke access, confirm a manual payment, or copy the current audience into a reusable group. Participant removal anonymizes accounts and retains historical results.

In **Settings → Server Settings → General**, turn off **Enable payments** to remove payment options, prices, history, and revenue from the interface and block payment actions. Users already entitled to a quiz can start it without a payment step. Saved prices and payment history become visible again when payments are re-enabled.

## Languages, email, and support

New installations default to English (US). Choose English (US), Nederlands, Deutsch, Français, or Español in setup or in **Settings → Server Settings → General**. You can also change the site name and subtitle there.

In **Email**, configure PHP mail or SMTP, send a test message, and set the shared validity period for sign-in codes and password reset links. Activation, password reset, result, and sign-in code emails support templates per site language. The **Support** menu opens the help wiki and contact form.

## Release notes

See [what changed in 5.2.0 UI4](RELEASE-NOTES.md). The optional Dutch question bank and the Skyline image repair are separate downloads.

## License

SavsoftQuiz is distributed under the MIT license. See [license.md](license.md) for the copyright and permission notice. Bundled libraries and assets retain their notices, including the SIL Open Font License for Lexend in `css/lexend/OFL.txt` inside the full release.

<img alt="GitHub all releases" src="https://img.shields.io/github/downloads/wootje/savsoftquiz_v5.2_PHP8.5-ready_new-functions_wootje-edit/total">
