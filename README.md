# Morse Radio

En fristående radiosida med fyra MorseOps-kanaler (15, 20, 25 och 30 WPM), fem CNN-nyhetsströmmar i Morse och en svensk Ekot-spellista med inställbar teckenhastighet och Farnsworth-hastighet.

## Öppna lokalt

Öppna `index.html` i en webbläsare. Ingen installation eller lokal server behövs. Internetanslutning krävs för radiosändningarna och nyhetsflödena.

Tryck på **Hämta & spela senaste** för att spela Ekots rubriker i följd. Välj teckenhastighet, Farnsworth och tonfrekvens innan du startar. Spelaren visas längst ned på sidan.

Teckenhastighet, Farnsworth och tonfrekvens sparas automatiskt i webbläsaren på den aktuella enheten. Inget konto eller någon backend behövs.

## Öppna på telefonen hemma

Om datorn och telefonen är anslutna till samma wifi kan datorn visa sidan på det lokala nätverket:

1. Öppna Terminal i den här mappen och kör `python3 -m http.server 8000 --bind 0.0.0.0`.
2. Ta reda på datorns lokala IP-adress i nätverksinställningarna.
3. Skriv `http://DATORNS-IP:8000` i telefonens webbläsare, till exempel `http://192.168.1.25:8000`.

Terminalfönstret behöver vara öppet medan sidan används, och datorn och telefonen behöver vara på samma wifi. För åtkomst även utanför hemmet behöver sidan publiceras på en webbhost, till exempel Cloudflare Pages. En publicerad adress kan normalt öppnas av andra som får länken; välj åtkomstskydd om du vill hålla den privat.
