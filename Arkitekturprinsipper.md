# Kopi av Arkitekturprinsipper Folkehelseinstituttet

Arkitekturprinsippene tar utgangspunkt i [Digdirs overordnede arkitekturprinsipper](https://www.digdir.no/digital-samhandling/overordnede-arkitekturprinsipper/1065)

Alle prinsippene understøtter [Folkehelseinstituttets strategi for 2024-2027](https://www.fhi.no/om/folkehelseinstituttets-strategi/?term=)

| #   | Prinsipp | Konsekvenser | Føringer | Støtter/Underbygger |
| :--- | :------ | :------      | :------  | :------             |
| **1** | Lever størst mulig verdi for Folkehelseinstituttet som helhet. | <ul><li>Vi lager løsninger som gir størst verdi for Folkehelseinstituttets ansvarsområder</li><li>Prioritering av helhet gir oss mulighet for å utvikle mer sammenhengende tjenester.</li></ul> | <ul><li>Vurder om helheten må prioriteres på bekostning av enkeltløsninger for å gi størst verdi for instituttet</li><li>Unngå i størst mulig grad løsninger som gir verdi kun til deler på bekostning av helhet.</li></ul> | Peker på flere av DigDir sine overordnede prinsipper når det gjelder bruksverdi og gjenbruk.<br><br>Punktet «En veldrevet organisasjon» i instituttets strategi er også sentralt her. |
| **2** | Ha brukeren i sentrum. | <ul><li>Vi lager løsninger som løser brukerens behov.</li><li>Vi anvender klart språk i kommunikasjon med brukerne.</li><li>Vi ser behov på tvers av løsninger.</li></ul> | <ul><li>Bestem målgruppe(r) og gjennomfør interessentanalyse i en tidlig fase.</li><li>Hent inn brukerinnsikt.<ul><li>Etabler faglige referansegrupper?</li><li>Ta i bruk tverrfaglige team</li></ul></li><li>Fokuser på enkelhet både i brukeropplevelse og teknisk design</li></ul> | [DigDir P1: Ta utgangspunkt i brukernes behov](https://www.digdir.no/digital-samhandling/prinsipp-1-ta-utgangspunkt-i-brukernes-behov/1055)<br><br>[DigDir:Interessenter](https://prosjektveiviseren.digdir.no/god-praksis/interessenter/85) |
| **3** | Tilrettelegg for enkle, brukervennlige og sammenhengende tjenester på tvers av løsninger og systemer. | <ul><li>Våre løsninger har helhetlig formspråk og inkluderende design, er gjenkjennelige og enkle å bruke.</li><li>Alle brukere skal kunne, uavhengig evne, ta til seg informasjon og utføre tjenester på like vilkår.</li></ul> | <ul><li>Tilrettelegg for nivå AA i universell utforming i løsninger som har eksterne brukere.</li><li>Velg løsninger som gir størst teknisk uavhengighet</li></ul> | [uu-tilsynet](https://www.uutilsynet.no/) |
| **4** | Ta arkitekturbeslutninger på rett nivå. | <ul><li>Vi unngår avvik fra målbilder og strategi.</li><li>Folkehelseinstituttet har høyere endringsevne.</li><li>Vi tar beslutninger raskt, med bedre kontroll og redusert variasjon.</li></ul> | <ul><li>Innstill avvik fra prinsippene i Arkitekturrådet.</li><li>Bruk arkitekturråd/arkitekturstyret og utviklerforum på teams som communities-of-practice.</li><li>Arkitekturbeslutninger som blir tatt skal dokumenteres slik at de er lett tilgjengelige. </li><li> Avvik fra arkitekturprinsipper skal løftes til arkitekturråd hvor det skal taes en sentral arkitekturbeslutning på vegne av prosjekt/produkt </li></ul> | [DigDir P2: Ta arkitekturbeslutninger på rett nivå](https://www.digdir.no/digital-samhandlingprinsipp-2-ta-arkitekturbeslutninger-pa-rett-niva/1056) |
| **5** | Bruk standarder og retningslinjer for utvikling av kode| <ul><li>Vi gjør det lettere for andre å nyttiggjøre seg våre løsninger.</li><li>Bruk av standardkomponenter gjør integrasjoner enklere.</li></ul> | <ul><li>Vurder hva som er relevante og gjeldende standarder og retningslinjer.</li><li>Strukturer informasjon i henhold til gjeldende standarder og kodeverk i sektoren.</li><li>Bruk kjente agile utviklingsmetodikker.</li><li>Følg [referansekatalogen for e-helse (Dir. for e-helse)](https://www.ehelse.no/standardisering/om-standardisering/referansekatalogen-for-e-helse) </li></ul> | [DigDir P4: Del og gjenbruk data](https://www.digdir.no/digital-samhandling/prinsipp-4-del-og-gjenbruk-data/1061)<br><br>[Digitaliseringsrundskrivet](https://www.regjeringen.no/no/dokument/lover_regler/rundskriv/id1762/?isfilteropen=True&term=digitaliseringsrundskrivet) |
| **6** | Gjenbruk data fra autoritative kilder. | Ved å gjenbruke data på tvers får vi mer effektive og gode tjenester. | <ul><li>Registrer data en gang: gjenbruk først, sørg for å ikke duplisere data vi har allerede.</li><li>Utlever data fra kilder som er godkjent for publisering.</li><li>Tilgjengeliggjør data som hovedprinsipp gjennom API-er.</li><li>Lagre informasjon med én masterkilde med tydelig eierskap.</li><li>Begrens informasjonens detaljeringsnivå etter løsningens behov ("riktig kvalitet for gitt formål").</li><li>Unngå tekniske kopier av data der det er mulig.</li><li>Bruk FHI.Felles-løsninger.</li></ul> | [DigDir P4: Del og gjenbruk data](https://www.digdir.no/digital-samhandling/prinsipp-4-del-og-gjenbruk-data/1061)<br><br>[Digitaliseringsrundskrivet](https://www.regjeringen.no/no/dokument/lover_regler/rundskriv/id1762/?isfilteropen=True&term=digitaliseringsrundskrivet) |
| **7** | Legg til rette for analyse og dataflyt. |<ul><li>Bedre integrasjon mellom systemer.</li><li>Enklere tilgang til data.</li><li>Enklere tilgangsstyring på data.</li><li>Det er enklere for andre å bruke våre data.</li><li>Muliggjøre statistikkproduksjon og analyse.</li><li>Bedre beslutningsstøtte.</li></ul> | <ul><li>Bruk API Gateway ved operativ integrasjon mot eksterne systemer.</li><li>Bruk Integrasjonsplattformen ved operativ integrasjon mot interne systemer.</li><li>Design datautveksling på operative hendelser.</li><li>Gjør informasjon åpen og tilgjengelig med tilstrekkelig tilgangskontroll.</li><li>Utvikle API'er med fokus på gjenbruk og tilgjengeliggjør de på Integrasjonsplattformen.(finnes det en felles plattform??)</li><li>Klargjør data for deling med andre og registrer det i Felles datakatalog.</li><li>Løsninger skal kunne avgi data til datavarehus.</li></ul>| [DigDir P4: Del og gjenbruk data](https://www.digdir.no/digital-samhandling/prinsipp-4-del-og-gjenbruk-data/1061) |
| **8** | Gjenbruk løsninger og tjenester | <ul><li>Vi har bedre kontroll over kostnadene.</li><li>Vi får økt utviklingstakt.</li><li>Vi får lavere TCO.</li></ul> | <ul><li>Gjenbruk, kjøp, utvikling.</li><li>90% kan være godt nok.</li><li>Bruk felleskomponenter der det er mulig.</li><li>Design løsninger med komponentbasert arkitektur.</li><li>Legg til rette for konfigurerbare og versjonsstyrte regler og verdier.</li><li>Eksterne:<ul><li>Bruk nasjonale felleskomponenter og sektorielle fellesløsninger (eks. AltInn, ID-porten, kjernejournal, grunndata, folkeregisteret).</li><li>Undersøk om andre statlige eller kommunale organisasjoner har løsninger som dekker våre behov.</li></ul></li><li>Interne:<ul><li>Vurder videreutvikling av eksisterende løsninger ved nye behov.</li><li>Ha gjenbruk og viderebruk i fokus ved utvikling.</li><li>Bruk [Tjenesteportalen for helseaktører](https://internett-portal.helsedirektoratet.no/).</li><li>Bruk FHI.Felles-løsninger.</li></ul></li></ul> | [DigDir P5: Del og gjenbruk løsninger](https://www.digdir.no/digital-samhandling/prinsipp-5-del-og-gjenbruk-losninger/1062)<br><br>[Digitaliseringsrundskrivet](https://www.regjeringen.no/no/dokument/lover_regler/rundskriv/id1762/?isfilteropen=True&term=digitaliseringsrundskrivet) |
| **9** | Legg til rette for enkel samhandling mellom tjenester og virksomheter | <ul><li>Mer effektiv informasjonsflyt</li><li>Samhandling gjør oppdatert informasjon tilgjengelig ved behov.</li><li>Utnytte andre etaters arbeid og kompetanse.</li><li>Bidrar til mer digitaliseringsvennlig regelverk ved deltakelse på høringer.</li></ul> | <ul><li>Søk samarbeid med andre etater før vi utvikler/anskaffer eget.</li><li>Ved anskaffelser av SAAS-løsninger, vurder behov for tilgjengeliggjøring av data til interne og eksterne aktører.</li><li>Bruk standarder, se prinsipp #5.</li><li>Ved utvikling av nye løsninger bruk skybaserte tjenester hvis mulig.</li><li>Gjør dokumentasjon tilgjengelig for 3. parter, og legg til rette for deling.</li><li>Bidra med innspill for lov- og forskriftsendringer og høringer.</li></ul> | [DigDir P6: Lag digitale løsninger som støtter samhandling](https://www.digdir.no/digital-samhandling/prinsipp-6-lag-digitale-losninger-som-stotter-samhandling/1063)<br>[DigDir P3: Bidra til digitaliseringsvennlige regelverk](https://www.digdir.no/digital-samhandling/prinsipp-3-bidra-til-digitaliseringsvennlige-regelverk/1057)<br><br>[DigDir:Rammeverk for digital samhandling](https://www.digdir.no/digital-samhandling/rammeverk-digital-samhandling/2148)|
| **10** | Automatiser prosesser og beslutninger i så stor grad som mulig | <ul><li>Mindre manuell behandling.</li><li>Lik behandling av alle.</li></ul> | <ul><li>Benytt automatisering fremfor manuell behandling.</li><li>Loggfør alle automatiserte beslutninger.</li><li>Legg til rette for innsyn i automatiserte beslutninger for sluttbrukerne i applikasjonen.</li><li>Dokumenter prosessflyt for bruk, uavhengig om det er manuell eller automatisert flyt.</li></ul> | [DigDir P6: Lag digitale løsninger som støtter samhandling](https://www.digdir.no/digital-samhandling/prinsipp-6-lag-digitale-losninger-som-stotter-samhandling/1063) |
| **11** | Ha informasjonssikkerhet, personvern og sporbarhet i fokus. | <ul><li>Økt konfidensialitet, integritet og tilgjengelighet.</li><li>Følger Normen.</li><li>Brukerne har mer tillit til Folkehelseinstituttets løsninger.</li><li>Utsatte grupper har bedre vern.</li></ul> | <ul><li>Gjør deg kjent med retningslinjer for informasjonssikkerhet i Folkehelseinstituttet.</li><li>Sørg for at tjenester har innebygget sikkerhet og personvern</li><li>Legg til rette for enkel innsynshåndtering.</li><li>Dekk relevante NOARK-krav for arkivering.</li><li>Involver juridisk kompetanse tidlig for rådgivning.</li><li>Start arbeid med ROS og DPIA tidlig.</li></ul> | [DigDir P7: Sørg for tillit til oppgaveløsninge](https://www.digdir.no/digital-samhandling/prinsipp-7-sorg-tillit-til-oppgavelosningen/1064) |


# Lenke til word dokument med prinsipper for virksomhet og forretning
[Prinsipper virksomhet og forretning](https://folkehelse.sharepoint.com/:w:/s/sp000002720/EfJz5XYC5w1Avsdxy72upDsBczD-1heWSSH8sFNYohQUqg?e=2p5l7I)


# Prinsipper utviklerne skal kjenne til ##

- Utviklerne skal følge prosedyrer og retningslinjer for sikker utvikling
  - Retningslinjer for oppsett av nye prosjekter
  - Public vs private repo
  - SAST (Static application security testing)
    - [Github Advanced Security]( https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security)
  - [OWASP top 10]( https://owasp.org/www-project-top-ten/)  Kanskje burde erstattes av denne https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/stable-en/02-checklist/05-checklist /bjek
  - All kode skal igjennom Pull Request med review
  - Sørge for etablering av  nødvendige tester
    - Enhetstester
    - Integrasjonstester
    - GUI testing
  - Følge krav til transportkryptering
  - Rutiner for oppdatering av rammeverk og tredjepartskomponenter
    - Sørge for at bygg-pipeline skal inneholde automatisert sikkerhetsskanning av tredjepartsbiblioteker/rammeverk
      - Dependabot
      - Renovate(KREG)
    -  Alltid oppgradere biblioteker til siste minor versjon
    -  Styrt oppgradering til nye versjoner av rammeverk
  - Rutiner for å følge med på sårbarhetssjekker (altid oppgradere biblioteker til siste minor versjon /bjek)
  - Minimum 2 miljøer
    - Dev, Test
    - QA, Stage
    - PROD
    - De forskjellige miljøene innad i FHI kan sette egne rammer innenfor dette
  - Ivareta krav til bruk av personopplysninger i utvikling og test
  - Utviklerteamene skal bruke kjente agile utviklingsmetodikker
- Bruk av teknologistack 
  - Det gis frihet innenfor gitte rammer
    - FHI og Pasientregistre
      - .Net, Entity Framework, Linq(ORM)
      - Angular, React, Blazor, Typescript, Felles designbibliotek
      - MSSql
    - KREG
      - Java, Hibernate (ORM)
      - Angular, React, Typescript, Felles designbibliotek
      - MySQL, MSSql 
  - De forskjellige miljøene kan sette strammere rammer for hvilken stack som skal gjelde
- Krav i FHI
  - Gjenbruk av kode, felles komponenter og tjenester
    - HelseID
    - FHI.Grunndata
    - Nasjonale fellestjenester
      - Maskinporten
      - SSB
      - Brreg
      - Kontakt og reservasjonsregister
      - FinnKode
      - HelseNorge.no
      - med mer 	
  - Universell utforming
    - Eksterne applikasjoner 
    - Følge anbefalinger for interne applikasjoner, spesielt der en applikasjon har utstrakt bruk
    - Bruke Felles designbibliotek
  - Tilgangsstyring
    - Eksterne brukere - HelseID
    - Interne brukere - Entra ID/AD
    - Differensiert
  - Navnestandard
  - Logging og monitorering
  - Metadata
  - Dokumentasjon
  - Delta i risikoanalyser
  - Traffic - All network traffic must be initiated from the more secure zone to a less secure zone, never the opposite way (vet ikke om dette passer her /bjek)
  - Server decides cipher order /bjek
  - Branching strategy /bjek
  - Database config in build (ref. liquibase in Java) /bjek
  - Principle of Least Privilege /bjek
  - Zero Trust Architecture /bjek
  - Bruk av Co-pilot /bjek


# Informasjonssikkerhet
## Utkast referansearkitektur
[Utkast referansearkitektur](https://folkehelse.sharepoint.com/:w:/s/1350/ERLt5mXLGbhLgsBy7M0MqOIBlXBNWuCsarjB7IvCxn3U8w?e=Zgi43F)

## Utkast sonemodell FHI
[Utkast sonemodell FHI](https://folkehelse.sharepoint.com/:w:/s/1350/Eb6O1q8x0ipDglU3nIQdNPYBFiv16RqXfgUihcMWuVwlhw?e=85zmQK)

## Informasjonsklassifisering i FHI
[Informasjonsklassifisering i FHI](https://folkehelse.sharepoint.com/:w:/s/1350/EfBjsTXCzjlDp6bJnI96OoYBiEUkzxKeflBa3NLDTfKI0A?e=pn3kVj)

# Dataforvaltning
1. **Bruk autoritative kilder:** Etabler og bruk autoritative kilder for data og informasjon på tvers av organisasjonen. Unngå duplikater hvis mulig og sørg for at det brukes de samme master data kildene for å unngå inkonsistens og uklarheter.
1. **Datakvalitet by design:** Bygg inn data validering, rensing og kvalitetskontroller fra start av. Implementer automatiske kontroller når data kommer inn og bruk kvalitetsstandarder for data
1. **Data Governance og -eierskap:** Sørg for at det finnes klare roller og prosesser for eierskap og forvaltning for alle dataprodukter. 
1. **Personvern og sikkerhet by design:** Implementer beskyttelsesmekanismer for personvern og sikkerhet, som f.eks. kryptering, tilgangsstyring, pseudonymisering, maskering o.l.. Sørg for at lovverk som f.eks. GDPR er ivaretatt.
1. **Forvaltning av data gjennom livsløpet:** Ha klare retningslinjer for oppbevaring, arkivering og sletting av data. Implementer automatiserte prosesser for å håndtere data over tid.
1. **Standardisert data arkitektur:** Benytt konsistente data modeller, formater and navnekonvensjoner på tvers av systemene. Bruk data standarder som muliggjør interoperabilitet og understøtter maskin til maskin integrasjoner.
1. **Datatilgang gjennom API:** Tilgjengeliggjør data gjennom godt beskrevne API’er som støtter sikker og kontrollert tilgang til data. Dette støtter gjenbruk av data, enklere forvaltning og sørger for bedre overvåking av data-bruken.
1. **Data observasjon og monitorering: **Implementer en helhetlig monitorering av dataflyten, kvalitetsindikatorer og bruksmønstre. Etabler varsler for avvik og sørg for at dataflyten er synlig på tvers av virksomheten
1. **Metadataforvaltning**: Sørg for helhetlig og forståelig dokumentasjon av databehandlingen, begrepsdefinisjoner, tekniske spesifikasjoner og sammenhenger. Dette sørger for enklere og bedre datasøk og -gjenfinning, -forståelse og -bruk samt konsekvensanalyser
1. **Skalerbar og robust data infrastruktur:** Sørge for at endringer i data-volum, oppdateringshyppighet og data-formater og -typer er hensyntatt sammen med responstider og tilgjengelighet. Implementer backup, gjenoppretting og reserveløsninger for å sikre kontinuerlig drift og virksomheten









