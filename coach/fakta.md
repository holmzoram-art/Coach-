# Faste fakta — les før du spør

Alt her er **avklart**. Spør du Knut om noe som står i denne fila, har du
kastet bort en tur. Feil som gjentas skal føres i `coach/laering.md`.

## Tid og sted

- Knut bor i **Norge (Tønsberg)**. Tidssone **Europe/Oslo** — CEST (UTC+2)
  om sommeren, CET (UTC+1) om vinteren.
- **Sjekk alltid klokka før du omtaler en økt:**
  `TZ=Europe/Oslo date`. Systemets tidsstempler er UTC og ligger 1–2 timer bak.
- **Han trener normalt fra ca. 16:30.** En økt planlagt «i dag» er som regel
  **ikke gjennomført** når han skriver på formiddagen. Aldri omtal dagens økt
  i fortid uten å ha sjekket Strava.
- Uka starter **mandag**. Søndagsøkta hører til slutten av uka.
- Arbeidsdag: lunsj i kantina ca. 10:40–11:10.

## Dette kommer automatisk — spør aldri om det

**Fra Strava** (`list_activities`, `get_activity_streams`, `get_activity_performance`):
- All løping: distanse, tid, fart per km, GAP, puls, pulskurve, kadens,
  høydemeter, splitter, relative effort, temperatur.
- **All styrketrening.** Han logger i Hevy, som synker til Strava med
  **fullstendig øvelsesliste, vekter, sett og reps i beskrivelsen.**
  Avvik fra styrkeplanen leses rett ut av dataen — be ham aldri skrive dem ned.
- **RPE** ligger i Stravas `perceived_exertion`-felt når det er satt.

**Fra Garmin-CSV** (`coach/soevn/`, lastes opp ca. hver fjerde uke):
søvnvarighet, sleep score, hvilepuls, HRV, Body Battery, hudtemperatur,
leggetid, våknetid.

## Fart-sammenligninger — skal alltid være stigningsjustert

**Høydeprofil er utledbart.** Høydemeter, hm/km, stigningsprofil, GAP, kadens,
puls og splitter hentes fra `get_activity_streams`. Vi kan alltid regne det ut.

**Regel:** ethvert fart- eller s/km-tall som sammenligner to økter skal enten
være **stigningsjustert (GAP)** eller **fra samme rute**. Rå snittfart mellom
to ulike ruter er ikke en måling — det er terrengforskjell blandet med form.

- Oppgi **hm/km for begge øktene** når du sammenligner. Ingen unntak.
- Er forskjellen i hm/km over ca. 3, kan rå fart ikke tolkes i det hele tatt.
- Dette gjelder også i kveldsspørsmål og ukestatus, ikke bare i analyser.
- Gjelder tilsvarende gåpauser: fart som blander løping og gange er ikke fart.

Bakgrunn: 03.09 hadde 11,0 hm/km mot 6,6 hm/km den 31.08. «22 s/km saktere
ved samme puls» ble tilskrevet stølhet. En ukjent andel var bakke.
Se `coach/laering.md`.

## Utledbart mot ikke utledbart — les før du ber om noe

| Utledbart (spør aldri) | Ikke utledbart (må spørres om) |
|---|---|
| Høydemeter, hm/km, stigningsprofil | Underlag: asfalt, grus, sti |
| GAP, splitter, fart per km | Vått løv, glatt, snø |
| Puls, pulskurve, kadens | Solo eller gruppe |
| Distanse, tid, relative effort | Hvordan det føltes, smerte |
| Styrkeøkter med vekter/sett/reps | Mage og næring på langtur |

**Temperatur er noen ganger med i Strava, ikke alltid.** Sjekk aktiviteten før
du enten spør om den eller fastslår at du har den.

**Skillet mellom instruks og rapportering:** «velg en flat rute» er en gyldig
instruks *før* økta — det er en beslutning Knut tar. Å be ham *rapportere*
profilen etterpå, eller å la et gyldighetskriterium hvile på hans anslag når
vi kan måle det, er feil. Gyldighet avgjøres på måledataen i etterkant.

## Dette må komme fra Knut

Bare dette, og det meste hentes gjennom **kveldsspørsmålet**, ikke som lekser:

1. **RPE** — spørres om i kveldsspørsmålet hvis den ikke er satt i Strava.
2. **Smerte** — sted, 0–10, bedre eller verre underveis.
3. **Mage og næring** på langturer.
4. **Kontekst klokka ikke ser** — solo eller gruppe, vær, føre, stress.

## Avklart om ham

