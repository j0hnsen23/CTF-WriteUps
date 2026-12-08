# Writeup: 1. Desember (Julespill)
## Oppgaven
- Patchlaus Per og Sniffersen er tilbake, og i år har de juleoppdrag til deg! Etter fjorårets rampestreker har de roet seg litt ned. Denne gangen har de ikke kidnappet julenissen inn i cyberverdenen, men brukt førjulstiden på å lage utfordringer og nøtter innen cybersikkerhet, med hjelp fra årets Cyberlandslag. Disse kan du bryne deg på gjennom hele desember.

- MERK: Flagget i oppgaven er delt i fem biter som er gjemt rundt i spillet. Du trenger ikke å finne dem i riktig rekkefølge.
# Writeup: Julespill-platformeren (JuleCTF 2026)

## Fremgangsmåte

### 1. Leste spillkoden
Jeg åpnet JS-fila i DevTools og fant konstantene som styrer fysikken:

```js
var JUMP_FORCE = 880;
var GRAVITY = 1800;
var COOKIES_NEEDED = 100;
```

880 i hoppkraft gir en makshøyde på rundt 215 px, altså litt over tre ruter. Det er for lite til å nå flaggene.

### 2. Økte hoppkraften
Jeg brukte Script Override i Firefox (Debugger, høyreklikk på fila og *Add script override*) og endret `880` til en høyere verdi. Etter at siden var lastet inn på nytt, nådde jeg opp til flaggstengene.

### 3. Brannmuren
Koden viser at brannmuren forsvinner når bryterne står i riktig fargekombinasjon (`red`/`green`/`blue`). Den riktige kombinasjonen var `blue,red,green`.

### 4. Pepperkakene
Telleren lagres i cookien `pepperkaker` som ID-er skilt med punktum. Når det er 100 av dem, får man den siste delen. Endte med å endre til at antallet man trengte var 0 pepperkaker.

### 5. Secret-banen
Spillet velger bane ut fra URL-parameteren `level`, og i koden finnes en bane som heter `secret`. Den nås med `?level=secret`. Der står den fjerde flaggstanga.

## Flagg
```
JUL{velkommen_til_julectf_2026_ha_det_moro_og_lykke_til_med_alle_oppgavene}
```

## Lærdom
All spill-logikken kjører i nettleseren. Fysikk, cookies og baner kan derfor leses og endres av spilleren.
