# Förrädarna – Spelet

## Start lokalt
- Installera Node.js 18 eller senare.
- Kör `npm start` i projektmappen.
- Öppna `http://localhost:3000`.

## Viktigt vid publicering på Render
Lägg till en Environment Variable i Render:
- Key: `HOST_CODE`
- Value: välj en hemlig kod som bara spelledaren känner till.

Spelledaren anger den här enda koden på startsidan. När spelledaren loggar in skapas (eller öppnas) det aktiva spelrummet. Spelarna behöver ingen kod: de väljer Spelarvy, skriver namn och tar en selfie. De går automatiskt med i det aktiva rummet.

Bilderna lagras i spelets minne medan serverprocessen kör. Den här prototypen har ännu inte permanent bild-/spelardatalagring; en omstart av servern nollställer rum och deltagare.
