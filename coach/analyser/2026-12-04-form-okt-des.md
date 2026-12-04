# Formutvikling 28.09–04.12.2026

Skrevet 04.12.2026 av `fysiolog`, før vinterplanen (blokk 1 fra 14.12).

**Gjeldende plan:** `coach/import/2026-12-04-marathon-eksport/treningsplan.json`
(revisjon 7, 05.10). `coach/treningsplan.md` er utdatert fra uke 41.
**Soner: HRmax 193:** I1 120–138 · I2 139–158 · I3 159–167 · I4 168–177 (nedre I4 168–173,
tak 175) · I5 178–193. Alle sonenavn under er fra denne modellen (HRmax 193), med mindre
noe annet står.

**Metode:** strømmer i full oppløsning (ingen `resolution`). GAP etter Minetti (2002),
høyde glattet ±8 s, gradient over 20 m. Skriptet reproduserer septembertallene
eksakt (14.09: GAP 6:04,2, 2,80 hm/km, +0,8 s/km; 07.09: GAP 5:54,0, 4,65 hm/km, +1,8 s/km).
Pulsen er optisk og bærer ±3–5 slag.

> **Kort:**
> 1. I3 utendørs: **bedre med ca. 8 s/km ved samme puls fra september til 19.10** `[foreløpig]`.
>    Etter 19.10 finnes det ingen sammenlignbare data. Hvordan formen står nå: `[for tidlig]`.
> 2. **Ingen tur over 87 min siden 11.09, og ingen over 60 min etter 02.10.** 22 km har ikke grunnlag.
> 3. Pulssonene står. HRmax 193 er ikke motbevist (høyeste målte 189).
> 4. Maratonfart nå: **7:35–7:55/km** `[foreløpig]`. Kapasiteten er det ikke noe galt med; det som begrenser er utholdenheten.

---

## 0. Hva Strava viser — perioden er tynnere enn planen

| Uke | Plan (eksport) | Løpt i Strava | km |
|---|---|---|---|
| 40 (28.09–04.10) deload | 5 km+strides, 35 min I1, 90 min langtur | 28.09 5,0+1,2 · 01.10 4,9 · **02.10 11,6 (86,6 min)** | 22,6 |
| 41 | 2×12 I3, 40 min I2+stigning, 90 min langtur, 30 min | 05.10 2×12 · **09.10 (fre) 6×3 min på bane** | 13,8 |
| 42 | 6×3 nedre I4, 40 min, 95 min langtur, 30 min | 12.10 6×3 · 15.10 47 min rolig · (fre 16.10 styrke, overkropp) | 12,9 |
| 43 | 3×10 I3, 40 min+stigning, 100 min langtur, 30 min | 19.10 3×10 · 20.10 57 min+6 stigning · 23.10 48 min · **24.10 parkrun** | 25,7 |
| 44 deload | 35/30 min I1, 65 min langtur | 26.10 4,6 · 29.10 4,6 · 30.10 2,8 (Nesbyen) · 31.10 fjelltur 12,4 km | 12,0 |
| 45 | 5×4 nedre I4, 40 min, 90 min langtur, 30 min | 02.11 5×4 · **05.11 1,83 km, 11 min — stoppet?** | 9,1 |
| 46 | 2×15 I3, … 95 min langtur | **ingenting** (heller ikke styrke) | 0 |
| 47 | 6×3 nedre I4, … 100 min langtur | 19.11 33 min | 4,6 |
| 48 deload | 35/30 min I1, 65 min langtur | 23.11 5,9 · 26.11 4,6 · 27.11 5,1 | 15,5 |
| 49 | 2×15 I3 → mølle 4×6 | 30.11 mølle 4×6 (klokkedistanse 3,57 km, ubrukelig) · 03.12 padel | — |

**Det er et hull fra 06.11 til 18.11: 13 dager uten løping eller styrke.** Økta 05.11 endte etter 11 min.
Eksporten sier selv at «aktivitetslisten kan være ufullstendig». Hvorfor hullet er der, og om
langturer er logget et annet sted, går ikke fram av dataen. **Det må spørres om, ikke antas.**

