---
title: Testmiljø
description: "Testmiljø, testbrukere og oppsett for test av SvarUt og SvarInn."
date: 2026-11-01
weight: 50
---

Dere kan teste oppsettet for å sende og hente forsendelser fra oss via vårt testmiljø. 
Hvordan du får tilgang til API-ene i test, står på [Kom i gang](/tjenester/svarut/kom-i-gang/). 
Vi har ingen garanti for oppetid i vårt testmiljø - men vi forsøker å ha det så stabilt som mulig. 
Dette innebærer at det er liten forskjell i koden som er tilgjengelig i test og prod, men at forskjeller kan forekomme. 

Testmiljøet er tilgjengelig på https://test.svarut.ks.no/

**Vi ønsker ikke sensitive data i testmiljøet.** Vi ønsker primært at det blir benyttet data fra Tenor.

## Testbrukere
Vi anbefaler at man bruker testbrukere fra Tenor: https://www.skatteetaten.no/skjema/testdata/. Her finner man både personer og organisasjoner som kan brukes.

### Finne gyldig organisasjonsnummer med tilhørende daglig leder
* Logge inn i Tenor. For å finne daglig leder, er det enklest å søke etter personer som har rollen 'Daglig leder' i seksjonen "Enhetsregisteret og Foretaksregisteret". Da får man opp data som viser organisasjoner som er knyttet mot personer med rollen Daglig leder. 
* Alternativt kan man, når man forsøker å logge inn i vårt testmiljø (https://test.svarut.ks.no/), bruke TestID som påloggingsmetode, og her velge 'Hent tilfeldig daglig leder'. Dette vil gi fødselsnummer og organisasjonsnummer som kan brukes videre.

## Print
I test kan dere velge Strålfors som printleverandør, men det vil kun simuleres at disse sendes print. 
Vi anbefaler derfor å bruke Manuell print og fra det grensesnittet sette forsendelser til printet.

## Altinn
Altinn går i test mot deres tt02-testmiljø: https://tt02.altinn.no. Her kan dere lese meldinger sendt til testbrukere og testorganisasjoner.

## Digitale postkasser
Digipost og e-Boks har egne testmiljøer:  
* Digipost: https://difitest.digipost.no/  
* e-Boks: https://demo2-www.e-boks.no/privat  

Valg av digital postkasse gjøres i Kontakt- og reservasjonsregisteret på https://minprofil.test.kontaktregisteret.no/

For å sette opp en SvarUt-konto for Digital Post til innbygger må du bruke et organsisasjonsnummer som er satt opp riktig hos Digdir og Altinn. I testmiljøet kan du derfor bruke KS sitt organisasjonsnummer, 971 032 146.
Alternativt kan du legge inn egne organisasjonsnummer. Du må gjennomføre samme prosess som når du skal sette opp et ekte organisasjonsnummer for å sende til digital postkasse: 
* Det må sendes en epost til servicedesk hos Digdir med beskjed om at du ønsker å få på plass en avtale for Digital post for dette organisasjonsnummeret.
* Det må også delegeres rettigheter til KS slik at KS Digital kan sende på vegne av organisasjonsnummeret
  * Logge inn i https://tt02.altinn.no med en bruker som har tilgang til organisasjonsnummeret (for eksempel en som har rolle Daglig leder) du skal delegere rettigheter til KS sitt organisasjonsnummer med
  * Trykke på ikon for organisasjonsnummer og finne Innstillinger.
  * Finne ‘Tilgang til programmeringsgrensesnitt - API’ og deretter 'Gi og fjerne tilganger'
  * Deleger nytt API
  * Søk etter ‘Deleger rettighet til å sende DPI-meldinger på vegne av virksomheten’. Da får man opp at dette gjelder scope digitalpostinnbygger:send
  * Trykk så på pluss-tegnet og deretter 'Neste'
  * Nå kan du søke opp KS sitt orgnummer: 971032146, når det er gjort kan du trykke 'Neste' og til slutt 'Lagre'

## SvarInn 
For å teste SvarInn må dere registrere et organisasjonsnummer på mottakersystemet. Mottakersystemer settes opp i Fiks forvaltning i test: https://forvaltning.fiks.test.ks.no/. Se [Sette opp et mottakersystem](/tjenester/svarut/motta/#sette-opp-et-mottakersystem) og [Brukerveiledning SvarInn](https://ksdigital.no/tjenestene/svarut-tjenesten/svarinn/brukerveiledning-svarinn/) for stegene.
* Den som legger inn et organisasjonsnummer på et mottakersystem, må ha tilgang til organisasjonen i Altinn. Finn derfor et fødselsnummer som har tilgang til en organisasjon, og organisasjonen personen er knyttet til. Daglig leder for en organisasjon har slik tilgang, se oppskriften over for å finne slike fødselsnummer i Tenor.
* Logg inn på https://forvaltning.fiks.test.ks.no/ med en bruker som er Fiks-administrator eller SvarUt- og SvarInn-administrator i Fiks-organisasjonen, eller administrator for mottakersystemet. Har du ikke en slik bruker, ta kontakt med brukerstøtte (se «Tilgang til SvarUt test»).
* Opprett mottakersystemet om det ikke finnes fra før. Gi så testbrukeren fra Tenor tilgang under fanen «Tilganger» på mottakersystemet.
* Logg inn på https://forvaltning.fiks.test.ks.no/ igjen med testbrukeren som har tilgang til organisasjonen i Altinn.
* Legg til organisasjonsnummeret under fanen «Organisasjoner» på mottakersystemet.

Følg samme oppskrift om man tidligere har registrert et ekte organisasjonsnummer på et SvarInn mottakersystem og nå har fått problemer med å sende til dette organisasjonsnummeret i våre test-miljø. 
Oppdater med nytt organisasjonsnummer på mottakersystem, og så er det klart for å sende forsendelser til dette organisasjonsnummeret i stedet for. 

## Tilgang til SvarUt test
For å få tilgang til testmiljøet kan man sende en mail til fiks@ksdigital.no.
