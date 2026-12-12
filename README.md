# Troslivet – hur Sverige tror, då och nu

Troslivet – hur Sverige tror, då och nu is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://troslivet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/troslivet

> Svenska kyrkan har gått från nästan alla till ungefär hälften. Möt Sveriges trosgemenskaper, följ kurvan över tid och lär dig skillnaden på religion och livsåskådning – 15 uppgifter i tre nivåer med förinspelad röst och förklaring efter varje svar.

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

Svenska kyrkan har gått från nästan alla till ungefär hälften. Möt Sveriges trosgemenskaper, följ kurvan över tid och lär dig skillnaden på religion och livsåskådning – 15 uppgifter i tre nivåer med förinspelad röst och förklaring efter varje svar.

![Troslivet – hur Sverige tror, då och nu](public/kort.png)

**Spela:** https://troslivet.skolappar.org · **På Skolappar:** [skolappar.org/app/troslivet](https://www.skolappar.org/app/troslivet) · öppen källkod (MIT)

## Om appen

Troslivet handlar om religionernas plats i Sverige i dag och hur den har förändrats. Varje uppgift är en ritad scen, en fråga och tre svarskort.

Nivå 1 – Vilka tror i Sverige? Svenska kyrkan som största gemenskap, frikyrkorna, moskéerna, synagogorna och den stora gruppen som inte räknar sig som religiös.
Nivå 2 – Då och nu: andelen medlemmar i Svenska kyrkan från 95,2 procent 1972 till 52,1 procent 2023, skilsmässan mellan stat och kyrka år 2000, religionsfriheten 1951 och invandringens betydelse för mångfalden.
Nivå 3 – Vad är vad? Begreppen religion och livsåskådning, skillnaden mellan att tillhöra och att tro, ateism, humanism och vad sekulär betyder.

Rätt svar ger en förklaring som både sägs och skrivs. Fel svar kostar ingenting – en uppmuntran kommer, och efter två fel pulserar rätt kort med förklaringen. Stjärna bara vid rätt på första försöket, max 15.

Rösten är förinspelad (omni) och frågan står också skriven, så appen fungerar i ett tyst klassrum. Ingen inloggning, inga länkar ut, ingen reklam, inga uppgifter om barn och inget sparas.

Källor: Lgr22 (Skolverket), religionskunskap åk 4–6 – RE.4-6.2.3 och RE.4-6.1.6. Siffrorna kommer från Svenska kyrkans egen medlemsstatistik 1972–2023.

## Läroplanen

Troslivet följer Lgr22 och tränar det här centrala innehållet:

- **Religionskunskap, åk 4–6 – Religioner och andra livsåskådningar:** Begreppen religion och livsåskådning. (RE.4-6.1.6)
- **Religionskunskap, åk 4–6 – Religion och samhälle:** Människors religiösa och livsåskådningsmässiga tillhörigheter i Sverige i dag samt hur detta har förändrats över tid. (RE.4-6.2.3)

## Om Skolappar

Troslivet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Troslivet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Bygg och testa lokalt

```bash
python3 mp3.py          # röstfiler (kräver SHIPHOLM_API_KEY i miljön)
python3 gor_ikon.py     # ikoner och og-bild
node verify.cjs         # 190+ kontroller: data, ritningar, fakta, röst, kodkrav
python3 -m http.server 8080 -d public
```

## Filer

- `public/data.js` – alla 15 uppgifter och de meningar appen säger
- `public/app.js` – spelet och alla ritade scener (SVG, inga bildfiler)
- `public/ljud/` – mp3 + `lines.js` (text → fil) + `rosten.js` (uppspelning)
- `verify.cjs` – statisk kontroll av data, fakta, rösttäckning och kodkrav

## Publicering

Push till `main` bygger appen på Shipholm. Ingen `rebuild_app` behövs.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
