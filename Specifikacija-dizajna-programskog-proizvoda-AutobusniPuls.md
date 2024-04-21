## 2.1. Opis slučajeva korištenja
![use case dijagram sustava](https://github.com/foivz/pi2024-zadace-filipmarkic/assets/150360331/4aa7c6d4-906a-4fdf-b94b-d5923b9bb0a1)

## 2.2. Specifikacija slučaja korištenja _Pregled detalja o autobusnim stanicama_

### 2.2.1. Detaljna specifikacija _Pregled detalja o autobusnim stanicama_
Naziv|Opis
-------------|----
Naziv| Pregled detalja u autobusnim stanicama u AutobusnomPulsu
Kratki opis| Korisnik unosi naziv autobusne stanice o kojoj želi saznati podatke
Sudionici| Korisnik
Okidači| Korisnik pristupa funkciji AutobusnogPulsa pregled detalja o autobusnim stanicama
Preduvjet| Korisnik je povezan na Internet
Stanje sustava nakon uspješnog izvršenja| Prikazani su podaci vezani uz pretraživanu autobusnu stanicu
Iznimke| Unesena je autobusna stanica koja ne postoji/ nije registrirana u sustavu
Stanje sustava nakon pojave iznimke| Dolazi upozorenje o pogrešnom/nepostojećem unosu naziva autobusne stanice
Standardni proces| (1) Korisnik ulazi u aplikaciju <br> (2) Korisnik navigira do sekcije Autobusne stanice <br> (3) Korisnik pretražuje autobusnu stanicu čije podatke želi saznati <br> (4) Sustav traži upisanu autobusnu stanicu <br> (5) Sustav pronalazi odabranu autobusnu stanicu <br> (6) Sustav prikazuje njene podatke na zaslonu uređaja
Alternativni procesi| (1-4) Kao i standardni proces <br> (5) Sustav nije uspio pronaći odabranu autobusnu stanicu <br> (6) Sustav vraća upozorenje korisniku o pogrešnom unosu naziva autobusne stanice 

### 2.2.2. Skice ekrana uključenih u _Pregled detalja o autobusnim stanicama_
![druga skica zaslona](https://github.com/foivz/pi2024-zadace-filipmarkic/assets/150360331/2f36388b-562c-4ff2-bbdc-f1a968321589)
### 2.2.3. Dijagram slijeda _Pregled detalja o autobusnim stanicama_
![prvi dijagram slijeda](https://github.com/foivz/pi2024-zadace-filipmarkic/assets/150360331/0cfdf425-3498-481f-8193-1a5df240e4a2)

### 2.2.4. Dijagram aktivnosti _Pregled detalja o autobusnim stanicama_
![prvi dijagram aktivnosti](https://github.com/foivz/pi2024-zadace-filipmarkic/assets/150360331/59f8887a-07e2-4ebe-8188-41d9f357061e)
### 2.2.5. Dijagram klasa _Pregled detalja o autobusnim stanicama_
![pravi pravi prvi dijagram klasa](https://github.com/foivz/pi2024-zadace-filipmarkic/assets/150360331/2e1cdb2d-2469-43af-ba9b-c6ae69b92fcc)


## 2.3. Specifikacija slučaja korištenja _Prikaz prosječnog broja putnika_

### 2.3.1. Detaljna specifikacija _Prikaz prosječnog broja putnika_
Naziv|Opis
-------------|----
Naziv| Prikaz prosječnog broja putnika u AutobusnomPulsu
Kratki opis| Korisnik unosi parametre kako bi dobio uvid u popunjenost busa u određenom periodu dana
Sudionici| Korisnik
Okidači| Korisnik pristupa funkciji AutobusnogPulsa prikaz prosječnog broja putnika
Preduvjet| Korisnik je povezan na Internet
Stanje sustava nakon uspješnog izvršenja| Prikazani su podaci vezani uz unešene parametre
Iznimke| Korisnik nije unio određeni period za pretraživani datum
Stanje sustava nakon pojave iznimke| Podaci se prikazuju za cijeli dan zbog toga što nije unesen specifičan period dana
Standardni proces| (1) Korisnik ulazi u aplikaciju <br> (2) Korisnik navigira do sekcije broj putnika <br> (3) Korisnik unosi datum, period i autobusnu liniju <br> (4) Sustav generira podatke za zadane parametre <br> (5) Sustav prikazuje prosječan broj putnika na autobusnoj liniji u zadanom danu i periodu, te prikazuje dijagram kretnje broja putnika u oba smjera, u pojedinom periodu koji se nalazi u zadanom rasponu <br>
Alternativni procesi| (1-2) Kao i standardni proces <br> (3) Korisnik unosi datum i autobusnu liniju <br> (4) Kao i standardni proces <br> (5) Sustav prikazuje prosječan broj putnika na autobusnoj liniji u zadanom danu i periodu, te prikazuje dijagram kretnje broja putnika u oba smjera, u pojedinom periodu od početka do kraja dana tj. 00:00 - 24:00
### 2.3.2. Skice ekrana uključenih u _Prikaz prosječnog broja putnika_ 
![prva skica zaslona](https://github.com/foivz/pi2024-zadace-filipmarkic/assets/150360331/c49d30ba-53e3-44aa-a628-039a2d545fcb)

### 2.3.3. Dijagram slijeda _Prikaz prosječnog broja putnika_
![drugi dijagram slijeda](https://github.com/foivz/pi2024-zadace-filipmarkic/assets/150360331/24f1992b-2ba6-4ae2-bf91-a5cc15006aba)

### 2.3.4. Dijagram aktivnosti _Prikaz prosječnog broja putnika_ 
![drugi dijagram aktivnosti](https://github.com/foivz/pi2024-zadace-filipmarkic/assets/150360331/97bbaf2e-e2e0-49b7-b03b-d609ff9d78c4)
### 2.3.5. Dijagram klasa _Prikaz prosječnog broja putnika_
![drugi dijagram klasa](https://github.com/foivz/pi2024-zadace-filipmarkic/assets/150360331/4a54434b-f85a-44bb-a0bd-832914bae925)

## 2.4. Kompletan dijagram klasa
![dijagram klasa sustava](https://github.com/foivz/pi2024-zadace-filipmarkic/assets/150360331/b6a26d73-48b7-4861-a021-8eda0a5b47be)

## 2.5. Kompletan model podataka (ERA dijagram)
![era dijagram](https://github.com/foivz/pi2024-zadace-filipmarkic/assets/150360331/eb8e0468-e2d1-47b5-b9b4-1bf00f7010e6)

