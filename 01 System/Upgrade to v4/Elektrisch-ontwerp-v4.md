# Kamerthermostaat v4 — elektrisch ontwerp

Ontwerpnotitie voor KiCad · 3 december 2026 · concept voor de eerste print

## Actueel KiCad-project · revisie 0.3

Open [RoomThermostat-v4.kicad_pro](<../../04 Electrical/Interconnect PCB for v4/RoomThermostat-v4/RoomThermostat-v4.kicad_pro>). Blad 1 bevat de sensoren en de OpenTherm-zendontvanger. Blad 2 bevat de optionele laadvoeding. Het printbestand bevat de gekoppelde componenten en netten voor de layout. De printomtrek, definitieve plaatsing en koperbanen volgen na mechanische inpassing. Gebruik de projectmap `Productiedata` voor de vrijgegeven revisies.

### Aansluiting van de Waveshare V2

Op de [lokale fabrikantentekening](<../../07 Readonly/Waveshare ESP32-S3-Touch-LCD-3.5/ESP32-S3-Touch-LCD-3.5_Rev2.0.pdf>) loopt de voedingslijn van USB-C J5 via ferrietkraal L9 naar C91, J8-1 en VBUS van de AXP2101. De aanduiding met apostrof (VBUS') hoort bij de connectorzijde. L9 geleidt gelijkstroom in beide richtingen. De enkele LiPo-cel blijft aangesloten op J7, met plus op pen 1 en min op pen 2. Kies een beveiligde cel en stel laadspanning en stromen in volgens het celgegevensblad.

| Uitvoering | Montage en kabel |
|---|---|
| Alleen USB, oorspronkelijke module | Laat L9 zitten, J4 los en R13/R14 onbezet. USB, regeling en acculader werken via de bestaande module. |
| Laden uit OpenTherm met dezelfde USB-datapoort | Verwijder L9 op de module. Verbind de **J5-zijde** van de vrijgekomen soldeerpositie met J4-1 (USB_IN), J8-1 met J4-2 (WS_IN) en J8-29 met J4-3 (GND). Verifieer spanningsloos welke pad naar J5 loopt en dat de beide voedingsnetten gescheiden zijn. J4 is nu ook voor USB-bedrijf nodig. |
| Signaalkabel J1 | J1-1 → J8-31 (3,3 V), J1-2 → J8-29 (massa), J1-3 → J8-15 (GPIO17, zenden), J1-4 → J8-17 (GPIO18, ontvangen), J1-5 → J8-6 (GPIO21, Dallas). Deze drie signalen delen functies met de camera. Laat de camera ongeplaatst. GPIO4 is de interrupt van de I/O-uitbreider, met de aanraakinterrupt op EXIO2. |

### Werking van het laadpad

- **Ketelzijde.** R14 verbindt de aftakking met de gelijkrichtbrug. R15/R16 en U5 (TL431) beginnen Q2 aan te sturen bij ongeveer 14,95 V achter de brug. Bij hoge busspanning laadt de stroom via Q2, R19 en D14 de lokale buffer C1. D14 blokkeert terugontlading tijdens lage zendniveaus. De buffer en U6 hebben hun primaire retour op de collector van Q1, vóór R7/R8. Daardoor loopt de hoofdstroom van de aftakking door de bestaande ontvangerschakeling. De stroom door de drempelschakeling zelf loopt naar GND1 en moet worden meegenomen bij het meten van de ontvangstdrempel.
- **Isolatie en omzetting.** U6 (LT8301) en T1 (Würth 750313974) leveren nominaal 5 V op TP1 ten opzichte van TP2. De twee secundaire wikkelingen staan parallel met dezelfde polariteit. R23 geeft circa 6,2 mA minimumlast. C8 van 2.200 µF buffert op de geïsoleerde zijde. De vermogenstrap kan al kort actief worden op hoge databits. Alleen langdurig hoog rustniveau biedt het beoogde laadvermogen. [LT8301, referentieschakeling p. 1](https://www.analog.com/media/en/technical-documentation/data-sheets/LT8301.pdf) · [T1, wikkelingen en landpatroon p. 1](https://www.we-online.com/components/products/datasheet/750313974.pdf)
- **Bronkeuze.** R13 verbindt de gecontroleerde uitgang met ingang 2 van U7. Ingang 1 van de TPS2116 krijgt USB-prioriteit via R24/R25, met een nominale omschakeldrempel van 4,01 V. De uitgang gaat naar de bestaande AXP2101. De USB-datalijnen blijven rechtstreeks op de Waveshare. [TPS2116, prioriteitsmodus](https://www.ti.com/lit/ds/symlink/tps2116.pdf)

### Wat kan de accu werkelijk ontvangen?

De 306 mW uit de OpenTherm-specificatie is het product van 17 mA en 18 V aan de bus tijdens hoge ruststand. Voorbeeld voor deze specifieke schakeling: bij 10 V op de ingang van de flyback en gemiddeld 15 mA beschikbaar voor de flyback is het primaire vermogen 150 mW. Bij **aangenomen** 70% rendement blijft na de 31 mW minimumlast circa 74 mW over, of 15 mA bij 5 V voor **module en lader samen**. Als scherm, wifi en overige elektronica gemiddeld meer vragen, ontlaadt de accu. Dit rekenpunt is een hypothese voor de prototypeproef.

De AXP2101 test een nieuwe bron met typisch 30 mA. Bij 15 mA extra vraag kan C8 theoretisch circa 73 ms overbruggen bij 0,5 V spanningsval. Controleer bronherkenning, werkelijke inschakelduur en herhaald opstarten op de werkbank. Stel vóór USB-overname de voorlaad- en snellaadstroom passend bij de cel in (25 mA als eerste proefwaarde als de cel dat toestaat), stel de ingangsspanningsregeling bijvoorbeeld op 4,52 V en controleer VBUS_GOOD. De laagste programmeerbare ingangsstroomlimiet van 100 mA ligt boven het busbudget. [AXP2101, voeding en laadinstellingen](https://files.waveshare.com/wiki/common/X-power-AXP2101_SWcharge_V1.0.pdf)

### Meten vóór vrijgave

1. Begin met R13 en R14 open. Start via USB en controleer de terugweg van de bronkeuze. Onderhandel Smart Power vanuit lage vermogensstand. ID2 bit 0 moet zijn bevestigd. Wacht minstens 20 ms na het laatste bericht, schakel naar het hoge spanningsniveau en controleer of de ketel binnen 3–7 ms naar hoge stroom gaat. Val terug naar laag als die reactie uitblijft. De firmware moet de bijbehorende omkering van de signaalinterpretatie ondersteunen. [OpenTherm v4.2, §3.4.2](https://github.com/rvdbreemen/OTGW-firmware/blob/dev/docs/opentherm%20specification/OpenTherm-Protocol-Specification-v4.2.md)
2. Plaats eerst alleen R14. Meet differentieel op J2 bij lege en geladen C1/C8, tijdens het onderhandelen en bij belastingsprongen op TP1. Controleer hoog 15–18 V, laag maximaal 8 V, flankduur maximaal 50 µs en foutloze berichten in beide richtingen. Meet ook de stroom waarbij de ontvangst omslaat (11,5–14,5 mA). Controleer op oscillatie van U5/Q2, overspanning op U6-SW (absolute grens 65 V) en herhaald afschakelen van U6 bij te zware belasting.
3. Meet de belastingskarakteristiek van TP1. Controleer dat de uitgang ook bij lege buffer, wegnemen van belasting en terugkeer van USB binnen de 5,5 V-grens van U7 en de AXP2101 blijft. Plaats pas daarna R13. Controleer terugvoeding naar J5, USB-data, bronwisseling zonder reset en het herkennen van de zwakke bron door de AXP2101.
4. Meet met een deels geladen accu de getekende accustroom aan J7 over een representatieve dag met wifi, SD en normaal schermgebruik. Integreer de stroom over de tijd. Een positieve nettolading zonder USB, met correcte ketelcommunicatie, is het acceptatiecriterium. De ketel van de uiteindelijke installatie en de werkelijke firmware bepalen het resultaat.

## Voeding en USB

De USB-poort op de Waveshare-module moet met gesloten behuizing bereikbaar zijn voor voeding, het uitlezen van meetgegevens en het kopiëren van de instellingenback-up. Dit sluit aan op LOG-01 en BAK-01 in [Requirements-v4.md](Requirements-v4.md). Of de bestandsoverdracht via een serieel programma of via Windows Verkenner loopt, staat nog open.

De eerste print moet met uitsluitend USB-voeding de ketel via OpenTherm kunnen aansturen. Voorzie op dezelfde print een optioneel voedingspad uit de tweedraads OpenTherm-bus. Een koude start via USB is toegestaan. Na het opstarten kan de USB-kabel los zodra de ketel de benodigde vermogensstand heeft bevestigd en de busvoeding stabiel is.

| Aangesloten bronnen | Beoogd gedrag |
|---|---|
| Alleen USB | De Waveshare start op. Met een aangesloten ketel werkt de OpenTherm-communicatie ook als de optionele voedingstrap onbezet is. |
| USB en OpenTherm | Voorgestelde bronprioriteit is USB. De datapoort werkt en terugstroom naar de pc of de andere voedingsbron is geblokkeerd. |
| USB wordt losgenomen | De gereguleerde OpenTherm-voeding neemt de belasting over zonder reset, mits de ketel en voedingstrap voldoende vermogen leveren. |
| Alleen OpenTherm na volledige spanningsuitval | Zelfstandige koude start is een open systeemeis. Een geslaagde overname na starten via USB bewijst dit gedrag nog niet. |

## Uitwerking in KiCad

1. Controleer het fabrikantenschema van het gekozen Waveshare-type en de bordrevisie. Volg USB-VBUS vanaf de connector tot aan de interne voedingsrail en de externe voedingspin. Leg de aanwezige terugstroomblokkering, voedingsspanningen en eventuele verbinding tussen USB-massa en de ketelinterface vast.
2. Selecteer de bronnen op een punt waar beide voedingspaden door de terugstroombeveiliging lopen. Als USB-VBUS direct op de externe voedingspin uitkomt, kan een keuzeschakelaar op alleen de draagprint dit pad niet onderbreken. Los dat op vóór het vastleggen van de pinbezetting. De USB-datalijnen blijven op de Waveshare aangesloten.
3. Ontwerp de optionele OpenTherm-voedingstrap samen met de zendontvanger. De belasting en het laden van de buffer moeten de spannings- en stroommodulatie van de bus respecteren. Behoud de beoogde galvanische scheiding als de gekozen ketelinterface die toepast. Controleer dat ook met een aangesloten USB-kabel.
4. Reserveer een 0Ω-seriebrug (werknaam R_OT) tussen de gereguleerde uitgang van de optionele voedingstrap en de bronkeuze. Met open brug kan de uitgang afzonderlijk worden belast. Reserveer meetpunten op die uitgang en op de systeemvoeding, met elk een passende massareferentie.
5. Een mogelijke bronkeuzeschakelaar is de TI TPS2116, met automatische prioriteit en terugstroomblokkering. Beide ingangen vereisen 1,6–5,5 V. Sluit de OpenTherm-zijde daarom aan ná spanningsregeling. Definitieve keuze volgt na controle van de Waveshare en meting van de belasting.

## Vermogensbudget en verificatie

OpenTherm v4.2, §3.4.2, noemt voor een bus in rust 40 mW in de lage, 136 mW in de middelste en 306 mW in de hoge vermogensstand. Dit zijn waarden aan de buszijde onder de in de specificatie genoemde condities. Het bruikbare vermogen hangt onder meer af van de ketel, het verkeer en de omzettingsverliezen. De hogere standen vereisen communicatie met de ketel. Een buffer kan kortstondige pieken opvangen. Voor continu bedrijf moet ook het gemiddelde verbruik binnen het budget vallen.

| Proef | Acceptatiecriterium |
|---|---|
| USB-bedrijf met de optionele voedingstrap onbezet | De thermostaat start, wisselt berichten uit met de ketel en geeft via de externe USB-poort toegang tot meetgegevens en back-up. |
| OpenTherm-uitgang belasten met R_OT open en USB aangesloten | Leg per ondersteunde vermogensstand spanning en bruikbare uitgangsstroom vast. Controleer dat ketelberichten betrouwbaar blijven tijdens belastingwisselingen. |
| USB losnemen na opstarten en opnieuw aansluiten | Meet de systeemrail tijdens wifi-verkeer, schermverlichting en schrijven naar SD. De spanning blijft binnen de grenzen van de module. Er treedt geen reset op, logging loopt door en USB-uitlezing werkt na opnieuw aansluiten. |
| Terugvoeding controleren | Meet bij elke afzonderlijke bron en bij beide bronnen samen. Controleer de stroomrichting en toets de terugstroom naar de inactieve ingang aan de lekstroomspecificatie van het gekozen circuit. |
| Volledige spanningsuitval | Als zelfstandig herstel vereist is, test dan met lege buffer en zonder USB-kabel of de thermostaat start, de ketel bereikt en de regeling hervat. |

## Aanraakscherm

Gebruik de touch-interrupt om een aanraking te signaleren. Daardoor kan periodiek uitlezen tijdens inactiviteit vervallen. Verifieer pin, spanningsniveau en benodigde pull-up op het gekozen Waveshare-schema. De hierboven beschreven 0Ω-brug hoort bij de optionele OpenTherm-voeding.

## Bronnen

- [OpenTherm Protocol Specification v4.2, §3.4.2, Smart Power](https://github.com/rvdbreemen/OTGW-firmware/blob/dev/docs/opentherm%20specification/OpenTherm-Protocol-Specification-v4.2.md)
- [Texas Instruments, TPS2116, gegevensblad](https://www.ti.com/lit/ds/symlink/tps2116.pdf)

## Uitwerking in schemarevisie 0.2

Het werkschema van revisie 0.2 is [RoomThermostat-v4-rev02.kicad_sch](<../../04 Electrical/Interconnect PCB for v4/RoomThermostat-v4-rev02.kicad_sch>). De module is de Waveshare ESP32-S3-Touch-LCD-3.5 revisie 2.0. De AXP2101 op de module verzorgt het laden van de eencellige accu uit USB. Kies de laadspanning en laadstroom op basis van de gekozen cel en controleer de polariteit aan de accustekker. De vijfaderige modulekabel voert alleen 3,3 V uit de module, massa en drie signalen. De gereguleerde ketelvoeding en bronkeuze zijn nog open ontwerpwerk. R13 blijft onbezet.

| Meetpunt | Referentie | Meting bij USB-bedrijf met aangesloten ketel |
|---|---|---|
| TP5 | TP6 | Spanning direct achter de gelijkrichtbrug D7–D10. Meet beide zendniveaus tijdens een verzoek. |
| TP7 | TP2 | Uitgaand digitaal signaal van J1-3 naar de zendoptocoupler. Vergelijk met het verzoek op TP5. |
| TP8 | TP2 | Ontvangen digitaal signaal op J1-4. Decodeer het antwoord van de ketel en vergelijk het met het verzonden verzoek. |

TP6 is de retour aan de ketelzijde. TP2 is de modulemassa. Gebruik voor gelijktijdige metingen over de scheidingsgrens een geïsoleerd differentieelkanaal aan de ketelzijde. Gemeenschappelijke massaklemmen zouden beide zijden doorverbinden.

[Fabrikantenschema Waveshare revisie 2.0, blokken POWER, BAT en PinOut](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-3.5/ESP32-S3-Touch-LCD-3.5_Rev2.0.pdf)
