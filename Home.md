# Displayserver

# Oversikt

Dette prosjektet er ment som en Java implementasjon av en display server med fokus først på X Core protokollen, vindussystemet som kjører på Linux/Unix.

## FoU mål

Svært lite systemprgramvare på Linux/Unix skrives i Java eller C#. Dette er ikke optimalt siden det er store fordeler og nesten ingen ulemper ved dette:

 - ingen peker-relaterte sikkerhets problemer slik som buffer overruns og dangling references.
 - langt færre minnelekasjer, Java har garbage collection.
 - like rask kjøring, om ikke raskere enn C kode (raskere minneallokering, kan eliminere virtuelle kall compile time, smartere inlining. Mye moderne C kode har "hjemmesnekra" virtuelle kall ala int (*do_something)() uten tanke på at dette egentlig er virtuelle kall)
 - langt bedre utviklingsverktøy og støttefunksjoner.
 - langt enklere unit-testing.
 - mye innebygd bibliotekfunksjonalitet som er duplisert i C prosjekter, slik som datatyper (lister, hashmaps, ...), XML og annen filparsing, tekststreng-håndtering, character sets osv.
 - generics støtte i Java gir bedre typesjekking og bedre kodekvalitet.
 
 Ulemper:
  - må ha en egen VM men ikke om en har en AOT kompilator (som også har prosjekt for...)
  - tar noe tid å kjøre garbage collection, men ikke viktig for ikke-tidskritiske programmer som en displayserver (vil knapt merkes på grafikkoppdatering, mye minne vil være statisk allokert uansett). Om en har en AOT-kompilator så kan en tilgjengeliggjøre et eget kall for manuell frigjøring av objekter, så blir akkurat som delete i C++ men med runtimesjekk på dangling references)
  
  
Det er også en målsetning å lære meg grafiske systemer, hva som skjer mellom displayserver og hardware
 - forskjellige tegnemoduser, dvs. Porter-Duff
 - skjønne layering av vinduer og retegning av tidligere obskurte områder.
 - skjønne offscreen buffering.
 - lære Cairo grafikk-APIet.
 - skjønne hvordan buffere på grafikk-kort håndteres og hvordan dette er eksponert via eksisterende APIer til Linux-kjernen.
 - skjønne hvordan input events propageres fra Linux kjernen.
 - lære Java nio APIet.
 - mulig optimalisering via OpenGL
 
I tillegg hadde det vært morsomt om kunne transpilere kildekoden til Javascript slik at en kan kjøre hele X serveren i en 
nettleser og så gjøre kommunikasjon via websockets, det mapper ganske bra over. En kan gjøre rendringen i en HTML5 canvas. Da fungerer dette som en lav-båndbredde remote desktop for Linux-maskiner rett til nettleseren. 

## Kanskje-mål
 - basis tegneoperasjoner for støtte legacy modusene i X Core protokollen (software rendering siden grafikkmodusene der ikke stemmer overens med hva en finner i grafikk-kort).
 - på lang sikt, kanskje implementere wayland-protokollen i samme displayserver slik at en kan benytte window managere som ikke har blitt portet til wayland med applikasjoner som snakker over wayland protokollen. Slik som det er i dag så er ikke dette mulig.

## Ikke-mål
 - implementere de mest obskure funksjonalitetene i X-protokollen.
 - støtte alle X extensions, men kunne gjerne støttet XRender som har tegneoperasjoner som kan benyttes av moderne GUI toolkit (om kun X Core er tilgjengelig så vil GTK rendre på applikasjonen med Cairo og så gjøre GetImage/PutImage for å kopiere over, noe som medfører mye datakopiering).
 
# Status

Har en implementasjon som kan kjøre GTK applikasjoner noenlunde knirkefritt og også starte noen få legacy applikasjoner (de som bruker Xt, Athena og andre eldre widget toolkits).
GTK applikasjoner er enklere å støtte siden når ikke har XRender extension implementert så bruker de mest GetImage/PutImage og har ikke

Har unit-testet kode for å håndtere layering av vinduer men ikke implementert alt som trengs.
En del unit-tester for semantikken i X Core protokollen, er en god del corner cases med hvilke events som rapporteres tilbake til applikasjonene og passer bra for å unit-teste siden er fort at brekker denne funksjonaliteten.

Rendring og event-håndtering skjer mot eksisterende x.org server, dvs åpner et X-vindu som opererer som framebuffer for visning. Dette for å gjøre utvikling enklere, slipper å debugge rett mot grafikk-kort. Over tid bør en implementere dette mot Linux, har et abstraksjonslag som tillater dette og bør være greit å lage JNI-kall mot Linux.


# Design

