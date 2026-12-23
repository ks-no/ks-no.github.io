---
title: KS Besøksbidrag
date: 2026-10-28
aliases: [/tjenester/besoksbidrag]
---

## Kort beskrivelse

**Teknisk dokumentasjon for KS Besøksbidrag**

KS Besøksbidrag er en nasjonal tjeneste som støtter kommunenes administrasjon av besøksbidrag for overnatting.
Overnattingsavgiften er regulert i [besøksbidragsloven](https://lovdata.no/dokument/NL/lov/2025-06-20-104) og [forskriften om overnattingsavgift](https://lovdata.no/dokument/SF/forskrift/2026-05-22-895).

Tjenesten tilbyr:

- Åpent kommuneregister (Register-API) over kommuner som har besøksbidrag, og i hvilke perioder
- Rapportering av omsetning fra overnatting via Altinn-skjema (kommer)
- Rapportering via API for automatisert innsending fra egne systemer (kommer)

> **Status:** Foreløpig er kun Register-API-et tilgjengelig i produksjon. Skjemaet for rapportering kan du [prøve i testmiljøet til Altinn](#test-altinn-skjemaet). Skjema for rapportering publiseres via Altinn senere, og denne siden oppdateres når det er klart.

### Hvem er dette for?

- **Kommuner:**  tekniske ressurser og leverandører som skal sette seg inn i hvordan KS Besøksbidrag fungerer og vurdere integrasjoner mot kommunens systemer.
- **Overnattingstilbydere:** virksomheter som skal rapportere omsetning og ønsker å bruke API-ene.
- **Formidlere:** bookingplattformer og andre som rapporterer på vegne av overnattingstilbydere som ønsker å bruke apiene.
- **Systemleverandører:** leverandører av booking-, PMS- og regnskapssystemer som skal støtte rapportering og integrasjoner via API-ene.

### Tilgjengelige grensesnitt

| Grensesnitt | Status | Detaljer |
|-------------|--------|----------|
| Register-API | ✅ Tilgjengelig | [Swagger / OpenAPI](https://editor-next.swagger.io/?url=https://developers.fiks.ks.no/api/besoksbidrag-register-api-v1.json) |
| Rapportering via Altinn (skjema) | 🚧 Kommer. Kan testes i TT02 | [Test Altinn-skjemaet](#test-altinn-skjemaet) |
| Rapportering via API | 🚧 Kommer | [Foreløpig beskrivelse](#rapportering-via-altinn-api) |

## Kom i gang

1. Bruk Register-API-et for å finne ut hvilke kommuner som har besøksbidrag, og hvilke perioder som gjelder. Du kan kalle det direkte.
2. Rapportering: skjema og eventuelt rapporterings-API er ikke publisert i produksjon ennå, men du kan [teste skjemaet](#test-altinn-skjemaet). Se [API-referanse](#api-referanse) for status.

Register-API-et er åpent. Det krever ingen autentisering, integrasjon eller aktivering.

## Beskrivelse av tjenesten

### Konsepter og begreper

| Begrep | Beskrivelse |
|--------|-------------|
| Besøksbidrag | Bidrag kommuner kan kreve inn for overnattinger, hjemlet i [besøksbidragsloven](https://lovdata.no/lov/2025-06-20-104) |
| Periode | Tidsrom (start- og sluttdato, begge inkludert) der kommunen krever inn besøksbidrag. Kan gå over årsskiftet |
| Forskriftsdato | Datoen kommunens forskrift om besøksbidrag trer i kraft. Kan avvike fra periodene det faktisk kreves inn bidrag |
| Omsetning | Omsetning fra overnatting som du rapporterer, og som kommunen beregner besøksbidrag av |
| Mellomledd | Bookingplattformer og andre som rapporterer på vegne av overnattingstilbydere |

### Overordnet flyt

1. Slå opp i Register-API-et hvilke kommuner som har besøksbidrag, og i hvilke perioder.
2. Rapporter omsetning for overnattinger i kommuner og perioder som er omfattet, manuelt via Altinn eller automatisk via API (kommer).
3. KS Besøksbidrag validerer dataene og beregner fakturagrunnlag for kommunen.
4. Kommunen fakturerer og følger opp i sitt eget økonomisystem.

### Tjenestespesifikke regler

- Registeret inneholder kommuner med minst én konfigurert periode.
- Gjentakende perioder vises for inneværende kalenderår og de ni neste årene.
- Svaret caches og kan være opptil 10 minutter gammelt. Ikke bruk registeret til å hente oppdateringer oftere enn nødvendig.
- `regulationEffectiveDate` kan være `null` hvis verdien ikke er satt av kommunen.
- Rapporteringsregler (hva som skal rapporteres, frister og format) publiseres på [Min kommune](https://min.kommune.no/besoksbidrag) når det er klart.

## Test Altinn-skjemaet

Du kan prøve skjemaet i TT02, som er testmiljøet til Altinn. Der bruker du fiktive personer og virksomheter, så du trenger verken egen bruker eller avtale med oss. Det du sender inn, påvirker ikke produksjon.

Her ser du hvordan du tester skjemaet i nettleseren. Skal du teste innsending fra et eget system, se [Test innsending via API i TT02](#test-innsending-via-api-i-tt02).

> **Bruk bare testdata.** Ikke skriv inn ekte fødselsnummer, navn eller omsetningstall.

### 1. Logg inn som en fiktiv daglig leder

Bare daglig leder har tilgang til å fylle ut skjemaet for virksomheten. TestID kan finne en for deg:

1. Åpne [skjemaet i TT02](https://ksdigi.apps.tt02.altinn.no/ksdigi/besoksbidrag-virksomhet/).
2. Velg «TestID» som innloggingsmetode.
3. Trykk på «Hent tilfeldig dagleg leiar». TestID fyller ut fødselsnummeret og viser navnet på personen og virksomheten.
4. Noter fødselsnummeret og organisasjonsnummeret, så kan du logge inn som samme person senere.
5. Trykk på «Autentiser». Du trenger ikke passord.
6. Velg virksomheten du noterte. Altinn kan vise flere virksomheter.

Personen kan ha tilknytning til andre virksomheter uten å være daglig leder der. Velger du en av dem, får du ikke tilgang til skjemaet.

### 2. Fyll ut og send inn

1. Kontroller at skjemaet viser riktig virksomhet.
2. Velg kommune. Listen inneholder testkommuner, for eksempel «Storevik kommune».
3. Velg termin. Den siste avsluttede terminen er valgt på forhånd.
4. Skriv inn beløp uten mva. og en beskrivelse, for eksempel `80000` og `Hotellrom`. Trykk på «Legg til» hvis du vil ha flere rader. Hver rad får sin egen linje på fakturaen.
5. Kontroller besøksbidraget, som skjemaet regner ut. Det er 3 % av summen, så 80 000 kroner gir 2 400 kroner.
6. Trykk på «Neste», se over oppsummeringen og trykk på «Send inn».

Når du får en kvittering, er skjemaet sendt inn. Du finner det igjen ved å logge inn på [tt02.altinn.no](https://tt02.altinn.no/) som samme person og velge virksomheten.

### Velg testvirksomhet selv

Vil du teste med en bestemt type virksomhet, kan du søke i [Tenor testdatasøk](https://www.skatteetaten.no/testdata/) fra Skatteetaten:

1. Logg inn i Tenor med din egen elektroniske ID.
2. Søk etter en person som har rollen daglig leder i Enhetsregisteret.
3. Noter fødselsnummeret til personen og organisasjonsnummeret til virksomheten.
4. Logg inn i skjemaet med TestID som beskrevet over, men skriv inn fødselsnummeret selv i feltet «Personidentifikator (syntetisk)».

## API-referanse

### Register-API

[Api-spec for KS Besøksbidrag Register](https://editor-next.swagger.io/?url=https://developers.fiks.ks.no/api/besoksbidrag-register-api-v1.json)

**Base-URL per miljø:**

- **Test:** `https://api.fiks.test.ks.no/besoksbidrag-register/api/v1`
- **Produksjon:** `https://api.fiks.ks.no/besoksbidrag-register/api/v1`

Eksempel:

```
curl https://api.fiks.ks.no/besoksbidrag-register/api/v1/municipalities
```

```json
{
  "municipalities": [
    {
      "organizationNumber": "958935420",
      "municipalityNumber": "0301",
      "municipalityName": "Oslo kommune",
      "regulationEffectiveDate": "2026-07-01",
      "usesStandardReporting": true,
      "periods": [
        { "startDate": "2027-04-15", "endDate": "2027-09-15", "recurring": true }
      ]
    }
  ]
}
```

- `usesStandardReporting` er `true` hvis overnattingstilbydere rapporterer omsetning for kommunen gjennom KS Digitals standardløsning, med Altinn-skjemaet. Er den `false`, bruker kommunen en annen rapporteringsløsning.
- `recurring` er `true` hvis perioden gjentas hvert år. Hvert år returneres da som en egen periode. Engangsperioder har `recurring` lik `false`.

### Rapportering via Altinn-API

> **Foreløpig:** Tjenesten er ikke publisert ennå. Beskrivelsen viser hvordan innsending fra egne systemer skal fungere, men datamodell og detaljer kan endres før publisering.

Skjemaet for rapportering er en Altinn 3-app, `ksdigi/besoksbidrag-virksomhet`. Alt du kan gjøre i skjemaet på altinn.no, kan systemet ditt gjøre gjennom appens API. Skjemaet går gjennom de samme stegene, og de samme reglene gjelder.

**Base-URL per miljø** (kalt `{app}` nedenfor):

- **Test (tt02):** `https://ksdigi.apps.tt02.altinn.no/ksdigi/besoksbidrag-virksomhet`
- **Produksjon:** `https://ksdigi.apps.altinn.no/ksdigi/besoksbidrag-virksomhet`

Hele API-et er dokumentert i Swagger på `{app}/swagger`. Datamodellen som JSON Schema får du på `{app}/api/jsonschema/FormData`.

#### Opprett en Maskinporten-klient

For å sende inn via API må systemet ditt ha en Maskinporten-klient. Den som utvikler systemet, oppretter klienten:

- **Har dere laget systemet selv,** oppretter din egen virksomhet klienten.
- **Bruker dere et innkjøpt system,** oppretter leverandøren én klient for alle kundene sine. Du trenger bare å godkjenne systembrukeren i Altinn.

Du trenger én klient i test og én i produksjon:

1. [Ta i bruk Maskinporten](https://samarbeid.digdir.no/maskinporten/ta-i-bruk-maskinporten/97) hvis virksomheten ikke har gjort det før.
2. Godta [bruksvilkårene for sluttbrukersystemleverandører](https://samarbeid.digdir.no/altinn/bruksvilkar-sluttbrukersystemleverandorer-i-altinn/3002) i Altinn.
3. Be om tilgang til scopene i registreringsskjemaet for sluttbrukersystemleverandører, og kryss av for systembruker. Du finner skjemaet under «Få tilgang til systembruker-API» i [Altinns veiledning](https://docs.altinn.studio/nb/authorization/getting-started/systemuser/#sluttbrukersystemleverandør).
4. Opprett klienten i Samarbeidsportalen for [test](https://sjolvbetjening.test.samarbeid.digdir.no/) eller [produksjon](https://sjolvbetjening.samarbeid.digdir.no/). Legg til scopene i tabellen og en offentlig nøkkel. Altinn viser stegene i [Oppsett av Maskinporten-klient](https://docs.altinn.studio/nb/authorization/getting-started/maskinportenclient/).

| Scope | Brukes til | Tilgang i test | Tilgang i produksjon |
|-------|------------|----------------|----------------------|
| `altinn:instances.read` | Hente skjema | Åpent for alle | Må tildeles av Digdir |
| `altinn:instances.write` | Opprette, fylle ut og sende inn skjema | Åpent for alle | Må tildeles av Digdir |
| `altinn:authentication/systemregister.write` | Registrere systemet | Må tildeles av Digdir | Må tildeles av Digdir |
| `altinn:authentication/systemuser.request.write` | Be om systembruker via API | Må tildeles av Digdir | Må tildeles av Digdir |
| `altinn:authentication/systemuser.request.read` | Se status på forespørselen | Må tildeles av Digdir | Må tildeles av Digdir |

Sier Samarbeidsportalen at virksomheten ikke har tilgang til et scope, må Digdir gi tilgang før klienten kan bruke det.

#### Autentisering med systembruker

Systemet ditt rapporterer på vegne av en virksomhet med en [systembruker](https://docs.altinn.studio/en/authorization/guides/system-vendor/) i Altinn:

1. **Opprett en Maskinporten-klient** hvis du ikke har en. Se [Opprett en Maskinporten-klient](#opprett-en-maskinporten-klient).
2. **Registrer systemet** i Altinns systemregister når klienten har fått scopene. Oppgi klient-ID-en og ressursen `app_ksdigi_besoksbidrag-virksomhet`. Du gjør dette én gang per system.
3. **Få godkjenning fra hver virksomhet** du skal rapportere for. Daglig leder godkjenner systemet i Altinn, og da oppretter Altinn en systembruker for virksomheten.
4. **Hent et Maskinporten-token** for systembrukeren med klienten. Bruk `authorization_details` av typen `urn:altinn:systemuser` og scopene `altinn:instances.read altinn:instances.write`.
5. **Veksle det inn i et Altinn-token** med `GET https://platform.altinn.no/authentication/api/v1/exchange/maskinporten` (test: `platform.tt02.altinn.no`). Maskinporten-tokenet kan ikke brukes direkte mot appen.

**Registrering gir ikke tilgang.** Systemet ligger i registeret med en gang, men registreringen sier bare hva systemet trenger tilgang til. Hver virksomhet bestemmer selv hvem som får rapportere for den. Derfor må daglig leder godkjenne systemet før det kan sende inn noe. Det gjelder også når virksomheten har laget systemet selv.

Altinn-tokenet sendes som `Authorization: Bearer <token>` i alle kallene nedenfor. Se Altinns [veiledning for systembrukere mot Altinn-apper](https://docs.altinn.studio/nb/altinn-studio/v8/guides/integration/sbs/setup/) for detaljer om hvert steg.

#### Steg for innsending

| Steg | Kall |
|------|------|
| 1. Hent kodelister | `GET {app}/api/options/besoksbidrag-kommuner`<br>`GET {app}/api/options/besoksbidrag-terminer` |
| 2. Opprett skjema | `POST {app}/instances/create` |
| 3. Hent forhåndsutfylt skjema | `GET {app}/instances/{partyId}/{instanceGuid}/data/{dataGuid}` |
| 4. Lagre utfylt skjema | `PUT {app}/instances/{partyId}/{instanceGuid}/data/{dataGuid}` |
| 5. Valider | `GET {app}/instances/{partyId}/{instanceGuid}/validate` |
| 6. Send inn | `PUT {app}/instances/{partyId}/{instanceGuid}/process/next` |

**1. Hent kodelister.** Kommunen og terminen må være verdier fra kodelistene. Bruk `value` i skjemaet:

```json
[{ "value": "958935420", "label": "Oslo kommune" }]
```

```json
[{ "value": "2026_T5", "label": "Termin 5 (september/oktober) 2026" }]
```

**2. Opprett skjema** for virksomheten du rapporterer for:

```
POST {app}/instances/create
Content-Type: application/json

{ "instanceOwner": { "organisationNumber": "912345678" } }
```

Svaret er en instans. Ta vare på `id`, som har formatet `{partyId}/{instanceGuid}`, og `id` til dataelementet med `dataType` lik `FormData`, som er `{dataGuid}`:

```json
{
  "id": "50012345/0b5a3c1e-…",
  "data": [
    { "id": "f1a568cf-…", "dataType": "FormData" },
    { "id": "3c9e1d27-…", "dataType": "Virksomhet" }
  ]
}
```

Dataelementet `Virksomhet` inneholder organisasjonsnummeret og navnet til virksomheten, fra Enhetsregisteret. Tjenesten fyller det ut, og det kan ikke endres. Du trenger ikke å gjøre noe med det.

**3. Hent forhåndsutfylt skjema.** Tjenesten fyller selv inn inneværende termin.

**4. Lagre utfylt skjema.** `PUT` erstatter hele skjemaet, så send med alle feltene du vil beholde:

```
PUT {app}/instances/{partyId}/{instanceGuid}/data/{dataGuid}
Content-Type: application/json

{
  "Kommune": { "Organisasjonsnummer": "958935420" },
  "Termin": "2026_T5",
  "Overnattingsomsetninger": [
    { "Belop": 80000, "Beskrivelse": "Hotellrom" },
    { "Belop": 15000, "Beskrivelse": "Hytteutleie" }
  ]
}
```

Du kan lagre så mange ganger du vil før du sender inn.

**5. Valider.** Svaret er en liste med avvik. En tom liste betyr at skjemaet kan sendes inn:

```json
[
  {
    "severity": 1,
    "field": "Overnattingsomsetninger[1].Beskrivelse",
    "code": "The Beskrivelse field is required.",
    "description": "The Beskrivelse field is required.",
    "source": "DataAnnotations"
  }
]
```

`severity` 1 er feil og hindrer innsending. 2 er advarsel, 3 er informasjon.

**6. Send inn.** Skjemaet går videre til innsending:

```
PUT {app}/instances/{partyId}/{instanceGuid}/process/next
```

Har skjemaet feil, svarer tjenesten `409 Conflict` med de samme avvikene i `validationIssues`, og skjemaet sendes ikke inn. Du kan kontrollere at innsendingen er fullført med `GET {app}/instances/{partyId}/{instanceGuid}`. Da er `process.ended` satt.

#### Datamodell

| Felt | Beskrivelse |
|------|-------------|
| `Kommune.Organisasjonsnummer` | Kommunens organisasjonsnummer, fra kodelisten `besoksbidrag-kommuner`. Kommunenavn og kommunenummer fylles ut av tjenesten |
| `Termin` | Terminen det rapporteres for, fra kodelisten `besoksbidrag-terminer` |
| `Overnattingsomsetninger[]` | Én til 100 rader med `Belop` og `Beskrivelse`. Rapporterer du ett samlet beløp, sender du én rad |
| `UtregnetBesoksbidrag` | Beregnes av tjenesten ut fra summen av radene. En verdi du sender med, blir overskrevet |

Beløp oppgis i kroner, uten mva., og kan ikke være negative.

#### Feilkoder fra Altinn-API-et

| Status | Beskrivelse |
|--------|-------------|
| 400 | Ugyldig forespørsel, for eksempel tom body eller JSON som ikke passer datamodellen |
| 401 | Mangler eller ugyldig Altinn-token |
| 403 | Systembrukeren har ikke rett til å rapportere for virksomheten |
| 409 | Skjemaet har valideringsfeil og kan ikke sendes inn. Se `validationIssues` |

#### Test innsending via API i TT02

Maskinporten-klienten kan eies av enten en ekte virksomhet eller en syntetisk virksomhet (Tenor). Skjemaet må du sende inn for en syntetisk virksomhet. Du kan bruke den samme syntetiske virksomheten til begge deler.

**1. Finn en syntetisk virksomhet** med [TestID](#1-logg-inn-som-en-fiktiv-daglig-leder) eller i [Tenor](#velg-testvirksomhet-selv). Noter organisasjonsnummeret og fødselsnummeret til daglig leder.

**2. [Opprett en Maskinporten-klient](#opprett-en-maskinporten-klient)** i Samarbeidsportalen for test. Eieren må ha tilgang til scopet `altinn:authentication/systemregister.write`:

- **Ekte virksomhet:** Søk om tilgang som beskrevet i veiledningen. Finnes ikke virksomheten i TT02, kontakter du [servicedesk@altinn.no](mailto:servicedesk@altinn.no).
- **Syntetisk virksomhet:** Logg inn med TestID som daglig leder. Be [servicedesk@altinn.no](mailto:servicedesk@altinn.no) om tilgang, og oppgi organisasjonsnummeret.

**3. [Registrer systemet](https://docs.altinn.studio/nb/authorization/guides/system-vendor/system-user/systemregistration/)** med et Maskinporten-token som har dette scopet. Oppgi klient-ID-en, ressursen `app_ksdigi_besoksbidrag-virksomhet` og `isVisible` lik `true`.

**4. Godkjenn systemet som daglig leder.** Åpne [systemtilganger i TT02](https://am.ui.tt02.altinn.no/accessmanagement/ui/systemuser/overview), og logg inn med TestID. Velg den syntetiske virksomheten, og opprett en systemtilgang for systemet ditt.

Har du `systemuser.request`-scopene, kan systemet i stedet [be om godkjenning via API](https://docs.altinn.studio/nb/authorization/guides/system-vendor/system-user/systemuserrequest/).

**5. Hent et Maskinporten-token for systembrukeren** fra `https://test.maskinporten.no/token`, slik [Altinn viser](https://docs.altinn.studio/nb/altinn-studio/v8/guides/integration/sbs/setup/). Brukte du en egen `externalRef` da du ba om godkjenning via API, må du sende med den samme verdien her.

**6. Send inn skjemaet.** Veksle Maskinporten-tokenet inn i et Altinn-token, og følg [stegene for innsending](#steg-for-innsending) med test-URL-en. Bruk organisasjonsnummeret til den syntetiske virksomheten og en testkommune, for eksempel Storevik kommune (`971032146`).

**7. Kontroller innsendingen.** Hent skjemaet med `GET {app}/instances/{partyId}/{instanceGuid}`, og se at `process.ended` er satt. Du kan også logge inn på [tt02.altinn.no](https://tt02.altinn.no/) som daglig leder og finne skjemaet der.

---

## Tjenestespesifikke feilkoder

Feil returneres på [standard feilformat]({{% ref "integrasjoner.md" %}}#feilmeldinger). Register-API-et kan returnere:

| Status | Beskrivelse |
|--------|-------------|
| 500 | Intern feil |
| 503 | Tjenesten er midlertidig utilgjengelig. Prøv igjen senere |

---

## Versjonering

| Versjon | Status | Utfasingsdato | Hva er nytt |
|---------|--------|---------------|-------------|
| [v1](https://editor-next.swagger.io/?url=https://developers.fiks.ks.no/api/besoksbidrag-register-api-v1.json) | ✅ Gjeldende | – | Første versjon av Register-API |

---

{{< get-help email="fiks@ksdigital.no" support_page="/felles/support/" >}}