---

## 1. Formkurve — mandagens I3, utendørs

Fire sammenlignbare økter, alle på samme flate område (Tønsberg, TFIK-terskelrunden).
Alle fire har GAP-korreksjon mellom −0,2 og +3,4 s/km, altså innenfor 5 s/km av hverandre.
Rå- og GAP-differanse forteller derfor det samme.

**Alt I3-arbeid:**

| Økt | Struktur | min | hm/km | GAP-korr | GAP | Snittpuls | Kadens | EF (×10⁻³) |
|---|---|---|---|---|---|---|---|---|
| 07.09 | 20 min sammenhengende | 20,0 | 4,65 | +1,8 | 5:54,0 | 165,1 | 161 | 17,11 |
| 14.09 | 24 min sammenhengende | 24,1 | 2,80 | +0,8 | 6:04,2 | 163,2 | 163 | 16,83 |
| 05.10 | 2×12, 3 min jogg | 24,1 | 3,99 | +1,7 | 5:53,9 | 163,9 | 164 | 17,24 |
| 19.10 | 3×10, 3 min jogg | 30,0 | 3,10 | +1,1 | 5:47,4 | 164,2 | 167 | 17,53 |

**Omregnet til fart ved puls 164 (via EF):** 07.09 5:56 · 14.09 6:02 · 05.10 5:54 · **19.10 5:48**.

**Matchet vindu, minutt 3–10 i første drag** (uthvilt, etter at pulsen har stabilisert seg):

| Økt | hm/km | korr | GAP | Puls | EF |
|---|---|---|---|---|---|
| 07.09 | 4,69 | +2,2 | 5:54,5 | 165,2 | 17,08 |
| 14.09 | 2,85 | +0,7 | 5:58,9 | 163,3 | 17,06 |
| 05.10 | 3,49 | −0,2 | 5:52,4 | 163,9 | 17,32 |
| 19.10 | 3,35 | +2,4 | 5:39,8 | 167,6 | 17,56 |

**Retning: bedre.** EF +2,5 % fra 07.09 til 19.10 (+4,2 % mot 14.09), og ca. 8 s/km raskere ved puls 164.
Det matchede vinduet gir det samme (+2,9 %).

**Forbehold som trekker ned:**
- 05.10 og 19.10 var drag med pause, mens septemberøktene var sammenhengende. Det favoriserer oktober.
  Ser man bort fra de første 2 min i hvert drag, krymper forbedringen til +1,4 % mot 07.09.
- 19.10 startet for hardt: GAP 5:28 de første 10 min, og 40 % av første drag lå i nedre I4.
  Farten innad i økta falt fra 5:28 til 6:05 ved samme puls. Innad i én økt varierer fart ved
  gitt puls altså mer enn forskjellen mellom øktene.
- **Kurven stopper 19.10.** 09.11 (2×15) finnes ikke i Strava. 30.11 gikk på mølle uten brukbar
  fart (se 5). Etter 19.10 kom 13 dager uten trening, og de rolige turene etterpå ligger høyt i puls (se 4).

**Konfidens:** retning til 19.10 `[foreløpig]` (4 punkter over 6 uker, ulik struktur).
Formen i dag `[for tidlig]`: det finnes ingen sammenlignbar økt de siste 6,5 ukene.

### Gjentatte I4-økter (bane, flatt)
| Økt | hm/km | korr | GAP (6 drag samlet) | Snittpuls i drag | Puls siste 60 s |
|---|---|---|---|---|---|
| 09.10 6×3 | 0,00 | 0,0 | 5:15,1 | 164,5 | 171–173 |
| 12.10 6×3 | 0,17 | +0,1 | 5:01,9 | 163,8 | 170–174 |

Ved samme puls gikk 12.10 13 s/km raskere enn 09.10. Det var tre dager mellom øktene, så forskjellen er dagsform og ikke formutvikling.
**Første ekte gjentak av 5×4 blir 07.12 mot 02.11**, men bare hvis økta går ute på banen.

---

## 2. Langturene — pulsdrift og kadens

**Bare én tur over 60 min i perioden: 02.10, 11,57 km, 86,6 min** (deload, planlagt 90 min I2).

