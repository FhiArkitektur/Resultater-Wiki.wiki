Her dokumenterer vi hvordan arkitekturstyring ser ut i FHI

# UTKAST!

# Verdien av arkitekturstyring
* Tjenester og løsninger som henger sammen => bedre brukeropplevelse for interne og eksterne brukere
* Gjenbruk av tjenester og løsninger => tid- og kostnadsbesparelse
* Behov for færre avklaringer siden rammene er satt => større agilitet og autonomi i utviklings og -anskaffelsesløpet som sparer tid og penger
* Enklere forvaltning av tjenester og løsninger pga. standardisering => tid- og kostnadsbesparelse
* Færre og likere tjenester og løsninger => bedre kontroll samt kostnadsbesparelse
* Fleksible og robuste tjenester og løsninger => større tilpasningsdyktighet ved endringer
* Løsninger og arkitektur som understøtter FHI’s strategi og mål
* Tverrfaglig kompetansebygging og samhandling gjennom egnete møteplasser

# Styringsstruktur

## Arkitekturstyre
### Mandat
Arkitekturstyret skal gjennomføre vurderinger og gi anbefalinger eller avslag av arkitekturkonsepter ifm. digitaliseringsprosjekter (utvikling, kjøp av løsninger) og digital produktutvikling på  virksomhetsnivå basert på saksframlegg fra prosjekteiere (evt. representert av prosjektleder) og produkteiere (evt. en representant for produkteier).
Vurderinger, anbefalinger og beslutninger bør tas ved å hensynta og vurdere følgende bl.a.:
* hvilket behov skal dekkes?
* løser det foreslåtte løsningskonseptet behovet på best mulig vis?
* er det mulig å gjenbruke eksisterende løsninger som kan dekke behovet?
* er det mulig å anskaffe løsninger som kan dekke behovet?
* er løsningskonseptet gjennomførbart innenfor rammene av kompetanse og tilgjengelig teknologi?
* er organisasjonen i stand til å forvalte og videreutvikle den foreslåtte løsningen?
* passer løsningskonseptet inn i dagens systemlandskap?
* er det løsninger som kan avvikles pga. det nye løsningskonseptet?
* har det foreslåtte løsningskonseptet blitt vurdert som gjenbrukbar?
* er arkitekturprinsippene ivaretatt eller kreves det noen form for dispensasjon?

Saker som blir vurdert til å ha store konsekvenser (strategiske,  organisatoriske, finansielle, juridiske eller omdømmemessige) skal løftes til neste nivå (porteføljestyret eller TL).

I tillegg skal arkitekturstyret ha ansvar og myndighet til å:

* _operasjonalisere_ arkitektur-rammeverket (herunder arkitekturprinsipper, osv.), ved å:
     * fastsette rammeverket via beslutninger gjort av Arkitekturstyret
     * dokumentere, implementere og forvalte rammeverket samt
     * kommunisere endringer i rammeverket til interessenter
     * sikre etterlevelse av rammeverket

### Eskalering
Beslutninger som ligger utenfor arkitekturstyrets mandat skal løftes til neste nivå (f.eks. porteføljestyret eller TL).


### Medlemmer
Arkitekturstyret skal representere (eller ivareta interessene til) alle områder på instituttet.
Arkitekturstyret ledes av en utpekt leder med tilstrekkelig mandat, kompetanse og tid.

### Møtefrekvens
Møtefrekvensen bør gjøre det mulig å få tatt vurderinger og beslutninger regelmessig og så raskt som mulig (f.eks. 2x månedlig)


### Medlemmer
Medlemmer i Arkitekturrådet burde dekke et bredt spekter av arkitekturdomener som f.eks.:

* virksomhetsarkitekter
* løsningsarkitekter
* applikasjonsarkitekter
* infrastrukturarkitekter
* informasjonsarkitekter
* sikkerhetsarkitekter
* plattformarkitekter
* tech-leads


## Ledende IT-arkitekt:

### Ansvar og myndighet:

Ledende IT-arkitekt skal:
* ha ansvar for at all utvikling skjer innenfor FHIs omforente arkitektur-rammeverk
* ha myndighet til å ta beslutninger som ligger innenfor omforente arkitektur-rammeverk
* være rådgivende overfor utviklings- og prosjekt-teamene
* ha ansvar for å ta opp saker som utfordrer arkitektur-rammeverket i arkitektur-rådet

## Arkitekturforum:

Arkitekturforum skal være en møteplass (først og fremst digitalt) hvor alle som er interessert i å diskutere arkitekturspørsmål. Det bør etterstrebes å diskutere tekniske spørsmål av en dypere karakter i en andre fora

