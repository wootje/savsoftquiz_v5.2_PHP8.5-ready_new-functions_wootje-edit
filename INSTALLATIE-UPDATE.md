# SavsoftQuiz 5.2.0 UI4 installeren of bijwerken

Deze volledige ZIP werkt op een bestaande installatie en op een lege website. Pak de bestanden rechtstreeks uit in de documentroot van het domein, of in de submap waar SavsoftQuiz moet draaien. Neem de verborgen `.htaccess`-bestanden van de toepassingsmappen mee.

Selecteer bij voorkeur **PHP 8.5** in DirectAdmin. Activeer `mysqli` en `mbstring`. SMTP met SSL/TLS gebruikt `openssl`. Voor opmaak en uploads zijn `dom`, `fileinfo`, `iconv` en `openssl` aanbevolen. DOCX-import gebruikt ook `zip` en `simplexml`. Pushmeldingen gebruiken `curl`.

## Bestaande installatie

De eerste aanvraag werkt de bestaande database bij. Het databaseaccount heeft daarvoor CREATE en ALTER nodig. Een schone database is optioneel. Bij een upgrade van vóór 5.2.0 blijven bestaande quizzen gepubliceerd. Nieuwe quizzen beginnen als concept.

Bij een installatie die de migratie uit UI2 nog niet heeft uitgevoerd, wordt pauzeren eenmalig ingeschakeld voor bestaande quizzen. De applicatie onthoudt dat deze migratie is uitgevoerd. Een volgende update behoudt je keuze per quiz.

Voor ontbrekende Skyline-foto’s is er een apart mediapakket. Voor een lege vragenbank is er een apart pakket met SQL en de 100 foto's.

1. Maak een back-up van de websitebestanden en database en bewaar die buiten de publieke webroot.
2. Pak de ZIP uit bij je bestaande `index.php` en laat de programmabestanden overschrijven. Bewaar bestaande uploads en `application/config/sq_config.php` op hun huidige plek. Heb je zelf wijzigingen aangebracht in `application/config/config.php`, neem die dan over in het bijgewerkte bestand.
3. Open je bekende website-URL en log zo nodig opnieuw in. SavsoftQuiz herkent `sq_config.php` en gebruikt de bestaande database. De database wordt bij het openen automatisch bijgewerkt.

Krijg je na het bijwerken de installatiepagina te zien? Controleer of `application/config/sq_config.php` nog in de juiste map staat. Plaats zo nodig de configuratie uit je back-up terug.

## Taal, naam en e-mail na het bijwerken

1. Open **Settings → Server Settings → General**. Kies de standaardtaal en wijzig zo nodig de naam en tekst onder de naam. Een bestaande site zonder taalinstelling opent in Amerikaans Engels.
2. Open **Email**. Vul het afzenderadres en de ontvanger van het contactformulier in. Geef aan of de afzender antwoorden kan ontvangen.
3. Kies **PHP mail()** of **SMTP**. Gebruik voor SMTP de poort en versleuteling van je mailprovider, meestal STARTTLS op 587 of TLS bij verbinding op 465. Vul de SMTP-host en, indien nodig, gebruikersnaam en wachtwoord in. Kies HTML of platte tekst voor de uitgaande berichten.
4. Klik op **Save and Send Test Email** en controleer de ontvangst op je beheerdersadres. Schakel daarna **Require Email Code at Sign-in** in en sla op. Je meldt je opnieuw aan met de code uit je e-mail.
5. Stel indien gewenst **Geldigheid inlogcode en herstellink (minuten)** in op het tabblad **E-mail** en sla op. Kies 1 tot 60 minuten. De standaard is 10 minuten. De instelling geldt voor nieuw verstuurde inlogcodes en wachtwoordherstellinks. Gebruik `[valid_minutes]` in beide e-mails.
6. Bewerk de e-mails in het tabblad **Email**. Met de knoppen rechts van de editor voeg je tags toe. Gebruik `[reset_link]` voor de beveiligde wachtwoordreset en `[login_code]` voor de eenmalige code. De applicatie voegt de ingestelde afsluiting toe.

De onderwerpen en berichtteksten van inlogcodes, accountactivatie, wachtwoordherstel en quizresultaten volgen de gekozen sitetaal. Onder **Sjabloontaal** staat welke taal je bewerkt. Eigen tekst wordt per taal opgeslagen. Voor een taal zonder eigen versie gebruikt SavsoftQuiz het ingebouwde vertaalde sjabloon. Maak een veld leeg en sla op om de standaardvertaling voor dat veld te herstellen.