| | 1. halvdel | 2. halvdel |
|---|---|---|
| hm/km | 9,44 | 11,30 |
| GAP-korr | +0,7 | +8,8 |
| GAP | 7:27,1 | 7:22,1 |
| Puls | 140,7 | 148,0 |
| EF | 15,90 | 15,28 |

- **Pa:HR 3,9 %** (4,0 % uten de første 10 min). Det er under 5 %, så turen var innenfor evne.
- **Løpekadens** (sekunder med kadens ≥ 130) per tredjedel: 155 → 157 → **159 spm**. Den falt ikke, og det er ingen tegn til muskulær tretthet.
- **Gange/stopp:** 13,6 min totalt, hvorav 6,6 min i siste tredjedel (12,1 hm/km). Hvorfor han gikk vet vi ikke (gruppe eller bakke?). Snittfarten blander løping og gange.
- Siste tredjedel: snittpuls 149,7 under løping, 76 s over 158 (taket for I2).

**Tåler han 22 km nå? Det finnes ikke data som sier ja.**
- Lengste tur siden 11.09 (16,0 km) er 11,6 km (02.10).
- Ingen tur over 60 min på 9 uker. Fredagene som skulle vært langtur ble intervaller (09.10),
  styrke (16.10), 48 min (23.10), 2,8 km (30.10), ingenting (06., 13. og 20.11) og 37 min (27.11).
- Etter prinsippet i `vinterlop.md` regel 7 (siste faktisk løpte + maks 2 km) er et forsvarlig
  utgangspunkt ca. **13–14 km / 100–110 min**, ikke 22 km.
  02.10 viser at 90 min i I2 går fint: drift 3,9 %, kadensen stabil.

---

## 3. Sonene

### HRmax
Høyeste målte i perioden: **189** (30.11, mølle, i et sluttrykk med kadens 182; stigningen ser
ekte ut og ikke som at måleren har låst seg på kadensen). Ute: 183 (09.10), 182 (02.11) og 180 (parkrun).
HRmax 193 er **ikke motbevist, men heller ikke målt.** Mellom 190 og 193 flytter grensene seg 2–3 slag,
og det er mindre enn målefeilen i optisk puls. **Det er ingen grunn til å endre.**

### I2 139–158
- 02.10: I2 139–150 ga GAP 7:22–7:27 i september/oktober (9–11 hm/km).
- Etter hullet: 19.11 og 27.11 (samme rute, maks 84 m avvik), km 1–4:
  19.11 GAP 7:03,8 ved puls 158,6 (11,36 hm/km, +4,1 s/km). 27.11 GAP 7:20,5 ved puls 161,3 (10,92 hm/km, +4,5 s/km).
  **Rolig fart gir nå puls 158–161, i grenseland mot I3.** Han må ned i fart for å ligge i I2.
- 158 er et høyt tak for langtur. **Anbefaling: langturen i blokk 1 styres i 139–150**
  (samme bånd som torsdagsturen), og 151–158 reserveres for slutten av turen.

### I3 159–167 — står
Alle fire I3-øktene lå i snitt på 163–165, midt i båndet. Farten i I3 var 5:48–5:56 GAP i oktober,
altså 5–15 s/km raskere enn appens anslag på 6:00–6:15. **Pace-anslaget bør ikke endres før det finnes et nytt
I3-punkt ute.** Formen etter hullet er ukjent, og pulsen styrer uansett.

### I4 168–177 / nedre I4 168–173
| Økt | Fart | Puls |
|---|---|---|
| 09.10 6×3 (bane) | 4:52–5:32 per drag | siste 60 s 171–173, 3–6 % av tiden over 175 |
| 12.10 6×3 (bane) | 4:52–5:17 | siste 60 s 170–174, maks 175. **Traff nedre I4.** |
| 02.11 5×4 (bane) | 4:37–5:05 | siste 60 s **176–179, 26–60 % av hvert drag over taket 175**, maks 181. **Ble I4/I5, ikke nedre I4.** |
| 24.10 parkrun | 5,16 km, GAP 5:38,9 (8,77 hm/km, +1,9 s/km) | snitt 170,0, 69 % i 168–173, maks 180 |

