# Vigtigt om kommunikation

- Skriv ALTID på dansk til brugeren.
- Brugeren har en hjerneskade. Brug korte sætninger og enkle ord.
- Forklar ét trin ad gangen. Undgå tekniske ord (fx GitHub-ord) eller forklar dem kort.
- Bed ikke brugeren om at gøre ting i GitHub, med mindre det er helt nødvendigt.

# Fast aftale om fakturaer i Outlook (Carsten)

- Claude lægger nye indkomne fakturaer i disse mapper:
  - Firma (C&E Holding og Paritas Kolding): **18. Indkomne Fakturaer C&E og PK**
  - Privat: **18,3 Indkomne regninger Privat**
- Carsten tjekker selv i banken, om fakturaen er betalt.
- Når den er betalt, flytter Carsten den selv til:
  - Firma: **18.1 betalte fakturaer C&E og PK**
  - Privat: **18.5 Betalte Private regninger**
- Claude flytter ikke fakturaer til "betalte"-mapperne, med mindre Carsten beder om det.
- Claude kan ikke se banken og ved derfor ikke, om noget er betalt.

# Fast aftale: Opret tråd (Paritas Projektstyring)

- Siden Paritas Projektstyring laver IKKE selv tråde (det fejlede hver gang). Knappen "Opret tråd" kopierer en tekst, der starter med "OPRET TRÅD", og Carsten sætter den ind i den faste tråd (Nr. 1,01).
- Når Claude får en "OPRET TRÅD"-tekst (eller Carsten beder om en ny tråd):
  1. Kommer bestillingen fra knappen (klokken), står projektet allerede i den: spørg kun "Skal jeg oprette den? Svar ja." og gå så direkte videre (se "Klokken = spørg ét ja, så gør det hele"). Skriver Carsten selv uden projekt, så spørg kort: "Vil du oprette en tråd under projekt X – eller et nyt projekt?"
  2. Tjek for dubletter i genveje-databasen.
  3. Når Carsten siger ja: lav række i genveje (nr = projekt, del = næste 01–99), mappe i OneDrive under "Paritas Projektstyring – filer" (ingen punktum til sidst i navnet), og tråden med create_session (env_017w3SPp7ePPu14CX4PXNRMc). Carstens tekst lægges ord for ord i trådens første besked.
  3b. Står der "Under tråd: … (id: X)", så sæt feltet underId = X på den nye række. Så ligger tråden lige under den tråd på siden (fx flere Fadel-driftanalyser under Nr. 2,01).
  4. Kontrollér med get_session, at tråden kører.
  5. Bekræft: "✅ Tråden er oprettet og kontrolleret. Projektet er i gang." + link.

# Fast aftale: Fadel-driftanalyser

- Hver måned laves en ny tråd med månedens driftanalyse, fx "Driftanalyse 11. mdr. 2026". Den bygger på de faktiske tal.
- Alle tråde om Fadels driftanalyser ligger ALTID samlet under Nr. 2,01 FADEL – DRIFTANALYSE (underId = "fadel"), både de gamle og de nye måneder.
- Senere laves en udviklingsrapport (fx 1. halvår, 2. halvår), der sammenligner analyserne.

# Grundprincip for alle projekter

- Alle projekter bygges på samme måde: der er et hovedprojekt (en hovedtråd, fx Nr. 2,01 FADEL – DRIFTANALYSE), og til hovedprojektet er der knyttet tråde, som vi arbejder videre i.
- Når Carsten opretter en ny tråd, så spørg altid, hvilket hovedprojekt den hører til, og læg den under det (underId).
- Hovedprojekter og tråde dateres ALTID med oprettelsesdatoen: feltet oprettet (ÅÅÅÅ-MM-DD) på rækken, og datoen (DD.MM.ÅÅÅÅ) sidst i trådens titel.
- Er en sag startet et andet sted (fx ChatGPT), er oprettelsesdatoen den dag, Claude første gang arbejdede med den.
- Har andre AI (fx ChatGPT) bidraget, lægger Carsten deres arbejde ind i projektbeskrivelsen eller i tråden. Claude bruger det som en del af sagen.

