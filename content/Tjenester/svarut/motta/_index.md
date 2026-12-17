---
title: Motta post (SvarInn)
description: "Hent post til virksomheten direkte inn i sak- og arkivsystemet."
date: 2026-11-01
weight: 30
aliases: [/tjenester/svarut/svarinn-mottakservice/, /tjenester/svarut/svarinn/]
---

Med SvarInn henter ett sak- og arkivsystem post som er sendt til virksomheten, direkte fra SvarUt. Så lenge mottakersystemet henter og kvitterer for posten, går den ikke til noen andre kanaler.

SvarInn er laget for å automatisere import av post. Systemet som henter, kalles et *mottakersystem*.

## Slik fungerer det

![SvarInn: mottakersystemet henter liste over nye forsendelser, laster ned kryptert zip, dekrypterer og kvitterer](/images/svarut/Svarinn-reisen.png)

1. Noen sender en forsendelse til et organisasjonsnummer. SvarUt finner et mottakersystem som passer, og forsendelsen får status `KLAR_FOR_MOTTAK`.
2. Mottakersystemet henter listen over nye forsendelser. Listen har bare metadata, ikke filer.
3. Mottakersystemet laster ned filene for hver forsendelse som en zip-fil. Filen er kryptert med den offentlige nøkkelen til mottakersystemet.
4. Mottakersystemet dekrypterer med sin private nøkkel og importerer.
5. Mottakersystemet kvitterer. Forsendelsen får status `LEST`, og SvarUt sender den ikke til Altinn eller print.

Vi anbefaler at dere kjører 2–5 som en automatisk jobb som ikke kjøres for ofte - hvert 15. minutt bør være mer enn nok.

Dersom en forsendelse ikke er kvittert ut etter to timer, kommer den med i en e-post om manglende import som sendes til epostene som er lagt til mottakersystemet. E-posten sendes tre ganger om dagen til dem som har tilgang til mottakersystemet.

## Sette opp et mottakersystem

Dere oppretter og administrerer mottakersystemer selv i Fiks forvaltning: [forvaltning.fiks.ks.no](https://forvaltning.fiks.ks.no/) for produksjon og [forvaltning.fiks.test.ks.no](https://forvaltning.fiks.test.ks.no/) for test. Velg «Konfigurasjon», deretter tjenesten «Fiks SvarUt og SvarInn» og «SvarInn».

Brukere med rollen «Fiks-administrator» eller «SvarUt- og SvarInn-administrator» i organisasjonen kan opprette nye mottakersystemer og administrere alle eksisterende. For å legge til en organisasjon i et mottakersystem må man i tillegg ha tilgang til organisasjonen i Altinn, enten som daglig leder eller gjennom tjenesten «SvarInn konfigurasjon».

Stegene i korte trekk:

1. **Opprette mottakersystem.** Gi det et navn som viser hvem som mottar posten, og gjerne hvilket system, og legg inn kontaktadresser.
2. **Laste opp sertifikat.** Under fanen «Innstillinger». Se [Kryptering](/tjenester/svarut/motta/kryptering/).
3. **Lage servicepassord.** Også under «Innstillinger». Mottakersystemet bruker brukernavnet og servicepassordet i alle kall.
4. **Legge til organisasjoner.** Under fanen «Organisasjoner» legger dere inn organisasjonsnumrene mottakersystemet skal hente post for. Sikkerhetsnivå og forsendelsestype er valgfrie filtre, se [Adressering](/tjenester/svarut/motta/adressering/).
5. **Aktivere mottakersystemet.** Under «Innstillinger», når de andre stegene er fullført.
6. **Teste.** Send en forsendelse til et av organisasjonsnumrene, og hent den med [API-et](/tjenester/svarut/motta/api/).

Den detaljerte oppskriften, med tilgangsstyring for hvert mottakersystem, finner du i [Brukerveiledning SvarInn](https://ksdigital.no/tjenestene/svarut-tjenesten/svarinn/brukerveiledning-svarinn/) på ksdigital.no.

SvarInn bruker ikke Maskinporten eller Fiks-integrasjon. Det er servicepassordet som gir tilgang.

## Mer om SvarInn

{{% children %}}