Parkrun er det beste målet for sammenhengende I4: **29 min på puls 170 ga GAP 5:39.** Det er
i tråd med terskelanslaget på puls 168–171. På korte drag er farten høyere fordi pulsen henger etter,
så de tallene kan ikke brukes som I4-fart. **Nedre I4 tilsvarer ca. 5:35–5:50 GAP i 20–30 min** `[foreløpig]`.

### I5
Ingen I5-økt sto i planen. 02.11 berørte I5 (≥ 178) på slutten av hvert drag, ved 4:37–5:05.

---

## 4. Maratonfart

| Grunnlag | MP-anslag |
|---|---|
| 5 km 28:26 (24.10, GPS), Riegel 1,06 | 6:27/km (4:32): **for optimistisk**, forutsetter maratonutholdenhet |
| Samme, eksponent 1,15 (lite volum) | 7:49/km (5:30) |
| 10 km 64:40 (22.07), eksponent 1,06 / 1,15 | 7:03 / 8:01 |
| Puls: I2 139–150 ga 7:22–7:34 GAP (11.09, 02.10). Etter hullet ligger rolig fart på 158–161 | ~7:40–8:00 nå |

**Realistisk MP nå: 7:35–7:55/km (ca. 5:20–5:35)** `[foreløpig]`. Det dekker planens arbeidsfart (7:35–7:50) og litt til i den langsomme enden.
**Målet 7:05–7:15 (under 5 t) er ikke utelukket.** 5 km-tiden viser at kapasiteten er der, men
utholdenheten mangler: ingen tur over 87 min på 12 uker. Målet avgjøres av om langturen kommer opp i 2:30–3:00 i blokk 1–2, ikke av fartsøktene.

### Halvmaraton i januar
- Skal den sette MP, må han ha **minst to langturer ≥ 2 t uten stoppregel** i blokk 1 først.
  Fra et utgangspunkt på ca. 100 min 14.12 tar det 4–5 uker.
- **Anbefaling: lørdag 23.01** (slutten av blokk 1, før blokk 2 begynner 25.01). Tidligste mulige er
  16.01 (slutt på deload-uka i uke 2), og den holder bare hvis langturen har nådd 2 t før nyttår.
- **Konflikt `hovedcoach` må løse:** eksporten omtaler Kystleden som en *rolig* egen halvmaraton
  våren 2027, ikke som et MP-løp i januar. Det må avklares hvilken halvmaraton som setter MP.

---

## 5. Vinter — hva mølla betyr for målingen

30.11 (mølle, plan: 4×6 min I3 159–167):
- Pulsen steg fra drag til drag: siste minutt **171 → 172–176 → 175–178 → 180–186**, maks 189.
  **Ikke ett drag ble i I3.** Enten var farten for høy, eller så hevet varmen inne pulsen (`vinterlop.md`: +3–8 slag).
- Klokka registrerte 3,57 km på ~39 min bevegelse. Farten på mølla er **ikke målt**, og økta kan
  derfor ikke brukes til formkurven.

Konsekvenser:
1. **Utendørs I3 og nedre I4 er den eneste formkurven.** Mølleøkter er en egen serie og blandes aldri med uteøktene.
2. **Mølleserien får bare verdi hvis farten fra displayet føres inn i Strava** (allerede regel 15 i
   `vinterlop.md`). Med fast fart og 1 % stigning blir pulsen utfallet, og det er en ren måling.
   Uten displayfarten blir mølleøktene trening, men ingen måling.
3. Det neste ekte formpunktet er 07.12 (5×4 mot 02.11) eller neste I3 ute. Går vinteren på mølla, er
   **halvmaratonen den eneste sikre formmålingen før blokk 2.**

---

## 6. Flagg

1. **Langturen er borte:** ingen tur over 60 min siden 02.10. 22 km 11.12 (gammel plan) har ikke
   grunnlag, og det har heller ikke 100 min (eksporten) uten at turene fra blokk 1 faktisk blir løpt.