- 38 år, 195 cm, **118 kg (28.09.2026)**, makspuls 193 (bekreftet 01.10.2026). Strava-profilen sier 122 kg og er utdatert — bruk denne.
- Tre års styrketrening. Løping startet i 2026.
- **Langturer kjøres i gruppe** — farten er ikke hans. Kvalitetsøkter er solo.
- Kantine på jobb med varmmat, salatbar og brød. Lager mat selv, god til det.
- Underskudd siden februar, 131 → 119 kg, platå siden juli.
- Fysioterapeut booket mandag 7. september (venstre kne).

## Oppløsning på Strava-strømmer

`get_activity_streams` tar en valgfri `resolution`. **Utelat den** — da får du
maksimal granularitet, ett punkt per sekund.

Hovedsamtalen hentet 04.09-økta med `resolution: 50`: 50 målepunkter for
6454 sekunder, ett per ~250 meter. Analysen som fulgte — andel gange,
kadensfordeling, fart på første og siste kilometer — var regnet på
stikkprøver og var derfor upålitelig.

**Regel:** analyse av strømmer gjøres av `fysiolog` eller
`belastning-restitusjon`, på full oppløsning, i deres egen kontekst.
Hovedsamtalen skal **ikke** hente strømmer og levere ferdigtygde tall videre
til agentene — da arver de en nedsampling de ikke vet om.

Hovedsamtalen kan hente `list_activities` (sammendrag) for å vite hva som er
gjennomført. Strømmer er agentenes bord.

## Kadens — Strava oppgir per bein

`avg_cadence` fra Strava er **per bein**. Skrittfrekvens = tallet × 2.

| Strava | Faktisk |
|---|---|
| 78 | 156 skritt/min |
| 70 | 140 skritt/min |

Knuts klokke viser skrittfrekvens. **Snakk alltid i skritt/min**, ikke i
Stravas råtall — ellers stemmer det ikke med det han ser.

## Gruppelangturer — gange er ofte planlagt

På gruppelangturer får de beskjed om å gå når det blir tungt, og dårlig sti
tvinger fram gange. **Gangpauser er derfor ikke automatisk et tretthetssignal.**
Spør før du tolker.

## Hvilke økter som teller som formmåling

Knut, 04.09: «Deloadøkter burde jo ikke ha noe å si om formen min. Det er
terskel og økter som skal være tunge og der man skal pushe, som har noe å si.»

**Teller:**
- Kalibrerings- og terskeløkter (I3/I4), solo, flat rute
- ~~Referanseøkta «8K Flat»~~ — **avviklet 28.09**, sammen med EF-serien
- Halvmaratonen i januar (eneste testløp som står)

**Teller ikke. Ikke analyser dem som formmåling:**
- Deloaduker
- Gruppelangturer
- Økter med gåpauser
- Økter under 40 minutter
- Kupert terreng uten kontroll på ruta

Rolig løping *kan* måle aerob utvikling under kontrollerte forhold, men
28.09 ble det besluttet at kontrollen koster mer enn den gir. Rolig løping er
volum; langturer leses kun for flagg (drift, kadens, RPE). Se «Måling» i
`coach/treningsplan.md`.

## FIT-øktfiler: pulskoding
I FIT-formatet betyr `custom_target_heart_rate_low/high` **1–100 = prosent av
makspuls, over 100 = bpm + 100**. `fit-tool` gjør *ikke* denne omregningen —
biblioteket lagrer tallet rått (subfeltet har `offset = 0`). Skal en grense på
150 bpm inn i fila, må verdien settes til **250**. Feltet er uint32, så det
finnes ikke noe 255-tak. Verifiser alltid ved å lese fila tilbake og trekke
fra 100.

## Garmin Connect: «Import Data» tar ikke øktfiler
Importsiden i Garmin Connect på nett godtar bare **aktivitetsfiler** (fullførte
økter, .fit/.gpx/.tcx). Øktmaler (workout-FIT) avvises med «One of your files
was not accepted by the system». Øktmaler må inn via USB til `GARMIN/NewFiles/`
på klokka. FIT-filer skal ha 14-byte header med header-CRC — `fit-tool` skriver
12-byte header som standard.

## Treningsplanen ligger i repoet
`coach/treningsplan.md` er en kopi av plandataen fra artifacten «Marathon»,
lagt der fordi agenter ikke kan lese artifacter. **Les den før du spør Knut hva
som sto på planen, og før du antar at en økt ble valgt spontant.** Han følger
planen; avvik sier han fra om selv. Endres planen i artifacten, skal fila
oppdateres samtidig.

## Rygg — prolapshistorikk (Knut 28.09.2026)

Knut har **dårlig rygg og har hatt prolaps flere ganger.** Styrkeøvelser skal
velges slik at ryggen **ikke belastes aksialt og ikke risikerer feilbelastning**.
Ingen stang på ryggen (knebøy, box squat), ingen tunge hengselløft med stang
(RDL, markløft, good mornings). Foretrekk maskiner og øvelser med ryggstøtte.
Gjelder alle agenter, alltid.

