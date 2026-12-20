# Bidra til Spill på norsk

Vil du oversette et spill, forbedre en oversettelse eller hjelpe med testing? Du trenger ikke gjøre hele jobben alene. AI-agenter kan hjelpe med både oversetting, verktøy og kvalitetssikring, mens du styrer språk, stil og viktige valg.

## Begynn med begrepene

Før oversettingen starter, lar vi AI-en se gjennom spillets tekster og foreslå en begrepsliste. Den bør samle navn, steder, gjenstander, evner og uttrykk som går igjen. Vi har allerede bestemt oss for enkelte begreper i prosjektene våre. Sjekk derfor eksisterende oversettelser og dokumentasjon før du velger nye.

Et startprompt kan være:

> Se gjennom tekstene før du oversetter. Finn tilbakevendende begreper, navn og uttrykk, og foreslå norske oversettelser. Marker tvetydigheter og ting som trenger kontekst. Lag også en kort stilguide for tone, tiltale og humor. Vent med oversettingen til jeg har gjennomgått forslagene.

Begrepslisten og stilguiden følger deretter med til alle agentene. Nye valg underveis føres tilbake til samme liste.

## La én agent koordinere

I vårt arbeid brukte vi Astra Light som koordinator, med tre Luna-agenter som oversatte dialog. Andre modeller kan også brukes. Det nyttige er arbeidsdelingen: én agent holder oversikt, fordeler avgrensede oppgaver og samler resultatene.

Et prompt til koordinatoren kan være:

> Del dialogen mellom tre oversetteragenter, helst etter scene eller figur, slik at sammenhengen bevares. Gi alle samme begrepsliste og stilguide. La dem arbeide i separate filer uten overlapp. Samle resultatene, kontroller at ingen tekster mangler, og se etter inkonsekvente begreper og ulik tone.

Til oversetteragentene:

> Oversett til naturlig norsk bokmål etter vedlagt begrepsliste og stilguide. Bevar tekst-ID-er, plassholdere, formatering og kontrollkoder nøyaktig. Bruk konteksten til å bevare figurens stemme og meningen i dialogen. Marker usikkerheter fremfor å gjette. Ikke endre filer utenfor oppgaven din.

La gjerne en egen gjennomgang kontrollere språk og sammenheng etterpå. AI-kontroll erstatter ikke å lese og spille selv.

## Ulike spill trenger ulike løsninger

**Spill med egne språkfiler** er ofte enklest. A Short Hike lar oss installere oversettelsen ved å kopiere inn én språkfil.

**Unity-spill** varierer. For Lil Gator Game, Untitled Goose Game og Yooka-Laylee bruker vi BepInEx og egne språktillegg. Den [felles grafiske installatøren](https://github.com/mortelil/spill-pa-norsk-installer) pakker dette sammen og kontrollerer spillversjonen før installasjon. Et nytt spill trenger fortsatt egne tilpasninger og testing. Windows gjennom Proton og native Linux kan kreve forskjellige oppsett.

**Spill som kjøres i emulator**, som Zelda-prosjektene våre, trenger spillspesifikke verktøy for tekstformat, pakking og modlasting. Undersøk først hvilken spillversjon og emulator prosjektet støtter. Oversettelsen leveres som en patch eller mod til brukerens egen spillkopi; fremgangsmåten står i hvert spillrepo.

## Test det spillerne faktisk ser

Prøv menyer, dialog og språkvalg i spillet. Se etter tekst som blir kuttet, manglende æøå, ødelagte plassholdere og oversettelser som ikke passer situasjonen. Test også installasjon og fjerning.

Du kan bidra med små ting: en bedre formulering, et skjermbilde av en feil eller testing på en plattform vi mangler. Opprett en sak i det aktuelle spillrepoet, eller send inn et endringsforslag. Oppgi gjerne spillversjon, plattform og hvor i spillet du fant problemet.