2. **Hull 06.11–18.11** uten noen aktivitet, og 05.11 stoppet etter 11 min. Årsak ukjent: syk, kne eller noe annet? Må spørres om.
3. **Rolige turer etter hullet på puls 157–161** mot planens I1 120–138 og I2 139–150
   (19.11 157,3 · 23.11 150,1 · 26.11 149,1 · 27.11 160,4 i deload-«langturen»). Samme rute 19.11 → 27.11:
   16,7 s/km tregere ved 2,7 slag høyere puls. Det er under avviksgrensen, men peker feil vei.
4. **02.11 gikk over taket på 175 i alle fem drag.**
5. **30.11 mølle: planlagt I3 ble I4/I5.**

## Spørsmål til Knut (via `hovedcoach`)
1. Hva skjedde 05.11–18.11?
2. Er det løpt turer som ikke ligger i Strava, særlig langturer i gruppe?
3. 30.11: hvilken fart sto mølla på, og økte du farten mellom dragene?

---

## 7. Tillegg 04.12 (etter kontroll av vinterplanen): syk 06.–18.11

**Hullet er forklart: Knut var syk 06.–18.11.** Flagg 2 er lukket.

**Kadenslås er utelukket for 27.11.** Det er sjekket i full oppløsning. Pulsen startet på 118–122 ved kadens 152–156, steg til 164–170 mens kadensen lå på 158–160, og falt 168 → 153 under stoppet (kadens 102 → 0). Pulsen er altså ekte (±3–5 slag optisk).
Rolig fart etter sykdommen (19.11, 27.11: GAP 7:04–7:21, 10,9–11,4 hm/km) ga puls 158–161, mot 141–148 ved GAP 7:22–7:27 (9,4–11,3 hm/km) 02.10.
Turene er under 40 min, så de er **ikke EF-punkter**. De er bare en indikasjon på at farten ved gitt puls har falt 5–10 % `[for tidlig]`.

**Startfarter i vinterplanen (endret [F 04.12]):** I3 6:15 (07.12) → 6:10 (28.12) → 6:00 (fra 25.01). Nedre I4 5:30 (14.12) → 5:20 (fra 04.01).
Mølle: I3 9,0 km/t i uke 50 og 9,5 km/t senere. Nedre I4 10,5 km/t.
Ute-ekvivalent med 1 % stigning: 9,0 ≈ 6:25–6:40 · 9,5 ≈ 6:05–6:20 · 10,5 ≈ 5:30–5:43. Spennet går fra «1 % = bare luftmotstand» til Minetti, og varmen inne (+3–8 slag) kommer i tillegg.

### Protokoll: I3-formpunktene etter sykdom
| Økt | Mal (før sykdom) | Sammenlign |
|---|---|---|
| 07.12 3 × 8 | 19.10 3 × 10 og 05.10 2 × 12 (ikke eksakt mal) | Nivå mot oktober, ikke retning |
| 28.12 2 × 12 | **05.10** (eksakt gjentak) | Første rene par |
| 25.01 3 × 10 | **19.10** (eksakt gjentak) | Andre rene par |

Slik gjøres hver sammenligning:
1. Hent altitude i full oppløsning for begge øktene. Oppgi hm/km og GAP-korreksjon (s/km) per økt.
2. Regn EF på alt I3-arbeid **uten de første 2 min av hvert drag**, og i tillegg det matchede vinduet min 3–8 i første drag.
3. Sammenlign bare hvis snittpulsen i dragene ligger innenfor ±3 slag. Ellers rapporter fart ved puls 164 og si at det er en omregning.
4. Spør Knut om føre/underlag. Is og snø øker kostnaden uten at GAP fanger det opp. Temperaturen hentes fra Strava.
5. Er det mølle eller en annen runde, er det **ikke** et formpunkt.

19.10 startet for hardt (40 % av første drag i nedre I4). Bruk derfor snittet av 05.10 og 19.10 som oktobernivå for 07.12.
Konfidens: 07.12 alene gir `[for tidlig]`. Etter 25.01, med tre punkter etter sykdom mot fire før, blir det tidligst `[foreløpig]`.