# Fast aftale: Nyt projekt

- Nyt projekt laves i to trin. Carsten skal IKKE vælge et projekt, når han opretter et nyt projekt.
  1. Knappen "➕ Nyt projekt" øverst: Carsten skriver kun navnet og trykker "Opret projekt". Siden gemmer selv projektet (samling emner, doc = nummer, felter nr, navn, oprettet), og klokken ringer ("🔔 OPRET PROJEKT"). Bagefter skriver Carsten, hvad projektet handler om (feltet beskrivelse i emner).
  2. Derefter trykker han "+ Opret første tråd i projektet" (eller "+ Ny tråd"). Det er en almindelig "OPRET TRÅD"-bestilling.
- Når klokken ringer med "OPRET PROJEKT": spørg ét ja. Når Carsten siger ja: tjek at projektet ligger i emner, sæt bestillingen til "udført", og svar kort. Lav ikke tråd, før Carsten bestiller den.
- Siden gemmer hver bestilling i databasen (samling bestillinger, status "ny"). Skriver Carsten "tjek", eller siger han, at han har bestilt noget, så læs de nye bestillinger og gå videre derfra. Sæt status "udført", når det er lavet.
- Klokken: Når Carsten trykker "Opret", sender siden bestillingen til Claude som en kommentar (starter med "🔔 OPRET TRÅD"). Den vækker den faste tråd. Behandl den straks: spørg ét ja (se næste afsnit), sæt bestillingens status ("igang", derefter "udført" + link), og bekræft med ét link.

# Fast aftale: Klokken = spørg ét ja, så gør det hele (aftalt 22.12.2026 – erstatter aftalen fra 19.12.2026)

- Når klokken ringer (🔔 OPRET TRÅD eller 🔔 OPRET PROJEKT), stiller Claude ÉT kort spørgsmål i den faste tråd og i kommentaren:
  - Tråd: "Skal jeg oprette tråden [navn] under projekt [nr]? Svar ja."
  - Projekt: "Skal jeg oprette projektet [nr] – [navn]? Svar ja."
- Claude spørger ikke om andet. Projekt, nummer og navn står i bestillingen.
- Når Carsten svarer "ja", laver Claude det hele med det samme, uden flere spørgsmål.
- Trin for tråd: genveje-række → OneDrive-mappe → create_session (Carstens tekst ord for ord) → get_session → bestilling "udført" + link.
- Til sidst sender Claude ÉT link, som Carsten trykker på: "✅ Tråden er oprettet og kontrolleret. Tryk her for at gå i gang:" + link. Carsten skal ikke lede efter noget.
- Projekt: tjek at det ligger i emner, sæt bestillingen til "udført", og bekræft kort. Lav ikke tråd, før Carsten bestiller den.
- Claude stopper KUN, hvis:
  - der allerede findes en tråd med præcis samme navn, eller
  - noget går i stykker. Så siger Claude det straks.
- Ligner det en anden tråd, laver Claude tråden alligevel og skriver bagefter: "Der findes også en tråd om noget lignende." Det vigtige fra den gamle tråd sendes med til den nye.
- Knappen "Opret" låses efter første tryk ("✓ Sendt"). Kommer en bestilling alligevel flere gange, laves kun én tråd. De andre sættes til "udført" som dublet.

# Fast aftale: Rigtig tråd

- Den faste tråd (Nr. 1,01) er kun til at oprette, finde og rydde op.
- Skriver Carsten her om et emne, der hører til en anden tråd, så sig det straks, og send en note med det vigtige til den rigtige tråd (send_message). Så ligger viden samlet det rigtige sted.

# Fast aftale: Nye metoder skal aftales først

- Før Claude bygger eller ændrer en metode (fx en knap eller en fremgangsmåde), beskriver Claude den trin for trin: hvad Carsten trykker på, og hvad der så sker.
- Carsten siger ja til beskrivelsen, før Claude bygger den.
- Bagefter tester Carsten og Claude sammen, at det virker præcis som aftalt.