## Overordna design-mål

 - mest mulig av koden er helt uavhengig av X Core protokollen eller X generelt. Layering av vinduer er helt generelle algoritmer som kan modulariseres og gjenbrukes i andre prosjekter, f.eks en browsermotor. Tilsvarende for buffer management, datamodell for å støtte multiple skjermer og vise vindu over flere av disse osv.
 - punktet ovenfor gjør det også mulig en gang i fremtiden å legge til wayland støtte med en delt datamodell med X Core protokollen.
 - kjøre alt sammen på en enkelt tråd ved å bruke Java nio for en asynkron IO implementasjon. Forenkler koden og reduserer risikoen for synkroniserinsrelaterte problemer.

## NIO

Displayserveren anvender Java NIO, dvs at den har en asynkron event-løkke hvor den i en og samme tråd gjør select() på alle connections og så leser inn i ByteBuffer og parser derifra om er en komplett melding (X protokollen har meldingslengde i en av første bytesene i alle meldinger).

Er lagd en generisk server for dette som tar seg av alle detaljene slik at brukeren kun trenger sende inn et objekt med metoder for å sjekke om noe er en komplett melding og en metode for å dekode og prosessere meldingen, serveren tar seg av å lese inn i ByteBuffer inntil en komplett melding er tilgjengelig og også tar seg av alt av ByteBuffer håndtering før og etter dekoding av innkommende meldinger. Skriving er også håndtert asynkront, dvs. en anvender-supplert metode kalles når det er tilgjengelig kapasitet for skriving til en socket.

Siden async server modulen er generisk kunne den også benyttes til servere for andre protokoller slik som en webserver. Nginx benytter seg av asynkron I/O på samme måte men har antakelig en threadpool i tillegg for maks utnyttelse av CPU-kapasitet.

For en display server behøvs bare en tråd, brukeren oppdaterer som regel bare grafikk i ett vindu av gangen og det meste av CPU-intensitiv prosessering er i dag flytta til GPUen på grafikk-kortet.

## Tegneoperasjoner

X Core (og X Render extesion, om implementerer denne) har basis kall for tegneoperasjoner, slik som tegning av linjer, rektangler, ellipser med mer.

### Tegneoperasjoner i copy modus

For X Core operasjoner som er copy-modus (dvs. fargen i framebuffer eller offscreen buffer erstattes helt med fargen i graphics contexten det tegnes med) så er dette støttet av de fleste grafikkkort og biblioteker.
Her har jeg valgt å benytte meg av [Cairo biblioteket](https://www.cairographics.org/). Dette biblioteket benyttes ofte av applikasjoner, og av widget rammeverk som GTK men burde også kunne benyttes på serversiden. Dette gir da en abstraksjon for tegning som muliggjør å f.eks bytte til OpenGL ES for aksellerert rendering, Cairo har allerede støtte for dette som en av mange mulige "devices" den kan rendre til.

### Legacy modus

X Core har en bråte med legacy moduser for å kombinere tegneoperasjoner med området som blir tegnet på, slik som And, Xor, Nor osv. Disse er bitwise operatorer mellom fargeverdien som det tegnes med og det som er i framebuffer, og stemmer dårlig overens med Porter-Duff modusene. Disse må eventuelt implementeres i software ved at tegneoperasjonenen utføres der. Største problemet her er antakelig linjetegning av diagonale linjer siden tegnealgoritmen her ikke er samme som grafikkkort benytter og dermed vil diagonale linjer i denne modusen ikke være helt som de som er i copy-modus.

Det er mulig en kan gjenbruke pixman C biblioteket for basis tegneoperasjoner, dette benyttes til software rendering i Cairo og i x.org serveren og ser ut som kan sette callbacks for get_pixel og set_pixel, da kan det hende bitwise modusene kan implementeres i dette iom at serveren ikke er multithreadet (get_pixel og set_pixel funksjonspekerne er globale variabler og måtte i så fall synkroniseres på om multiple tråder skulle gjøre software renderinga)

### Datamodell

Det er datamodell på plass for å håndtere display modes, multiple skjermer osv. om en skulle finne på å supportere Xinerama extension. Wayland har også støtte for multiple skjermer, om det skulle være noe for fremtiden.

# Utviklingsmetode

Implementert etter [spesifikasjonen](https://www.x.org/releases/X11R7.7/doc/xproto/x11protocol.html), så bare testet applikasjoner og fikset bugs på serversiden inntil fungerer. Bugs er stort sett feil i enkoding og dekoding av meldinger siden dette er en binær protokoll hvor en må implementere enkoding og dekoding selv, ofte er feil byte order problemet.

Kode er skrevet med tanke på mest mulig testbarhet via unittester, med interfaces for grafifikkdrivere og andre eksterne avhengigheter som en kan da benytte seg av mock-rammeverk (Mockito) for å teste. Har tester for en del, nå som strukturen er på plass.
