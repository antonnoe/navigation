@AGENTS.md

## Wat dit is

navigation: route-assistent voor Nederlanders die tussen Frankrijk en Nederland rijden. Live GPS-positie op een kaart, streekverhalen per departement (96 Franse departementen), marktmeldingen (nog niet gevuld) en een spraak-gids met twee stemmen (veiligheid en toergids). Bron: README.md.

## Live adres

Niet in de repo vastgelegd.

## Opbouw

- `src/app/`: App Router met één pagina (`page.tsx`), `layout.tsx` (titel "Routeplanner"), `globals.css` en iconen. Geen API-routes.
- `src/components/`: `NavigationMap.tsx` (Leaflet-kaart en GPS), `SpeechEngine.tsx` (spraak), `SettingsPanel.tsx`, `PreDrivePanel.tsx`, `EmergencyButton.tsx`.
- `src/lib/navigatie/`: `streek-verhalen.ts` (verhalen per departement), `departementen.ts` (laden van de departementsgrenzen), `geo-helpers.ts`, `events.ts` (wekelijkse markten, lijst nog leeg).
- `public/data/departementen.geojson`: vereenvoudigde departementsgrenzen, als statisch bestand geserveerd.
- `scripts/simplify-departementen.mjs`: maakt dat geojson-bestand uit de bron gregoiredavid/france-geojson.

## Techniek

Next.js 16, React 19, TypeScript 5, Tailwind CSS 4, ESLint 9. Kaart met Leaflet, geografische berekeningen met Turf. Spraak via de ingebouwde Web Speech API van de browser. Scripts: `npm run dev`, `build`, `start`, `lint`. Alles draait in de browser, er is geen eigen server-API.

## Externe diensten en namen van omgevingsvariabelen

- Kaarttegels van CARTO (basemaps.cartocdn.com, stijl Voyager).
- Leaflet-markerafbeeldingen worden van unpkg.com geladen.
- De departementsgrenzen komen uit gregoiredavid/france-geojson op GitHub, alleen bij het draaien van het script.
- Geen omgevingsvariabelen in de code gevonden.

## Hoe het live gaat

Geen vercel.json, CNAME, Netlify-bestand of workflow in de repo. De README verwijst voor uitrol naar Vercel, maar een vastgelegde koppeling ontbreekt.

## Regels en besluiten

- De spraak-engine gebruikt bewust, tijdelijk, de gratis Web Speech API van de browser; dat is geen bug. Bron: README.md.
- Het onderzoek naar betere stemmen is gepauzeerd, niet afgekeurd: Piper TTS is afgevallen (GPL-3.0 en alleen persoonlijk gebruik), Google Cloud Text-to-Speech met Gemini-TTS is de beste kandidaat. De keuze tussen live TTS per instructie en vooraf ingesproken zinsdelen is nog niet gemaakt. Bron: README.md.
- Streekverhalen zijn statische tekst en kunnen eenmalig als audiobestand onder `public/audio/` worden gehost. Bron: README.md.

## Laatst nagelopen

Laatst nagelopen: 5 november 2026
