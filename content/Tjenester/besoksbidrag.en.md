---
title: KS Besøksbidrag
date: 2026-10-28
---

## Short description

**Technical documentation for KS Besøksbidrag**

KS Besøksbidrag is a national service that supports municipalities in administering the visitor levy for accommodation. The accommodation levy is regulated by the [Visitor Levy Act (besøksbidragsloven)](https://lovdata.no/dokument/NL/lov/2025-06-20-104) and the [Regulations on the accommodation levy (forskriften om overnattingsavgift)](https://lovdata.no/dokument/SF/forskrift/2026-05-22-895).

The service offers:

- An open municipality register (Register API) of municipalities with visitor levy, and the periods in which it applies
- Reporting of accommodation turnover through an Altinn form (coming)
- Reporting through an API for automated submission from your own systems (coming)

> **Status:** Currently only the Register API is available in production. You can [try the reporting form in Altinn's test environment](#test-the-altinn-form). The reporting schema will be published through Altinn later, and this page will be updated when it is ready.

### Who is this for?

- **Municipalities:** technical staff and vendors who need to understand how KS Besøksbidrag works and assess integrations with the municipality's systems.
- **Accommodation providers:** businesses that will report turnover and want to use the APIs.
- **Intermediaries:** booking platforms and others who report on behalf of accommodation providers and want to use the APIs.
- **System vendors:** vendors of booking, PMS and accounting systems that will support reporting and integrations via the APIs.

### Available interfaces

| Interface | Status | Details |
|-----------|--------|---------|
| Register API | ✅ Available | [Swagger / OpenAPI](https://editor-next.swagger.io/?url=https://developers.fiks.ks.no/api/besoksbidrag-register-api-v1.json) |
| Reporting via Altinn (form) | 🚧 Coming. Can be tested in TT02 | [Test the Altinn form](#test-the-altinn-form) |
| Reporting via API | 🚧 Coming | [Preliminary description](#reporting-via-the-altinn-api) |

## Getting started

1. Use the Register API to find out which municipalities have visitor levy, and which periods apply. You can call it directly.
2. Reporting: the form and any reporting API are not yet published in production, but you can [test the form](#test-the-altinn-form). See [API reference](#api-reference) for status.

The Register API is open. It requires no authentication, integration or activation.

### Test the Altinn form

You can try the form in TT02, Altinn's test environment. You use fictitious people and businesses there, so you need neither your own user nor an agreement with us. What you submit does not affect production.

> **Use test data only.** Do not enter real national identity numbers, names or turnover figures.

#### 1. Log in as a fictitious general manager

Only the general manager (daglig leder) has access to fill in the form for the business. TestID can find one for you:

1. Open [the form in TT02](https://ksdigi.apps.tt02.altinn.no/ksdigi/besoksbidrag-virksomhet/).
2. Choose "TestID" as the login method.
3. Click "Hent tilfeldig dagleg leiar" (get a random general manager). TestID fills in the national identity number and shows the names of the person and the business.
4. Write down the national identity number and the organisation number, so you can log in as the same person later.
5. Click "Autentiser" (authenticate). You do not need a password.
6. Choose the business you wrote down. Altinn may show several businesses.

The person may be connected to other businesses without being the general manager there. If you choose one of those, you will not get access to the form.

#### 2. Fill in and submit

The form is in Norwegian.

1. Check that the form shows the right business.
2. Choose a municipality under "Kommune". The list contains test municipalities, such as "Storevik kommune".
3. Choose a term under "Termin". The most recently completed term is already selected.
4. Enter an amount excluding VAT ("Beløp") and a description ("Beskrivelse"), for example `80000` and `Hotellrom`. Click "Legg til" (add) if you want more rows. Each row gets its own line on the invoice.
5. Check the visitor levy, which the form calculates. It is 3% of the total, so NOK 80,000 gives NOK 2,400.
6. Click "Neste" (next), review the summary and click "Send inn" (submit).

When you get a receipt, the form has been submitted. To find it again, log in to [tt02.altinn.no](https://tt02.altinn.no/) as the same person and choose the business.

#### Choose a test business yourself

To test with a particular type of business, search in [Tenor test data search](https://www.skatteetaten.no/en/testdata/) from the Norwegian Tax Administration:

1. Log in to Tenor with your own electronic ID.
2. Search for a person who has the role of general manager (daglig leder) in Enhetsregisteret.
3. Write down the person's national identity number and the organisation number of the business.
4. Log in to the form with TestID as described above, but enter the national identity number yourself in the field "Personidentifikator (syntetisk)".

To test submission from your own system, see [Reporting via the Altinn API](#reporting-via-the-altinn-api).

## Description of the service

### Concepts and terms

| Term | Description |
|------|-------------|
| Visitor levy (besøksbidrag) | A levy municipalities may collect for overnight stays, based on the [Besøksbidragsloven](https://lovdata.no/lov/2025-06-20-104) |
| Period | Time span (start and end date, both inclusive) in which the municipality collects the levy. May cross new year |
| Regulation effective date | The date the municipality's visitor levy regulation (forskrift) takes effect. May differ from the periods in which the levy is actually collected |
| Turnover | Accommodation turnover you report, and from which the municipality calculates the levy |
| Intermediary | Booking platforms and others who report on behalf of accommodation providers |

### Overall flow

1. Look up in the Register API which municipalities have visitor levy, and in which periods.
2. Report turnover for stays in covered municipalities and periods, manually through Altinn or automatically through the API (coming).
3. KS Besøksbidrag validates the data and calculates the invoice basis for the municipality.
4. The municipality invoices and follows up in its own finance system.

### Service-specific rules

- The register contains municipalities with at least one configured period.
- Recurring periods are shown for the current calendar year and the following nine years.
- The response is cached and may be up to 10 minutes old. Do not poll more often than necessary.
- `regulationEffectiveDate` may be `null` if the value has not been set by the municipality.
- Reporting rules (what to report, deadlines and format) will be published on [Min kommune](https://min.kommune.no/besoksbidrag) when ready.

## API reference

### Register API

[API spec for KS Besøksbidrag Register](https://editor-next.swagger.io/?url=https://developers.fiks.ks.no/api/besoksbidrag-register-api-v1.json)

**Base URL per environment:**

- **Test:** `https://api.fiks.test.ks.no/besoksbidrag-register/api/v1`
- **Production:** `https://api.fiks.ks.no/besoksbidrag-register/api/v1`

Example:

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

- `usesStandardReporting` is `true` if accommodation providers report turnover for the municipality through KS Digital's standard solution, using the Altinn form. If it is `false`, the municipality uses another reporting solution.
- `recurring` is `true` if the period recurs every year. Each year is then returned as a separate period. One-off periods have `recurring` set to `false`.

### Reporting via the Altinn API

> **Preliminary:** The service is not published yet. This describes how submission from your own systems will work, but the data model and details may change before publication.

The reporting form is an Altinn 3 app, `ksdigi/besoksbidrag-virksomhet`. Everything you can do in the form on altinn.no, your system can do through the app's API. The form goes through the same steps, and the same rules apply.

**Base URL per environment** (called `{app}` below):

- **Test (tt02):** `https://ksdigi.apps.tt02.altinn.no/ksdigi/besoksbidrag-virksomhet`
- **Production:** `https://ksdigi.apps.altinn.no/ksdigi/besoksbidrag-virksomhet`

The full API is documented in Swagger at `{app}/swagger`. The data model as JSON Schema is available at `{app}/api/jsonschema/FormData`.

#### Authentication with a system user

Your system reports on behalf of a business with a [system user](https://docs.altinn.studio/en/authorization/guides/system-vendor/) in Altinn:

1. **Register the system** in Altinn's system register, with rights to the resource `app_ksdigi_besoksbidrag-virksomhet`.
2. **Request a system user** for each business you will report for. The business approves the request in Altinn.
3. **Get a Maskinporten token** for the system user, with `authorization_details` of type `urn:altinn:systemuser` and the scopes `altinn:instances.read altinn:instances.write`.
4. **Exchange it for an Altinn token** with `GET https://platform.altinn.no/authentication/api/v1/exchange/maskinporten` (test: `platform.tt02.altinn.no`). The Maskinporten token cannot be used directly against the app.

Send the Altinn token as `Authorization: Bearer <token>` in all the calls below. See Altinn's [guide to system users against Altinn apps](https://docs.altinn.studio/nb/altinn-studio/v8/guides/integration/sbs/setup/) for details on each step.

#### Submission steps

| Step | Call |
|------|------|
| 1. Get code lists | `GET {app}/api/options/besoksbidrag-kommuner`<br>`GET {app}/api/options/besoksbidrag-terminer` |
| 2. Create the form | `POST {app}/instances/create` |
| 3. Get the prefilled form | `GET {app}/instances/{partyId}/{instanceGuid}/data/{dataGuid}` |
| 4. Save the completed form | `PUT {app}/instances/{partyId}/{instanceGuid}/data/{dataGuid}` |
| 5. Validate | `GET {app}/instances/{partyId}/{instanceGuid}/validate` |
| 6. Submit | `PUT {app}/instances/{partyId}/{instanceGuid}/process/next` |

**1. Get code lists.** The municipality and the term must be values from the code lists. Use `value` in the form:

```json
[{ "value": "958935420", "label": "Oslo kommune" }]
```

```json
[{ "value": "2026_T5", "label": "Termin 5 (september/oktober) 2026" }]
```

**2. Create the form** for the business you report for:

```
POST {app}/instances/create
Content-Type: application/json

{ "instanceOwner": { "organisationNumber": "912345678" } }
```

The response is an instance. Keep its `id`, which has the format `{partyId}/{instanceGuid}`, and the `id` of the data element with `dataType` equal to `FormData`, which is `{dataGuid}`:

```json
{
  "id": "50012345/0b5a3c1e-…",
  "data": [
    { "id": "f1a568cf-…", "dataType": "FormData" },
    { "id": "3c9e1d27-…", "dataType": "Virksomhet" }
  ]
}
```

The data element `Virksomhet` contains the business's organisation number and name, from the Central Coordinating Register for Legal Entities (Enhetsregisteret). The service fills it in, and it cannot be changed. You do not need to do anything with it.

**3. Get the prefilled form.** The service fills in the current term.

**4. Save the completed form.** `PUT` replaces the whole form, so include every field you want to keep:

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

You can save as many times as you like before submitting.

**5. Validate.** The response is a list of issues. An empty list means the form can be submitted:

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

`severity` 1 is an error and prevents submission. 2 is a warning, 3 is information.

**6. Submit.** The form moves on to submission:

```
PUT {app}/instances/{partyId}/{instanceGuid}/process/next
```

If the form has errors, the service responds with `409 Conflict` and the same issues in `validationIssues`, and the form is not submitted. You can check that the submission is complete with `GET {app}/instances/{partyId}/{instanceGuid}`. Then `process.ended` is set.

#### Data model

| Field | Description |
|-------|-------------|
| `Kommune.Organisasjonsnummer` | The municipality's organisation number, from the code list `besoksbidrag-kommuner`. The service fills in the municipality name and number |
| `Termin` | The term you report for, from the code list `besoksbidrag-terminer` |
| `Overnattingsomsetninger[]` | One to 100 rows with `Belop` (amount) and `Beskrivelse` (description). If you report one total amount, send one row |
| `UtregnetBesoksbidrag` | Calculated by the service from the sum of the rows. Any value you send is overwritten |

Amounts are in Norwegian kroner, excluding VAT, and cannot be negative.

#### Error codes from the Altinn API

| Status | Description |
|--------|-------------|
| 400 | Invalid request, for example an empty body or JSON that does not match the data model |
| 401 | Missing or invalid Altinn token |
| 403 | The system user does not have the right to report for the business |
| 409 | The form has validation errors and cannot be submitted. See `validationIssues` |

---

## Service-specific errors

Errors are returned in the [standard error format](/felles/integrasjoner/#feilmeldinger) (Norwegian). The Register API may return:

| Status | Description |
|--------|-------------|
| 500 | Internal error |
| 503 | Service temporarily unavailable. Try again later |

---

## Versioning

| Version | Status | Deprecation date | What's new |
|---------|--------|------------------|------------|
| [v1](https://editor-next.swagger.io/?url=https://developers.fiks.ks.no/api/besoksbidrag-register-api-v1.json) | ✅ Current | – | First version of the Register API |

---

{{< get-help email="fiks@ksdigital.no" support_page="/en/felles/support/" >}}
