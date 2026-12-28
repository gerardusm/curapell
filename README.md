# Curapell

Webapp (PWA) per seguir la rutina facial amb l'aparell TriPollar Stop VX2: passos guiats amb temporitzador, il·lustració de la zona a tractar i calendari de sessions.

## Funcions
- **Avui:** indica si toca sessió i permet començar la rutina (temps màxims del protocol, uns 35 min).
- **Sessió guiada:** 14 passos (radiofreqüència amb llum taronja i DMA amb llum blava, amb pausa i botó «Continua» entre passos), temporitzador, avís sonor, +30 s i navegació entre passos.
- **Calendari:** fase de xoc (Dl, Dc, Dv fins al 28 de gener de 2027) i manteniment (Dl i Dv). Les sessions es poden moure arrossegant-les.
- **Instal·lable:** al mòbil Android, obre la web amb Chrome i tria «Instal·la l'aplicació». Funciona sense connexió.

Les dades (historial i canvis de dia) es guarden només al navegador de cada dispositiu.

## Estructura
- `index.html`: tota l'app (HTML, CSS i JavaScript sense dependències).
- `manifest.webmanifest`, `sw.js`, `icons/`: fitxers de la PWA.
- `face.jpg`, `logo.svg`, `icon.svg`: imatges.
- `.github/workflows/pages.yml`: publicació automàtica a GitHub Pages en cada push a `main`.
