# Install or upgrade SavsoftQuiz 5.2.0 UI4

Extract the **Full Release** ZIP into your website's document root or the subdirectory where SavsoftQuiz should run. Put `index.php` in that directory and preserve the package's internal `.htaccess` files.

PHP 8.5 with `mysqli` and `mbstring` is the tested configuration. Use MySQL or MariaDB. SMTP with TLS requires `openssl`. For formatting and uploads, enable `dom`, `fileinfo`, and `iconv`. Word imports also use `zip` and `simplexml`. Push notifications use `curl`.

## New installation

1. Create an empty MySQL or MariaDB database and grant its database user permission to create and manage tables.
2. Extract the ZIP and open the site over HTTPS. The setup wizard appears when `application/config/sq_config.php` is absent.
3. Read the one-time setup key from `application/config/sq_setup_key.php` using your hosting file manager. The setup page creates the file, so PHP needs write access to `application/config` during installation. Copy the 48 characters printed after `SavsoftQuiz setup key:` into **Setup key**.
4. Enter the full site URL, including any subdirectory. Choose the language, site name, and subtitle. Enter the database and administrator details and configure email. The wizard can send a test message.
5. Finish setup and sign in with the administrator account you created. Give PHP write access to `img_upload/` and `upload/` if you will upload files, and to `photo/` if you enable webcam captures.

The wizard creates the tables and administrator account, saves `sq_config.php`, and removes the setup key. It checks that the database is empty before importing the schema. English (US) is the default language.

## Existing installation

1. Back up the website files and database outside the public web root.
2. Extract the package beside the site's `index.php` and overwrite the application files. Keep `application/config/sq_config.php`, the existing root `.htaccess`, and uploads. If you have local changes in `application/config/config.php`, merge them into the updated file.
3. Open the site and sign in. The application runs any pending database migrations. The database user needs `CREATE` and `ALTER` permissions for the migrations.

An upgrade from before 5.2.0 keeps existing quizzes published. New quizzes start as drafts. The UI2 migration enables pausing once for existing quizzes. Subsequent updates keep the configured pause setting per quiz.

If the setup wizard appears on an existing site, check the location of `application/config/sq_config.php` and restore the configuration from your backup if needed. To roll back, restore both the application files and the database from the same backup.

## Payment mode

Go to **Settings → Server Settings → General**, set **Enable payments** to **Disabled**, and save. This hides payment options, prices, payment history, and revenue from the interface, and blocks payment pages and actions. Users with quiz access can start without a payment step. Existing assignments, prices, and transactions are retained. The administrator can still assign previously paid groups directly.

Re-enable payments in the same setting to show saved prices and transaction history. The **Payment history** page provides a CSV download.

## Email settings

Use **Settings → Server Settings → Email** to set the sender, contact address, and PHP mail or SMTP. Use the port and security settings supplied by your mail provider. Send a test message and verify delivery before turning on email codes at sign-in. The shared validity setting applies to new sign-in codes and password reset links.

Email templates follow the site language. To restore a standard template field, clear your customized value and save. Existing installations retain their current language and email code setting.

## Hosting and troubleshooting

Apache or LiteSpeed should apply the package's access rules for `application/`, `system/`, `database/`, `tools/`, and `photo/`. Store backups and database dumps outside the public web root.

If startup fails, look up the displayed reference in `application/logs/sq-startup-YYYY-MM-DD.php` or in the hosting PHP error log. PHP needs write access to `application/logs` to create the local log and may need write access to `application/cache` for fallback session storage.

See the [Dutch guide](INSTALLATIE-UPDATE.md) for additional DirectAdmin instructions. The optional Dutch question bank and the Skyline image repair are separate downloads.
