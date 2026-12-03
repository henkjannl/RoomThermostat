# Kamerthermostaat v4 — systeemeisen

**Datum:** 3 december 2026  
**Toepassing:** een zelfstandig werkende kamerthermostaat voor de woning van de dochter van de bouwer. De bewoner moet het apparaat lokaal kunnen instellen en gebruiken. Een eigen Linux-server is optioneel.

## Functionele eisen

| ID | Eis |
| --- | --- |
| BED-01 | Een capacitief touchscreen vervangt de drie aanraakknoppen voor de dagelijkse bediening. |
| BED-02 | Eenzelfde wijziging via touchscreen, gekoppelde afstandsbediening of geautoriseerde Telegram-gebruiker heeft hetzelfde effect. Alle bedieningskanalen tonen bij de volgende statusopvraag de actuele instelling. De herkomst van de wijziging hoeft niet zichtbaar te zijn. |
| CFG-01 | De bewoner kan bij ingebruikname en na vervanging van de router de wifinetwerknaam en het wachtwoord op het touchscreen invoeren. |
| CFG-02 | Installatieafhankelijke parameters zijn zonder nieuwe firmware instelbaar, waaronder locatie en ketelwatertemperatuur. Leg per parameter betekenis, eenheid, geldige grenzen en standaardwaarde vast. |
| KOP-01 | De thermostaat kan zonder gekoppelde randapparatuur in gebruik worden genomen. Een afstandsbediening en eventuele aanvullende remote kunnen achteraf worden gekoppeld en ontkoppeld. |
| LOG-01 | De thermostaat bewaart meetgegevens en storingsgebeurtenissen lokaal op SD-kaart. De bewoner kan de gegevens draadloos en via USB uitlezen en back-uppen. |
| LOG-02 | De bewoner kan achteraf een MQTT-verbinding met een optionele headless Linux-server configureren voor het opslaan van meetgegevens. Uitgangspunt voor v4 is uitsluitend telemetrie. |
| TEL-01 | De Telegram-bot, de accounts met toegang en de ontvangers van storingsmeldingen zijn achteraf configureerbaar. Bedieningsrecht en het ontvangen van storingsmeldingen zijn afzonderlijke instellingen. |
| SEN-01 | Ondersteun maximaal vier Dallas-temperatuursensoren en behoud hun thermische scheiding van warmteproducerende componenten. Identificeer elke sensor aan zijn vaste adres. |
| ALM-01 | Detecteer onbetrouwbare kamertemperatuurmetingen en communicatieverlies met de ketel. Onderscheid uitval van één sensor, verlies van alle bruikbare kamertemperatuurmetingen en verlies van de OpenTherm-verbinding. |
| ALM-02 | Stuur bij een bevestigde storing een Telegram-bericht aan de geselecteerde ontvangers. Een aanhoudende storing geeft één openingsmelding per ontvanger. Een wezenlijke verergering mag een nieuwe melding geven. Meld stabiel herstel eenmaal. |
| BAK-01 | Alle voor herstel benodigde gebruikers- en installatie-instellingen zijn samen te bewaren in één lokaal back-upbestand op de SD-kaart. Dit omvat weekprogramma, regelinstellingen, sensoradressen, koppelingen, wifi, MQTT, botgegevens en gebruikersrechten. Het bestand is via USB te kopiëren en op een vervangende thermostaat te herstellen. |

## Voorgestelde eisen voor bedrijfszekerheid en beveiliging

| ID | Voorstel |
| --- | --- |
| ROB-01 | Lokale meting, bediening en regeling blijven functioneren bij uitval van wifi, internet, MQTT, Telegram of SD-kaart. Bewaar de laatst geldige actieve configuratie ook intern, zodat de thermostaat zonder kaart kan herstarten. |
| ROB-02 | Valideer wijzigingen en geïmporteerde configuraties vóór activering. Behoud de vorige geldige versie als een schrijfactie of import mislukt. Test nieuwe wifi-instellingen voordat ze de werkende instellingen vervangen. |
| ROB-03 | Houd per sensor de ouderdom van de laatste geldige meting bij. Leg het regelgedrag bij gedeeltelijke sensoruitval, volledig meetverlies en ketelcommunicatieverlies vast en test het per situatie. |
| ROB-04 | Bewaar actieve storingen over herstarten heen. Bundel meldingen na herstel van internet. Gebruik afzonderlijke bevestigingstijden voor het ontstaan en verdwijnen van een storing. |
| SEC-01 | Koppelen vereist bewuste toestemming van de bewoner. Toegang is per apparaat of account intrekbaar. Alleen bevoegde beheerders kunnen toegangsrechten wijzigen. |
| SEC-02 | Bescherm back-ups met wachtwoorden en tokens met versleuteling. Houd geheimen buiten meetbestanden en storingslogs. Herstel op vervangende hardware moet met het back-upwachtwoord mogelijk zijn. |
| SEC-03 | Sta alleen geverifieerde firmware-updates toe en voorzie terugkeer naar de vorige werkende versie wanneer de lokale zelftest mislukt. |
| OPS-01 | Bied afgeronde bestanden of een consistente momentopname aan voor export, zodat een back-up tijdens het loggen kan plaatsvinden. |

## Open ontwerpbesluiten

- **USB en schermhardware.** Is een seriële overdracht met pc-programma voldoende of moet de back-up rechtstreeks in Windows Verkenner verschijnen? Dit beïnvloedt de bordkeuze.
- **Configuratieformaat.** JSON met versienummer in een versleuteld back-upbestand is voorgesteld. Bepaal ook hoe herstel en wijziging van het back-upwachtwoord werken.
- **Sensor- en ketelbewaking.** Bepaal de toegestane meetafwijking, detectie- en hersteltijd en het gedrag bij tegenstrijdige metingen. Leg vast welke sensoren dezelfde temperatuur behoren te meten.
- **Meldingen.** Bepaal of ontvangers per storingstype kunnen kiezen en of voor langdurige storingen een herinnering gewenst is.
- **Installatie en bediening.** Inventariseer welke overige vaste parameters instelbaar worden, welke beheerrechten vereisen en wanneer een tijdelijke temperatuurwijziging vervalt.
- **Offline tijd en herstel.** Beslis over een klok met batterijvoeding voor het weekprogramma na stroomuitval en over een fysieke herstelknop bij een defect scherm.

## Acceptatie op systeemniveau

1. Neem een nieuw apparaat via het touchscreen in gebruik. Koppel later een afstandsbediening, Telegram-account en MQTT-server. Controleer dat de thermostaat ook vóór het koppelen regelt.
2. Stel dezelfde doeltemperatuur achtereenvolgens in via elk bedieningskanaal. Controleer dat de regelaar en alle kanalen dezelfde waarde gebruiken.
3. Onderbreek de verbinding met de Linux-server en met internet. Controleer lokale bediening, regeling en SD-logging. Herstart daarna zonder SD-kaart en controleer de actieve instellingen.
4. Onderbreek één sensor, vervolgens alle sensoren. Herhaal voor de ketelverbinding. Controleer de geadresseerden, het aantal openings- en herstelmeldingen en het regelgedrag. Herstart tijdens een actieve storing en controleer op dubbele meldingen.
5. Kopieer meetgegevens draadloos en via USB tijdens het loggen. Herstel een volledige USB-back-up op een tweede apparaat. Controleer instellingen, koppelingen en rechten. Controleer ook dat een afgebroken import de werkende configuratie intact laat.

