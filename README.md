# Notappen 🎵

Skriv din egen melodi i webbläsaren – ett notskrivarverktyg för musikundervisningen
(årskurs 4–9, Chromebook-vänligt). Eleverna skriver själva; inga färdiga melodier.

**Live:** https://mrmusic1974.github.io/Notappen/

## Funktioner

- **Klicka i notsystemet** för att sätta noter på linje eller i mellanrum
- **G-klav, F-klav eller piano** (båda klaverna tillsammans)
- **Tonarter:** alla 15 durtonarter – kors-tonarterna G, D, A, E, B, F♯ och C♯
  samt b-tonarterna F, B♭, E♭, A♭, D♭, G♭ och C♭ – med förtecken i rätt ordning
  och placering i både G- och F-klav, som påverkar ljudet och MIDI-exporten
  (internationell notation B♭ och B)
- **Taktarter:** 2/4, 3/4 och 4/4
- **Notvärden** i egen rad (helnot, halvnot, fjärdedel, åttondel, sextondel) och
  **punkterade** för sig i raden under – alla fem värdena finns punkterade
  (punkterad helnot till punkterad sextondel) – plus pauser i alla värden
  via Paus-knappen. Flaggor, pauser och F-klav som riktig notgravyr (v1.9.2: graverade
  flagg- och pausglyfer; sextondelspaus av två åttondelsglyfer)
- **Förtecken** per not: kors ♯, b ♭ och återställning ♮
- **Taktmatte** under varje takt (t.ex. 3/4 pulsslag) med färg: grön = full takt
- **Uppspelning** med riktigt pianoljud (samplingar, se nedan), tempo, loop och
  metronom; aktuell not markeras
- **🎹 Se din melodi spelas på piano:** knapp under notraderna öppnar en
  klaviatur (minst tre oktaver C3–C6, vidgas efter melodins omfång,
  mitten-C markerad med prick, tonnamn på vita tangenter). Tangenterna
  tänds i synk med uppspelningen – även båda systemen samtidigt i
  pianoläge – och slocknar vid notslut. Klicka på en tangent för att
  höra den; hovra över en not så tänds motsvarande tangent.
  Bredvid pianoknappen finns en extra ▶ Spela/⏹ Stopp-knapp i synk med
  huvudknappen, så man slipper scrolla upp vid många notrader.
  Klaviaturen döljs vid utskrift
- **Redigering:** klicka på en not för att flytta den tonsteg upp/ner, byta förtecken
  eller ta bort; **🧽 Radergummi** suddar enskilda noter/pauser med ett klick
  (Esc eller knappen igen stänger av); ångra. G-klaven är en riktig
  graverad klavform med spiralen runt G-linjen (v1.9.1; formen från
  Wikimedia Commons "GClef.svg", public domain). Flaggor och
  fjärdedels-/åttondelspauser är graverade glyfformer från Wikimedia
  Commons ("UpSingleFlag.svg", "DownSingleFlag.svg", "QuarterRest.svg",
  "8thRest.svg" av っ, CC BY 2.5); knappikonerna för klav/paus är
  inline-SVG av samma glyfer i stället för musik-Unicode
- **Dynamiska rader:** plusknappen ➕ till höger om en rad lägger till en ny rad
  med fyra takter under den (upp till 64 takter); minusknappen tar bort sista raden
- **Tonnamn** kan visas på noterna
- **Notavstånd** skalar med notvärdet; täta takter med sextondelar blir
  automatiskt bredare (scrolla i sidled) så noterna aldrig krockar

## Spara på tre sätt

1. **Automatiskt** i webbläsaren (localStorage) – samma Chromebook nästa lektion,
   melodin ligger kvar. Indikatorn visar ”Sparat ✓” med klockslag.
2. **💾 Spara fil / 📂 Öppna fil** – projektfil (.json) med hela melodin
   (noter, klav, tonart, taktart, tempo, titel) för att fortsätta på en annan dator.
3. **🎧 Ladda ner MIDI** för Soundtrap/DAW, och **🖨️ Skriv ut** för papper/PDF.

## Importera MIDI

**📥 Importera MIDI** läser Standard MIDI Files (format 0 och 1) direkt i
webbläsaren – till exempel en melodi exporterad från Soundtrap. Tempo,
taktart (2/4, 3/4, 4/4) och tonart läses ur filen. Har filen flera spår
med noter väljer eleven vilket som är melodin; i pianoläge går det också
att importera två spår samtidigt till G- och F-klav. Noterna kvantiseras
till sextondelsrutnätet (punkterade värden behålls), ackord förenklas till
högsta tonen, pauser fyller luckorna och långa noter över taktstreck
delas upp per takt eftersom appen inte har bågar. Efter importen visas en
sammanfattning av vad som förenklades. Max 64 takter importeras.

## Teknik

En enda statisk `index.html`, ingen byggprocess. Ljud via Web Audio:
riktiga pianosamplingar i `samples.js` (21 MP3-samplingar base64-kodade,
C2–C7 var tredje halvton, totalt ca 1,8 MB, laddas vid första
uppspelningen) med en
synth som reserv om samplingarna inte kan laddas. Tonhöjder, förtecken,
taktmatte, MIDI-export och -import (inklusive rundresa export→import), spara/öppna-rundresa, notavstånd och
samplingval är verifierade med automatiska kontroller.

## Pianoljud – licens

Pianoljud: [Salamander Grand Piano](https://archive.org/details/SalamanderGrandPianoV3)
av Alexander Holm (Yamaha C5), licens
[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
MP3-filer via [Tone.js](https://tonejs.github.io/audio/salamander/).

Byggd tillsammans med Johan Lindeberg, musiklärare på Trönninge skola, Varberg.
