# Hallpartner – e-postmigrering 2026-12-08

## Produktionscheckpoint
- Webbplats: publicerad statisk version med utgångspunkt i `6e3dbf9bd21cbe6306831a7c094713782934e689`.
- Aktiv privat formulärmottagare: `6e28187b8f73293bd02f96004c63c8c4537c0d48`.
- Den publika API-ingången använder HP_LEAD_PRIVATE_DIR och den aktiva mottagarens config.local.php länkar till `/home/s188354/hallpartner-leads/shared/config.local.php`.
- Privat konfiguration: behörighet 600, utanför public_html. Inga lösenord i Git.

## Verifierade produktionsinställningar
| Fält | Värde |
|---|---|
| smtp_host | mail.inleed.com |
| smtp_port | 465 (implicit TLS) |
| smtp_username | info@hallpartner.se |
| smtp_from | info@hallpartner.se |
| recipient | info@hallpartner.se |
| contact_recipient | info@hallpartner.se |

SMTP-lösenordet hämtas från lösenordshanteraren och anges enbart i den privata serverkonfigurationen. Exempelkonfigurationen ska förbli avstängd som standard.

Båda formulären och kundbekräftelserna testades i produktion efter lösenordsbyte enligt operatören. Gmail visade SPF, DKIM och DMARC PASS. Offertkontot hos Inleed ersattes av vidarebefordran till info@; den testades efter borttagning av brevlådan. Ingen automatisk flytt av nya offertförfrågningar från inkorgen.

## Migrering
- info@: 2881 mejl, 31 mappar, 0 fel.
- offert@: 35 mejl från Beebyte; 24 matchade offertförfrågningar kopierades till info@. 38 mejl arkiverades från Inleeds offertkonto under Arkiv – offertkonto.
- MX ompekat till ns15.inleed.net. Loopia accepterade namnserverbyte till Inleed; publik delegering återstod att verifiera vid checkpoint.
- Beebyte behålls tills delegering, klientkonfiguration, kvarvarande historik och avvecklingskontroller är klara.

## Releasegrind
Den statiska webbplatsen och den privata PHP-backenden kommer från olika Git-linjer. Denna gren utgår från webbplatsens publicerade commit; den är inte en komplett reproduktion av den aktiva PHP-backenden. Ändringarna på tacksidan speglar produktionshotfixen. Exempelkonfigurationen beskriver SMTP men är inte en ersättning för den aktiva privata konfigurationen.
Ingen generell publicering eller merge till main innan backendlinjen har integrerats och granskats. Verifiera båda formulärens mottagare, Reply-To, kundbekräftelser, validering, rate limiting, HTML-mallar och releaseverktyg utan verkliga kundutskick i testmiljön. Bevara privata filer och portal vid publicering.

Frivilligt meddelandefält och frivilligt halltypsval är separata framtida ändringar.