Bij een bestaande installatie blijven inlogcodes uit totdat een beheerder ze inschakelt. De oude Android-API met wachtwoordauthenticatie is dan niet beschikbaar zolang de website e-mailcodes verplicht stelt. Voor gebruik van het contactformulier logt de gebruiker in.

## Betalingen uitschakelen

Ga naar **Instellingen → Serverinstellingen → Algemeen**. Zet **Betalingen inschakelen** op **Uitgeschakeld** en klik op **Instellingen opslaan**. De site verbergt de betaalopties, prijzen, betaalgeschiedenis en omzet. Ook rechtstreekse betaalpagina’s en handmatige betaalacties zijn uitgeschakeld. De bestaande quiztoewijzingen gelden ook zonder betaalstap. Beheerders kunnen bestaande betaalde groepen nog toewijzen. Bestaande prijzen en transacties blijven bewaard voor wanneer je betalingen weer inschakelt.

## Schone installatie

1. Maak in DirectAdmin een **lege** MySQL- of MariaDB-database aan. Ken de databasegebruiker rechten toe om de tabellen aan te maken en te beheren.
2. Pak dezelfde ZIP uit in de gewenste map en open die website via HTTPS. De installatiepagina verschijnt automatisch als `sq_config.php` ontbreekt.
3. Open in DirectAdmin Bestandsbeheer het bestand `application/config/sq_setup_key.php`. Kopieer de 48 tekens achter `SavsoftQuiz setup key:` naar het veld **Setup Key** (in de Nederlandse wizard **Setup-sleutel**). De wizard maakt dat bestand bij het openen van de installatiepagina. PHP moet tijdens de installatie kunnen schrijven in `application/config`.
4. Controleer de website-URL. Gebruik de volledige URL inclusief eventuele submap. Kies de standaardtaal, naam en ondertitel. Vul de databasegegevens, beheerdersgegevens en e-mailinstellingen in. Verstuur zo nodig een testmail via de wizard en kies **SavsoftQuiz installeren**.
5. Log in met je zojuist gekozen e-mailadres en wachtwoord. Maak `img_upload/` en `upload/` schrijfbaar voor PHP als je bestanden gaat uploaden. Voor webcambeelden is ook `photo/` nodig.

De wizard maakt de tabellen en het beheerdersaccount, schrijft `sq_config.php` en verwijdert de eenmalige setup-sleutel. Voor een bestaande database met tabellen of views stopt de wizard vóór de import.

## Toegang tot bestanden

De ZIP laat je eigen `.htaccess` in de hoofdmap intact. Apache of LiteSpeed moet de meegeleverde regels in `application/`, `system/`, `database/`, `tools/` en `photo/` toepassen. Houd oude SQL-dumps, configuratiekopieën en ZIP-back-ups buiten de webroot.

## Inlogcode komt niet aan

Controleer eerst de spammap, het afzenderadres, de SMTP-poort en de verzendinstellingen van je hosting. Als je als site-eigenaar geen toegang meer hebt en de mailinstellingen in DirectAdmin moet herstellen, kun je in phpMyAdmin in de database van **deze site** tijdelijk de volgende instelling uitschakelen.

```sql
UPDATE savsoftquiz_setting
SET setting_value = 'false'
WHERE setting_name = 'Require_email_code';
```

Log opnieuw in, herstel de e-mailinstellingen, ontvang een testmail en schakel de inlogcodes opnieuw in.

## Terugzetten

Zet bij een rollback zowel de bestanden als de database uit je back-up terug. Oudere SavsoftQuiz-versies kunnen nieuw opgeslagen wachtwoordhashes mogelijk niet lezen.

## Problemen bij opstarten

SavsoftQuiz houdt PHP-foutdetails op een publieke installatie buiten beeld. Als de applicatie een opstartfout opvangt, verschijnt een foutreferentie. Zoek die referentie in DirectAdmin Bestandsbeheer onder `public_html/application/logs/sq-startup-JJJJ-MM-DD.php`. De logregel gaat ook naar het ingestelde PHP-foutlog. PHP moet in `application/logs` kunnen schrijven om het lokale bestand te maken.

Bij gebruik van de standaard sessieconfiguratie kan SavsoftQuiz terugvallen op `application/cache/sessions` wanneer de PHP-sessiemap onbruikbaar is. PHP moet dan in `application/cache` kunnen schrijven. Een bestaande werkende sessiemap uit PHP blijft in gebruik.

Verschijnt alleen een standaard HTTP 500 van de webserver, open dan in DirectAdmin **System Info & Files → Site Summary / Statistics / Logs → Error Log**. Laad de site opnieuw en kijk naar regels van dat moment. Een toegangslog toont de HTTP-status. Voor fouten die optreden voordat PHP start heb je het actuele webserverlog nodig.
