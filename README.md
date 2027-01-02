# Glufs

Två spel för barn som inte kan läsa än. Startskärmen har två val: **Mata Glufs**, ett lärandespel, och
**Natta Glufs**, en lugn kvällsrutin.

I Mata Glufs visar monstret i en tankebubbla vad det vill äta. Barnet
trycker på rätt sak eller drar den till munnen. Spelet har ingen text, bara bokstäver och siffror att öva på.

Spela: <https://paokarlsson.github.io/glufs/>

Installerbar webbapp utan konton och server, och den fungerar offline när den har öppnats en gång.

## Så spelar man Mata Glufs

- **Ett djur valt:** barnet spelar själv. För varje tugga växer halsduken på stickan. Efter sex tuggor rapar Glufs,
  får på sig halsduken och barnet väljer en present.
- **Flera djur valda:** mobilen skickas runt och en dold klocka går. Skärmen visar vilket djur som ger mobilen till
  vilket, och den som får den trycker på sitt djur. Magen kurrar mer och mer. Den som håller
  mobilen när Glufs rapar väljer presenten. Ingen åker ut.
- **Fel svar:** maten spottas ut och försvinner från bordet, så det går alltid att komma vidare.
- **Vuxensidan:** tryck på reglageknappen på startskärmen. Där syns framstegen och skärmloggen, och där väljer
  man vad som övas.

## Natta Glufs

En lugn kvällsrutin på några minuter. Den har inga uppgifter och inga fel svar. Går att öppna direkt med `#natta`.

1. Borsta Glufs tänder.
2. Välj en mössa.
3. Välj ett täcke.
4. Lägg de tre gosedjuren i sängen. Alla får plats.
5. Släck de tre lyktorna.
6. Klappa Glufs tills den somnar. Skärmen blir mörk och det är slut, utan knapp för en ny omgång.

Dova, varma färger (samma stickade bilder, dämpade av `mute`), långsamma rörelser, en svag speldosa och ingen vibration.

## Det här övas i Mata Glufs

| Område | Från | Till |
|---|---|---|
| Likadana | hitta samma sak | form, färg och mönster |
| Skuggor | tre skuggor | bara en del av saken syns |
| Storlek | störst | den mittersta |
| Antal | 1 till 3, lika många | plus upp till 9 |
| Mönster | varannan | antalet växer |
| Bokstäver | hitta samma bokstav | stor till liten bokstav |

Varje djur har sin egen nivå per område. Rätt på första försöket höjer nivån lite, en miss sänker den mer.
Bokstäverna kommer först efter åtta uppgifter. C, E, Q, U, W, X, Y, Z och Å saknar än så länge bilder och är inte med.

## Rösten

Glufs pratar med enhetens svenska röst (Web Speech API). Saknas den hörs bara ljudeffekterna,
men allt går att förstå av bilderna.

## Utseendet

Allt är stickat. Bilderna är vanliga SVG-ritningar i koden, och `knit` gör om dem till maskor när de visas första
gången: varje ruta får sin vanligaste färg och ritas som ett V. Väggar, bårder och täcken görs av `tile`.
Knappar, tallrikar och tankebubblan är filtlappar med tråckelstygn. Bokstäver och siffror stickas inte, för de ska
se ut som i skolan.

## Skärmloggen

Loggen visar hur spelet används, så att det går att förbättra. Vuxensidan visar en sammanfattning, och
**Exportera loggen** ger hela loggen som en JSON-fil (delningsmenyn på mobilen, nedladdning på datorn).

| Händelse | Innehåll |
|---|---|
| `skärm` | vilken skärm som visades och hur många sekunder |
| `tryck` | var på skärmen i procent, vilken knapp eller `utanför`, och om spelet var upptaget |
| `uppgift` | område, nivå, alternativ, svar i ordning, tid, uppläsningar, hjälphanden, om den avbröts |
| `present` | vad som valdes och mellan vilka |
| `paus` | appen lades i bakgrunden mitt i en uppgift |
| `kodfel` | felmeddelande och rad |

Filen har också en färdig `sammanfattning` och en `forklaring` av fälten. De senaste 4 000 händelserna sparas. Loggen
går att stänga av och radera på vuxensidan.

## Köra lokalt

```sh
python3 -m http.server -d site   # http://localhost:8000
```

Allt ligger i `site/index.html`: sakerna i `T`, uppgifterna i `MAKE`, presenterna i `GIFT`. Inget behöver byggas.

## Publicering

Varje push till `main` publicerar `site/` med GitHub Actions (`.github/workflows/pages.yml`). Under
Settings > Pages ska Source vara "GitHub Actions".

## Om din data

Framstegen (`mata-glufs-1`) och skärmloggen (`glufs-logg-1`) sparas bara i webbläsaren, i localStorage. Spelet skickar
ingenting av sig själv. Loggen lämnar enheten bara när en vuxen exporterar den. Den innehåller tider, tryck, svar, vilket
djur som spelade, skärmstorlek och webbläsarens namn (user agent), men inga namn och inget ljud.

## Källor

Typsnitten Grandstander och Andika ligger i `site/typsnitt/` med sina OFL-licenser. Bilder och ljud är ritade och
syntetiserade i koden.