## Produkt- og prosjektteam
Produkt- og prosjektteamene skal forholde seg til arkitektur-rammeverket og skal kunne gi innspill til forbedringer av disse. Disse teamene bør inkludere eller ha lett tilgang til en løsningsarkitekt som kan være en støttespiller her; slik støtte kan også fås eller bes om via Arkitekturstyret. Imidlertid bør et medlem i teamet være utpekt med spesielt ansvar for at arkitekturprinsipper overholdes.

## Behandling av saksframlegg
Saker som skal vurderes av arkitekturstyret skal sendes til lederen av arkitekturstyret gjennom en egnet kanal (f.eks. e-post eller gjennom en ny sak i et saksbehandlingsverktøy som Planner, Gitgub eller Azure Devops e.l.). Dette skal skje senest 14 dager før neste møtet i arkitekturstyret **(OBS: Legg ut møteplan et sted)**
Innsender av saksframlegget skal få tilbakemelding om og når saken kan tas opp så snart som mulig etter innsending.

Innsender av saksframlegget skal benytte seg av følgende mal for beskrivelse av saken:
**Lenke til MAL**


# Kommunikasjon, dokumentasjon og implementering av arkitekturbeslutninger

## Kommunikasjon og dokumentasjon
Arkitekturstyret er ansvarlig for å kommunisere beslutninger som er tatt i egnete kanaler slik at alle som er interessert i beslutningene skal kunne bli informert.
Styret har også ansvaret for at beslutningene blir dokumentert på et egnet sted som er tilgjengelig for alle slik at man kan gjenfinne beslutningene på et senere tidspunkt.

_(peter: I am not sure the Arkitektur**styre** can/should have the operational responsibilitites for communcation and/or documenatation. Seen from a RACI perspective, I judge/agree that they are "**Accountable**", but not "**Responsible**". That is, I think the responsibilitiy for performing the tasks to document and communicate the decisions made by the Arkitekturstyre must be assigned to a role directly associated with the Arkitekturstyre...  whichever role that is...)_ 

Arkitekturstyret er ansvarlig for å kommunisere hvordan og når beslutningen skal operasjonaliseres i egnete kanaler slik at alle som er interessert kan vurdere hvordan deres løsning vil bli påvirket av implementeringen.
Rådet er også ansvarlig for å dokumentere operasjonaliseringen på et egnet sted som er tilgjengelig for alle slik at man kan gjenfinne operasjonaliseringen til enhver tid.

# Etterlevelse
Alle produkt- og prosjektteam er forpliktet til å ha kjennskap til (eller gjøre seg kjent med) arkitektur-rammeverket. Arkitektur-rammeverket skal følges i utvikling av programvare og ved innkjøp av digitale løsniger.

Ledende IT-arkitekt har et særlig ansvar for å ha kjennskap til arkitektur-rammeverket og være en diskusjonspartner for teamene ved behov.

_(peter: here, I would instead suggest: "Representantene i Arkitekturrådet har et særlig ansvar for å ha kjennskap til arkitektur-rammeverket og være diskusjonspartnere og veivisere for teamene ved behov."_

# Kontinuerlig forbedring av arkitektur-rammeverket
Alle utviklings- og prosjektteam samt arkitekter og andre personer i FHI som har innspill skal kunne komme med endringsforslag av arkitektur-rammeverket til arkitekturstyret. Endringsforslag skal kunne fremmes fortløpende i egnete kanaler og arkitekturstyret skal vurdere disse. Innmelder skal kunne få en tilbakemelding om innspillet innen rimelig tid.
Beslutninger som arkitekturstyret vurderer å være utenfor deres mandat skal løftes til neste nivå (f.eks. porteføljstyret eller TL) ved behov. 

# Prosjekter og produkter
Utviklingsteam med ansvar for produkter (produktteam) og utviklingsteam med ansvar for prosjekter (prosjektteam) skal kunne få råd om og godkjenning av arkitektur-design av arkitekturstyret.
Teamene skal gjennomføre en selv-vurdering av designet og basert på utfallet av denne møte i arkitekturrådet for å få en godkjenning av designet, dvs. før utviklingen starter.

Prosjekt- og produktteam SKAL møte i arkitektur-rådet hvis selv-vurderingen tilsier at:

* utviklingen innebærer et nytt design eller en re-design som ikke er iht. omforente arkitektur-prinsipper: gjennomgang av designet i arkitekturstyret
* utviklingen berører virksomhetskritiske løsninger (f.eks. fellestjenester): gjennomgang av designet i arkitekturstyret
* utvikling av nye løsninger: gjennomgang av designet i arkitekturstyret
* utprøving gjennom en PoC: informasjon til arkitekturstyret samt gjennomgang av design før man går over i en mer omfattende utviklingsfase
* utviklingen baserer seg på omforente arkitektur-prinsipper: informasjon til arkitekturstyret (ingen møteplikt)