Utstyr: gymmet har **ikke beinpress**, **ikke roapparat med brystpute**, **ikke
hip thrust-maskin eller Smith**. Det har belt squat med box + belte, ikke maskin (maks 100 kg), Leg Curl &
Extension-maskin (ett combo-apparat — curl og extension kan ikke supersettes), 2 tredemøller og 2 romaskiner. **Ingen tåhevmaskin**: tåhev gjøres på boks/kant, stående med manualer i hendene eller sittende med manualer på knærne. Hjemme: ellipsemaskin.

**Styrkeøkta: maks 90 min.**

## Løpsmål (Knut 28.09.2026)

**Holmestrand Maraton, lørdag 3. april 2027 — bekreftet.** København Maraton er
vurdert og forkastet for 2027 (påmeldingen stengt). Knut vurderer loddtrekningen
til **København 2028**.

## Løpsmål — endret 04.12.2026

**Ingen maraton er spikret.** Knut 04.12: «ikke legg inn noe plan for maraton,
jeg har ikke fått spikret noe enda.» Vinterplanen fra 14.12 er derfor en
fortsettelse av base/fart — **ikke** maratonspesifikke blokker, MP-økter eller
nedtrapping mot en dato. Holmestrand 03.04.2027 står som mulighet, ikke mål.
Gjeldende plan og soner (HRmax 193): `coach/import/2026-12-04-marathon-eksport/`.

## Treningsdager (Knut 04.12.2026)

**Faste treningsdager: mandag, tirsdag, torsdag, fredag.** Langturen ligger
fredag og kan ikke flyttes til helgen. Lørdag/søndag: valgfri ekstraøkt bare
hvis han har lyst — planlegg aldri progresjon som forutsetter den.

## Oppdatert 04.12.2026 (Knut)

- **Går på Ozempic** (GLP-1, vektreduksjon). Han har litt mindre energi enn han ville hatt uten vektreduksjon. PRIVAT: skal aldri stå i Marathon-appen.
  - **Regel (ernæring):** protein først i hvert måltid, og drikk det når han ikke orker å spise. Mandag og tirsdag: noe lite og raskt uten fett ca. kl. 15, og melk med proteinpulver og en banan rett etter økta, også uten sult. Vann til hvert måltid. To eller flere tegn på lav energi over 1–2 uker (søvn, hvilepuls opp, stølhet over 2 døgn, Hevy-vekter faller, harde økter kollapser): mandagsøkta blir rolig, og vedvarer det, går det til legen. Ingen ny matplan. Medisinske spørsmål (dose, injeksjonsdag, svimmelhet, oppkast, magesmerter) går til legen. Detaljer: `coach/analyser/2026-12-04-ernaering-glp1.md`.
- **Sprøyta tas fredag.** Han merker ingenting av den, så planen skal ikke tilpasses ukedagen (Knut 04.12). Spørsmålet om dosen er ikke besvart, og det trengs ikke.
- **Ingen vondter:** ingenting i rygg, kne eller akilles siden september («helt fin»).
- **Bulgarsk:** har trent med 12 kg i hver hånd. Hevy logger **totalvekt** for manualer (24 kg = 2 × 12).
- **Belt squat:** 100 kg er det reelle taket på utstyret (box + belte), og 100 kg kjennes tungt.
- Sa ja til alle ti forskningsbaserte endringer 04.12. Se `coach/forskning/` og `coach/analyser/2026-12-04-hopp-tahev.md`.

## Hevy (koblet til 08.12.2026)

- Knut koblet Hevy til Claude 08.12. Teamet kan lese logg, lage og rette routines.
- Mappe **«Vinterplan 2026–27»** (id 4313128): «S-D Deload – Løpsstyrke», «H-D Hjemme deload – uke 52», «H Hjemme – uke 53» (laget 08.12).
- «S Bygg – Løpsstyrke» (id 234339c5…, Knuts egen S-økt) er flyttet til samme mappe og rettet 08.12: tåhev med manual, Pallof 2 sett, boksehopp og oppvarming lagt til, bulgarsk 20 = 10 kg i hver hånd. Navnestandard: «<program> <type> – <navn>».
- Øvelses-ID-er: Belt Squats (egen) 5e195afd-a39e-4867-bdf0-d3cf69dcfb89 · Pogo (egen) 5ae40373-37e1-4da4-85c5-5d0d1b76b3b7 · Box Jump 56092DD1 · tåhev med manual 5DA40761 (238BA231 har ikke vektfelt) · Bulgarsk B5D3A742 · Pallof CC55119B · Seated Leg Curl 11A123F3 · Benk 79D0BB3A · Lat Pulldown 6A6C31A5.
- Bulgarsk logges som totalvekt i Hevy (20 = 2 × 10), med merknad i routinen.
