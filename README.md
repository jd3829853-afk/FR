[README.md](https://github.com/user-attachments/files/35921289/README.md)
# Förrädarna – Spelet

## Start lokalt
- Installera Node.js 18 eller senare.
- Kör `npm start` i projektmappen.
- Öppna `http://localhost:3000`.

## Publicering på Render
Lägg till en Environment Variable i Render:
- Key: `HOST_CODE`
- Value: välj en hemlig kod som bara spelledaren känner till.

Spelledaren anger koden på startsidan. Spelarna väljer Spelarvy, skriver namn och tar en selfie. De går automatiskt med i det aktiva rummet.

## TV-vy
Öppna `https://DIN-ADRESS/tv?code=SPELKOD` på datorn som är ansluten till TV:n. Byt `DIN-ADRESS` mot spelets adress och `SPELKOD` mot rummets kod som visas hos spelledaren.

## Manuellt spelledarläge
Manuell spelledning är förvalt. Spelledaren styr hela tempot från spelledarvyn:
1. Starta uppdraget och avsluta det när du vill.
2. Visa resultat och dela ut eventuell belöning.
3. Starta diskussionen och öppna omröstningen när alla är redo.
4. Stäng omröstningen och avslöja den utröstade när du vill.
5. Starta mordfasen, låt förrädarna välja i hemlighet och avslöja offret när du vill.
6. Starta nästa uppdrag när det passar.

Tider kan fortfarande ställas in. Om manuell spelledning stängs av används de automatiska tidsgränserna för uppdrag, diskussion, omröstning och mordfas. Avslöjandena styrs fortfarande av spelledaren.

## Spel och lagring
Roller delas ut privat när spelet startas. Uppdragen väljs slumpmässigt ur uppdragsbanken. Spelarnas bilder och spelstatus lagras i serverns minne medan processen kör; en omstart av servern nollställer rum och deltagare. Permanent lagring ingår inte i denna version.


## Samlad slutversion
Den här ZIP-filen innehåller hela projektet med samlade förbättringar: manuell spelledning, spelarporträtt runt röstbordet, låsta röster och mordval (servern avvisar ändringar efter låsning), privata roller som kan visas och döljas, dramatiska avslöjanden, sköldskydd och final när tre spelare återstår.
