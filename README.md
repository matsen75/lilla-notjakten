# Lilla notjakten

Ett notläsningsspel för barn med Noto-ugglan. Barnet skriver sitt namn, väljer en djurfigur och lär sig noter och musiktecken en i taget genom att trycka på rätt svar bland fyra stora knappar.

**Spela:** https://matsen75.github.io/lilla-notjakten/

## Innehåll

- **G-klaven** och **F-klaven**: från mitten-C till hela notsystemet, med minnesramsor för linjer och mellanrum.
- **Notvärden och tecken**: hel-, halv- och fjärdedelsnoter, åttondelar, pauser, punkterade noter, förtecken, dynamik (pp–ff), taktarter, taktstreck, repris och fermat.
- **Båda klaverna**: blandat för den som kan allt.
- Stjärnor låser upp nya nivåer, och efter var fjärde lektion kommer en **boss** där tecknen glider fram över notraderna.
- Klistermärken, poäng och svit-räknare. Framstegen sparas i webbläsaren.

Lägg till `#lasupp` i adressen för att låsa upp alla nivåer.

## Installera som app

Spelet är en PWA och fungerar utan nät när det väl laddats.

- **iPhone/iPad:** öppna länken i Safari → Dela → *Lägg till på hemskärmen*.
- **Android/Chrome/Edge:** öppna länken → menyn → *Installera app*.

## Filer

| Fil | Vad |
|---|---|
| `index.html` | Hela spelet (HTML, CSS och JavaScript) |
| `manifest.webmanifest` | App-namn, färger och ikoner |
| `sw.js` | Service worker för offline-läge. Höj `VERSION` när filerna ändras. |
| `icons/` | Appikoner |
