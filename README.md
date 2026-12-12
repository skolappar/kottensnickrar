# Kotten snickrar

Kotten snickrar is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://kottensnickrar.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/kottensnickrar

> Mät öppningen med linjalen och välj var brädan ska sågas så att hyllan passar. Allt talas på svenska – inget måste läsas. Tränar mätning av längd, åk 1–3.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Mät öppningen med linjalen och välj var brädan ska sågas så att hyllan passar. Allt talas på svenska – inget måste läsas. Tränar mätning av längd, åk 1–3.

![Kotten snickrar](public/kort.png)

**Spela:** https://kottensnickrar.skolappar.org · **På Skolappar:** [skolappar.org/app/kottensnickrar](https://www.skolappar.org/app/kottensnickrar) · öppen källkod (MIT)

## Om appen

Kotten snickrar hyllor till sitt trädhus. Varje runda finns en öppning i väggen som ska fyllas,
och en bräda som ligger på arbetsbordet med en linjal under.

Barnet läser av hur bred öppningen är och pekar på en av tre stora brickor: såga vid 5, 6 eller
7 centimeter. Stämmer längden glider biten in i öppningen och blir en hylla. Är den för kort
eller för lång syns det direkt – en genomskinlig bit visar hur långt den når – och Kotten
funderar en stund. Det kostar ingenting att prova igen, och efter två försök börjar rätt bricka
lysa.

- Nivå 1: brädan börjar vid linjalens noll, öppningen är 3–7 cm.
- Nivå 2: längre öppningar, upp till 12 cm.
- Nivå 3: brädan börjar en bit in på linjalen, så barnet måste räkna från brädans egen kant i
  stället för från noll – det vanligaste felet när man lär sig mäta.

Åtta hyllor per runda, ungefär 3–5 minuter. Stjärnor och en prickrad visar hur det går, och
resultatrutan säger hur många av åtta som blev rätt. Hjälpknappen (linjalen) lägger öppningens
bredd mot linjalen så att barnet kan läsa av den.

Tränar Lgr22 MA.1-3.3.3: ”Jämförelser och uppskattningar av storheter. Mätning av längd, massa,
volym och tid med vanliga nutida och äldre måttenheter.” Samt MA.1-3.1.8:
”Rimlighetsbedömning vid uppskattningar och beräkningar.”

Gratis, ingen inloggning, ingen reklam, inga länkar ut. Fungerar på iPad, dator och mobil, med
ljud och uppläsning på svenska som kan stängas av.

## Läroplanen

Kotten snickrar följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Taluppfattning och tals användning:** Rimlighetsbedömning vid uppskattningar och beräkningar. (MA.1-3.1.8)
- **Matematik, åk 1–3 – Geometri:** Jämförelser och uppskattningar av storheter. Mätning av längd, massa, volym och tid med vanliga nutida och äldre måttenheter. (MA.1-3.3.3)

## Om Skolappar

Kotten snickrar är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kotten snickrar körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.mjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
