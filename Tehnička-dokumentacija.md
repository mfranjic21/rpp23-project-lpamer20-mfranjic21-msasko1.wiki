# 5. Specifikacija korisničkih/softverskih zahtjeva. 
## 5.1. Uvod
### 5.1.1. Svrha
[Marko Saško]<br/>
Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za aplikaciju za iznajmljivanje vozila. Ovaj dokument je namijenjen programerima, testerima i softverskim arhitektima. Dokument je također namijenjen naručitelju, te na taj način služi kao ugovor između naručitelja i izvođača.
### 5.1.2. Opseg
[Luka Pamer]<br/>
Aplikacija Iznajmljivanje vozila će biti potpuno nova aplikacija koja će zaposlenima u auto kućama olakšati sve aktivnosti koje su potrebne za
upravljanje vozilima u samom auto centru. To uključuje Pregled vozila, dodavanje vozila, brisanje vozila, izrada rezervacije vozila, također će se olakšati raspolaganje s vozilima zbog dodatnih prikaza statističke analize. Zaposlenici u sustav se prijavljuju koristeći Face recognition ili podatke za prijavu.
### 5.1.3. Definicije, akrinomi, skraćenice
[Luka Pamer]<br/>
Rezervacija - podatak o preuzimanju vozila sa atributima korisnika te iznosom plaćanja
### 5.1.4. Reference
1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE,1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
### 5.1.5. Struktura dokumenta
[Marko Saško]<br/>
U poglavlju 5.2 je opisan kontekst i perspektiva našeg softverskog rješenja.<br/>
U poglavlju 5.3 je naveden popis funkcionalnih zahtjeva.<br/>
U poglavlju 5.4 je naveden popis nefunkcionalnih zahtjeva.<br/>
U poglavlju 5.5 se nalaze skice sučelja softvera.<br/>
U poglavlju 6. se nalazi dizajn softverskog sustava.
## 5.2. Općeniti opis

### 5.2.1. Perspektiva proizvoda
[Luka Pamer]<br/>
Iznajmljivanje vozila je aplikacija zamišljena kao samostalno softversko rješenje. Softver je namijenjen zaposlenicima auto kuće kako bi im olakšao funkcionalnosti vezane uz upravljanje vozilima. Softversko rješenje će sadržavati bazu podataka koja će biti centralizirana te klijentsku aplikaciju koja će se izvoditi na računalima zaposlenika za daljnje obrade vozila koji su u floti.
### 5.2.2. Funkcije proizvoda
[Luka Pamer]<br/>
Zaposlenici koji koriste aplikaciju Iznajmljivanje vozila mogu očekivati sljedeće značajke: 
+ Pregled vozila u floti 
+ Izrada rezervacije za vozilo 
+ Statističku analizu vozila 
+ Korisnička podrška 
+ Sve obavijesti o dostupnosti vozila 
+ Postavke 
+ Pregled financijskih transakcija 
+ Upravljanje korisnicima 
### 5.2.3. Karakteristike korisnika
[Marko Saško]<br/>
Softversko rješenje će koristiti jedna vrsta korisnika. Ta vrsta su
zaposlenici. Svi zaposlenici posjeduju naprednu razinu računalne i tehničke pismenosti.
### 5.2.4. Ograničenja
[Luka Pamer]<br/>
Aplikacija nije zahtjevna te današnje karakteristike računala su dovoljne za rad sa našim softverom, naknadno svako vozilo je prije unosa u sustav provjereno i tek kada je zadovoljilo sve regulative CO2 i ispravnosti može se dodati u sustav te štiti podatke o svakom korisniku zbog GDPR-a. Tako da aplikacija poštuje sve regulative.
### 5.2.5. Pretpostavke i ovisnosti
[Marko Saško]<br/>
Softversko rješenje neće imati velike promjene u budućnosti.
### 5.2.6. Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.

## 5.3. Funkcionalni zahtjevi

Identifikator   |FZ-1 
--------------  | ------------------- 
**Zahtjev**               | Sustav će omogućiti prijavu zaposlenika u sustav
**Obrazloženje**          | Sustav mora omogućiti zaposlenicima prijavu u sustav koristeći korisničko ime i lozinku ili prijavu koristeći Face recognition
**Način provjere**        |  Pokušaj prijave s podacima koje pripadaju zaposleniku mora rezultirati pozitivnim ishodom. Pokušaj prijave s podacima koji ne pripadaju zaposleniku  rezultira  greškom i ne puštanjem u aplikaciju. Također pokušaj prijave zaposlenika koristeći Face recognition također mora rezultirati prijavom u sustav.
**Prioritet**              |  1
**Izvor/Porijeklo**       | Administrator 

Identifikator   |FZ-2
--------------  | ------------------- 
**Zahtjev**               | Sustav će omogućavati zaposleniku pregled i upravljanje rezervacijama vozila.
**Obrazloženje**          | Zaposlenik će moći dodavati, uređivati i brisati rezervacije vozila. Zaposlenik će moći mijenjati datum, vrijeme i/ili lokaciju preuzimanja vozila.
**Način provjere**        | Promjene moraju biti vidljive u bazi podataka.
**Prioritet**              |  1
**Izvor/Porijeklo**       |  Administrator

Identifikator   |FZ-3
--------------  | ------------------- 
**Zahtjev**               | Sustav će omogućavati uvid u status vozila.
**Obrazloženje**          | Zaposlenik će moći vidjeti dostupnost vozila. Ako je dostupno vidjet će gdje se može preuzeti, a u protivnom u kojem roku mora biti vraćeno.
**Način provjere**        |  Radnje rezultiraju promjenom forme.
**Prioritet**              |  2
**Izvor/Porijeklo**       |  Administrator

Identifikator   |FZ-4
--------------  | ------------------- 
**Zahtjev**               | Sustav će omogućiti pregled i ispis analitičkih podataka s obzirom na vozila.
**Obrazloženje**          | Administratoru se omogućuje pregled analize podataka o vozilima te će tako dobiti uvid u to koliko su koja vozila zapravo tražena na tržištu. Također dostupna je mogućnost izlistavanja podataka u PDF format.
**Način provjere**        |  
**Prioritet**              |  3
**Izvor/Porijeklo**       |  Administrator

Identifikator   |FZ-5
--------------  | ------------------- 
**Zahtjev**               | Sustav će omogućiti pregled i ispis dostupnih vozila u floti.
**Obrazloženje**          | Administrator ima pristup informacijama o statusu, dostupnosti vozila te ostale informacije. Također mogućnost dodavanja novog vozila ili brisanja starog ukoliko isto više nije sigurno za daljnju uporabu.
**Način provjere**        |  
**Prioritet**              |  1
**Izvor/Porijeklo**       |  Administrator

Identifikator   |FZ-6
--------------  | ------------------- 
**Zahtjev**               | Sustav će omogućiti promjene aplikacijske teme i jezika
**Obrazloženje**          | Omogućuje administratorima da prilagode temu i jezik aplikacije prema svojim preferencijama, poboljšavajući korisničko iskustvo.
**Način provjere**        |  
**Prioritet**              |  3
**Izvor/Porijeklo**       |  Administrator

Identifikator   |FZ-7
--------------  | ------------------- 
**Zahtjev**               | Sustav će omogućiti pregled i ispis povijesti financijskih transakcija.
**Obrazloženje**          | Ukoliko administrator želi uvid u povijest financijskih transakcija oni će mu biti dostupni kao popis svih transakcija i kao pojedinačna transakcija.
**Način provjere**        |  Popis svih transakcija će biti ispisan u pdf-u.
**Prioritet**              |  3
**Izvor/Porijeklo**       |  Administrator

Identifikator   |FZ-8
--------------  | ------------------- 
**Zahtjev**               | Sustav će omogućiti blokiranje/brisanje korisnika.
**Obrazloženje**          | Ukoliko administrator želi blokirati korisnika ili ga ukloniti zbog nekog razloga to će moći učiniti.
**Način provjere**        |  Korisnik neće imati pristup aplikaciji ili će biti uklonjen iz baze podataka.
**Prioritet**              |  4
**Izvor/Porijeklo**       |  Administrator

Identifikator   |FZ-9
--------------  | ------------------- 
**Zahtjev**               | Sustav će omogućiti pregled upita korisnika i odgovor na njihova pitanja.
**Obrazloženje**          | Ukoliko korisnici imaju pitanje mogu ga postaviti administratoru koji će imati mogućnost odgovora na pitanja korisnika te postavljanja pitanja u FAQ dio aplikacije.
**Način provjere**        |  Korisnici će imati odgovore na pitanja koja su postavili.
**Prioritet**              |  2
**Izvor/Porijeklo**       |  Administrator


## 5.4. Nefunkcionalni zahtjevi
### 5.4.1. Izgled softvera
[Marko Saško]<br/>
NFZ-1 - Aplikacija će biti u obliku Windows forms grafičkog sučelja.<br/>
[Matej Franjić]<br/>
NFZ-2 - Grafičko sučelje aplikacije treba biti intuitivno i jednostavno za korištenje kako bi se minimizirao potreban trening korisnika.<br/>


### 5.4.2. Upotrebljivost softvera
[Marko Saško]<br/>
NFZ-3 - Sustav će koristiti format datuma i vremena oblika : "dd.MM.yyyy HH:mm".<br/>
NFZ-4 - Sustav će biti lokaliziran na hrvatski jezik.<br/>
### 5.4.3. Performanse softvera
[Marko Saško]<br/>
NFZ-5 - Sustav će biti dostupan 24 sata dnevno 7 dana u tjednu.<br/>
[Matej Franjić]<br/>
NFZ-6 - Softver će biti otporan na pogreške te će pružiti jasne poruke o greškama korisnicima kako bi olakšao dijagnosticiranje i rješavanje problema.<br/>

### 5.4.4. Izvođenje softvera i okruženje
[Marko Saško]<br/>
NFZ-7 - Sustav treba raditi na računalima s instaliranim Windows 10 ili novijim operacijskim sustavima.<br/>
[Matej Franjić]<br/>
NFZ-8 - Vrijeme odziva sustava na korisničke zahtjeve neće prelaziti 3 sekunde kako bi se osigurala brza interakcija i učinkovitost korisničkog iskustva.<br/>

### 5.4.5. Autentikacija
[Marko Saško]<br/>
NFZ-9 - Sustav će imati mogućnost prijave koristeći face recognition tehnologiju<br/>


## 5.5. Skice zaslona
### 5.5.1. Skica zaslona "Prijava"
![skica Prijava](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/skica%20Prijava.png)
### 5.5.2. Skica zaslona "Rezervacije"
![skica Rezervacije](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/skica%20Rezervacije.png)
### 5.5.3. Skica zaslona "Nova rezervacija"
![skica Nova rezervacija](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/skica%20Nova%20rezervacija.png)
### 5.5.4. Skica zaslona "Status vozila"
![skica Status vozila](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/skica%20Status%20vozila.png)
### 5.5.5. Skica zaslona "Statistička analiza"
![statistička analiza](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/c2ecbbe7be40ca0bc2bade5f5d6e108f13f70609/Documentation/StatistikaSkica.jpg)
### 5.5.6. Skica zaslona "Upravljanje flotom vozila"
![flota vozila](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/9660d199c67ea553d0d9b3b7c1b72a3ce40131ae/Documentation/FlotaVozilaSkica.jpg)
### 5.5.7. Skica zaslona "Postavke"
![postavke](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/9660d199c67ea553d0d9b3b7c1b72a3ce40131ae/Documentation/IznajmljivanjeVozilaSkica.jpg)
### 5.5.8. Skica zaslona "Povijest tranzakcija"
![Skica zaslona FZ-7](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/assets/126599319/dbbb7e55-625c-406f-88fb-06af2b997e37)
### 5.5.9. Skica zaslona "Upravljanje korisnicima"
![Skica zaslona FZ-8](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/assets/126599319/c11b8731-b2a5-4633-b602-2d76e448aea7)
### 5.5.10. Skica zaslona "Korisnička podrška"
![Skica zaslona FZ-9](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/assets/126599319/0942ed52-eea6-4cf7-9147-a4a945a7f66d)

# 6. Dizajn softverskog sustava
## Arhitektura aplikacije
![Arhitektura sustava](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/2e462a8a3502d5435c3dc72da2bba8b07b357064/Documentation/Arhitektura%20Sustava.png)
## Kompletan ERA model sustava
![ERA all](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/ERA%20All.png)
## Use Case dijagram sustava
![Use Case Diagram](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/assets/126599319/75dfd327-3327-4d59-ac95-8b6db33344dd)

## 6.1. Funkcionalnost Login
### 6.1.1. Detaljna specifikacija "Login"
#### 6.1.1.1. Scenariji
##### 6.1.1.1.1. Scenarij 1: Zaposlenik se prijavljuje pomoću Face recognitiona
(1) Zaposlenik otvara formu za prijavu.<br/>
(2) Sustav prikazuje formu za prijavu.<br/>
(3) Zaposlenik uključuje kameru.<br/>
(4) Zaposlenik kreira sliku lica.<br/>
(5) Zaposlenik traži pristup aplikaciji.<br/>
(6) Sustav dohvaća slike zaposlenika.<br/>
(7) Sustav provjerava ispravnost slike.<br/>
(8) Sustav šalje poruku o uspješnoj prijavi.<br/>
(9) Zaposlenik pristupa aplikaciji.<br/>

Iznimke:<br/>
8a. Sustav šalje poruku o neuspješnoj prijavi.
9a. Zaposlenik nema pristup aplikaciji.<br/>
##### 6.1.1.1.2. Scenarij 2: Zaposlenik se prijavljuje pomoću korisničkog imena i lozinke
(1-2) Isto kao scenarij 1.<br/>
(3) Zaposlenik upisuje korisničko ime i lozinku.<br/>
(4) Zaposlenik traži pristup aplikaciji.<br/>
(5) Sustav provjerava točnost unesenih podataka.<br/>
(6) Sustav šalje poruku o uspješnoj prijavi.<br/>
(7) Zaposlenik pristupa aplikaciji.<br/>

Iznimke:<br/>
6a. Sustav šalje poruku o neuspješnoj prijavi.
7a. Zaposlenik nema pristup aplikaciji.<br/>
##### 6.1.1.1.3. Scenarij 3: Zaposlenik se prvi puta prijavljuje pomoću korisničkog imena i lozinke
(1-6) Isto kao scenarij 2<br/>
(7) Sustav pita zaposlenika ako želi postaviti Face recognition<br/>
(8) Zaposlenik postavlja Face recognition<br/>
(9) Zaposlenik pristupa aplikaciji<br/>

Iznimke:<br/>
8a. Zaposlenik ne postavlja Face recognition<br/>
#### 6.1.1.2. Dijagram Slijeda Login
![SD FZ1](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/SD%20FZ1.png)
#### 6.1.1.3. Dijagram klasa Login
![CD FZ1](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/CD%20FZ1.png)
#### 6.1.1.4. ERA model Login
![ERA FZ1](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/ERA%20FZ1.png)

## 6.2. Funkcionalnost Upravljanje rezervacijama
### 6.2.1. Detaljna specifikacija "Upravljanje rezervacijama"
#### 6.2.1.1 Scenariji
##### 6.2.1.1.1. Scenarij 1: Zaposlenik dodaje novu rezervaciju.
(1) Zaposlenik otvara formu rezervacija.<br/>
(2) Sustav prikazuje formu rezervacija.<br/>
(3) Zaposlenik otvara formu za dodavanje rezervacije klikom na gumb "Dodaj".<br/>
(4) Sustav prikazuje formu za dodavanje rezervacije.<br/>
(5) Zaposlenik popunjuje formu podacima.<br/>
(6) Zaposlenik zahtjeva spremanje nove rezervacije.<br/>
(7) Sustav pohranjuje rezervaciju u bazu podataka.<br/>

##### 6.2.1.1.2. Scenarij 2: Zaposlenik briše rezervaciju.
(1-2) Isto kao scenarij 1.<br/>
(3) Zaposlenik odabire rezervaciju iz prikaza.<br/>
(4) Zaposlenik zahtjeva brisanje rezervacije.<br/>
(5) Sustav briše rezervaciju iz baze podataka.<br/>

##### 6.2.1.1.3. Scenarij 3: Zaposlenik ažurira podatke rezervacije.
(1-3) Isto kao scenarij 2.<br/>
(4) Zaposlenik izmjenjuje podatke rezervacije.<br/>
(5) Zaposlenik zahtjeva pohranu promjena.<br/>
(6) Sustav pohranjuje promjene.<br/>

#### 6.2.1.2. Dijagram aktivnosti Upravljanje rezervacijama
![AD FZ2](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/AD%20FZ2.png)
#### 6.2.1.3. Dijagram klasa Upravljanje rezervacijama
![CD FZ2](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/CD%20FZ2.png)
#### 6.2.1.4. ERA model Upravljanje rezervacijama
![ERA FZ2](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/ERA%20FZ2.png)

## 6.3. Funkcionalnost Status vozila
### 6.3.1. Detaljna specifikacija "Status vozila"
#### 6.3.1.1. Scenariji
##### 6.3.1.1.1. Scenarij 1: Zaposlenik filtrira vozila po odabranom kriteriju.
(1) Zaposlenik otvara formu statusa vozila.<br/>
(2) Sustav prikazuje formu statusa vozila.<br/>
(3) Sustav popunjuje formu vozilima.<br/>
(4) Zaposlenik odabire kriterij filtriranja.<br/>
(5) Zaposlenik unesi vrijednost filtera.<br/>
(6) Zaposlenik zahtjeva dohvat podataka koji odgovaraju filteru.<br/>
(7) Sustav dohvaća vozila koja odgovaraju filteru.<br/>
(8) Sustav prikazuje dohvaćena vozila.<br/>
#### 6.3.1.1.2. Scenarij 2. Zaposlenik dohvaća rezervacije odabranog vozila.
(1-3) Isto kao scenarij 1.<br/>
(4) Zaposlenik odabire red koji se odnosi na određeno vozilo iz prikaza.<br/>
(5) Zaposlenik zahtjeva dohvat povijesti rezervacija vozila.<br/>
(6) Sustav dohvaća povijest rezervacija vozila.<br/>
(7) Sustav prikazuje povijest rezervacija vozila.<br/>
#### 6.3.1.2. Dijagram aktivnosti Status vozila
![AD FZ3](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/AD%20FZ3.png)
#### 6.3.1.3. Dijagram klasa Status vozila
![CD FZ3](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/CD%20FZ3.png)
#### 6.3.1.4. ERA model Status vozila
![ERA FZ3](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/9660d199c67ea553d0d9b3b7c1b72a3ce40131ae/Documentation/ERA%20FZ3.png)

## 6.4. Funkcionalnost statističke analize
### 6.4.1. Detaljna specifikacija "Statistička analiza"
#### 6.4.1.1. Scenariji
##### 6.4.1.1.1. Scenarij 1: 
(1) Administrator pristupa statističkom praćenju iznajmljenih vozila prema vozilima.<br/>
(2) Sustav prikazuje statističke podatke o iznajmljenim vozilima prema vrstama vozila, koliko je koja vrsta tražena itd.<br/>
(3) Administrator može odabrati ispisivanje generiranog izvještaja u PDF formatu.<br/>
(4) Sustav generira PDF izvještaj sa statističkim podacima prema odabranim parametrima.<br/>
(5) Administrator može pregledati ili preuzeti generirani dokument.<br/>
#### 6.4.1.2. Dijagram Slijeda statističke analize
![SD FZ4](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/be743495d9932556aeab1ed0a03b459de30ac701/Documentation/SDFZ4.jpg)
#### 6.4.1.3. Dijagram klasa statističke analize
![CD FZ4](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/be743495d9932556aeab1ed0a03b459de30ac701/Documentation/CDFZ4.jpg)
#### 6.4.1.4. ERA model statističke analize
![ERA FZ4](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/ERAFZ4.jpg)

## 6.5. Funkcionalnost Upravljanje flotom vozila
### 6.5.1. Detaljna specifikacija "Upravljanje flotom vozila"
#### 6.5.1.1. Scenariji
##### 6.5.1.1.1. Scenarij 1: 
(1) Administrator pristupa pregledu statusa i dostupnosti vozila u floti.<br/>
(2) Administrator ima opciju pregleda općih informacija o vozilima, kao što su status i dostupnost.<br/>
(3) Administrator ima opciju pregleda detaljnih informacija o vozilima <br/>
(4) Administrator ima opciju pregleda kilometraže <br/>
##### 6.5.1.1.2. Scenarij 2: 
(1-4) Standardni proces.<br/>
(5') Administrator odabire opciju dodavanja novog vozila.<br/>
(6') Sustav prikazuje dodano novo vozilo te njegov detaljni prikaz za odabrano vozilo. <br/>
(7') Sustav prikazuje informacije o vozilima.<br/>
##### 6.5.1.1.2. Scenarij 3: 
(1-4) Standardni proces.<br/>
(5') Administrator odabire opciju brisanja starog vozila.<br/>
(6') Sustav prikazuje bez obrisanog vozila. <br/>
(7') Sustav prikazuje informacije o vozilima.<br/>
#### 6.5.1.2. Dijagram Slijeda Upravljanje flotom vozila
![SD FZ5](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/5b6b2c7c445d6d6402aca0f848aa2d452199cee5/Documentation/SDFZ5.jpg)
#### 6.5.1.3. Dijagram klasa Upravljanje flotom vozila
![CD FZ5](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/5b6b2c7c445d6d6402aca0f848aa2d452199cee5/Documentation/CDFZ5.jpg)
#### 6.5.1.4. ERA model Upravljanje flotom vozila
![ERA FZ5](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/ERAFZ5.jpg)

## 6.6. Funkcionalnost Postavke
### 6.6.1. Detaljna specifikacija "Postavke"
#### 6.6.1.1. Scenariji
##### 6.6.1.1.1. Scenarij 1: 
(1) Korisnik pristupa postavkama. <br/>
(2) Sustav prikazuje opcije za odabir teme i jezika.<br/>
(3) Korisnik može odabrati željenu temu, kao što su svjetla ili tamna. <br/>
(4) Korisnik može odabrati željeni jezik za prikaz aplikacijskog sučelja.<br/>
(5) Sustav primjenjuje odabrane postavke teme i jezika.<br/>
(6) Aplikacija se prikazuje korisniku u odabranoj temi i jeziku.<br/>
#### 6.6.1.2. Dijagram Slijeda Postavke
![SD FZ6](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/SDFZ6.jpg)
#### 6.6.1.3. Dijagram klasa Postavke
![CD FZ6](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/CDFZ6.jpg)
#### 6.6.1.4. ERA model Postavke
![ERA FZ6](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/blob/a1b70788a25440c6d892203c853a4b476b903df0/Documentation/ERA%20FZ1.png)

## 6.7. Funkcionalnost Pregleda financijskih transakcija
### 6.7.1. Detaljna specifikacija "Pregled financijskih transakcija"
#### 6.7.1.1. Scenariji
##### 6.7.1.1.1. Scenarij 1: 
(1) Administrator pristupa pregledu financijskih transakcija. <br/>
(2) Administrator odabire opciju generiranja izvještaja, računa ili praćenja prihoda. <br/>
(3) Sustav prikazuje željene financijske informacije administratoru. <br/>
(4) Administrator ima mogućnost odabira ispisivanja u PDF formatu. <br/>
(5) Sustav generira PDF izvještaj, račun ili pregled prihoda. <br/>
(6) Administrator može pregledati ili preuzeti generirani dokument. <br/>
(7) Administrator ima opciju povratka na prethodni izbornik. <br/>

##### 6.7.1.1.2. Scenarij 2: 
(1-5) Standardni proces. <br/>
(6') Administrator odabire opciju detaljnijeg pregleda određene financijske transakcije. <br/>
(7') Sustav prikazuje detaljni prikaz za odabranu transakciju. <br/>
(8') Administrator odabire povratak na pregled financijskih transakcija. <br/>
(9') Sustav prikazuje financijske informacije. <br/>
(10-11) Standardni proces. <br/>


##### 6.7.1.1.3. Scenarij 3: 
(1-5) Standardni proces. <br/>
(6') Administrator odabire opciju generiranja izvještaja za određeno razdoblje. <br/>
(7') Sustav prikazuje opcije za odabir razdoblja i vrste izvještaja. <br/>
(8') Administrator odabire željeno razdoblje i vrstu izvještaja. <br/>
(9') Sustav generira PDF izvještaj prema odabranim parametrima. <br/>
(10') Administrator može pregledati ili preuzeti generirani PDF izvještaj. <br/>
(11') Administrator ima opciju povratka na pregled financijskih transakcija. <br/>
(12-13) Standardni proces. <br/>

#### 6.7.1.2. Dijagram slijeda Pregled financijskih transakcija
![Dijagram slijeda FZ-7](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/assets/126599319/28f58af4-352a-4414-a23d-d6f97a34ff7a)
#### 6.7.1.3. Dijagram klasa Pregled financijskih transakcija
![Dijagram klasa FZ-7](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/assets/126599319/5a6723d3-b63d-4d87-a255-1d1acf6ea06b)
#### 6.7.1.4. ERA model Pregled financijskih transakcija
![ERA model FZ-7](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/assets/126599319/0ea1f507-b6fa-446d-88ae-09ef7e7731dc)

## 6.8. Funkcionalnost Upravljanje korisnicima
### 6.8.1. Detaljna specifikacija "Upravljanje korisnicima"
#### 6.8.1.1. Scenariji
##### 6.8.1.1.1. Scenarij 1: 
(1) Administrator pristupa funkcionalnosti upravljanja korisnicima. <br/>
(2) Administrator odabire korisnika s popisa korisnika. <br/>
(3) Administrator ima mogućnost odabira akcije: blokiranje ili brisanje korisnika. <br/>
(4) Aplikacija izvršava odabranu akciju, blokira ili briše korisnika iz sustava. <br/>
(5) Administrator dobiva obavijest o uspješnoj akciji. <br/>
(6) Administrator ima opciju povratka na prethodni izbornik. <br/>

#### 6.8.1.2. Dijagram aktivnosti Upravljanje korisnicima
![Dijagram aktivnosti FZ-8](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/assets/126599319/deb7a50c-48aa-4457-8505-e279c450b4dc)
#### 6.8.1.3. Dijagram klasa Upravljanje korisnicima
![Dijagram klasa FZ-8](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/assets/126599319/7d2a4b6a-369d-4ab7-a3a6-bc396e3b005b)
#### 6.8.1.4. ERA model Pregled Upravljanje korisnicima
![ERA model FZ-8](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/assets/126599319/66e9babc-3226-42b2-a088-e6fe86964435)

## 6.9. Funkcionalnost Podrška
### 6.9.1. Detaljna specifikacija "Podrška"
#### 6.9.1.1. Scenariji
##### 6.9.1.1.1. Scenarij 1: 
(1) Administrator pristupa funkcionalnosti "Podrška". <br/>
(2) Sustav prikazuje rubriku sa često postavljenim pitanjima. <br/>
(3) Administrator pregledava dostupna pitanja i odgovore. <br/>
(4) Ukoliko pronađe neodgovoreno pitanje, administrator može dati odgovor. <br/>
(5) Administrator ima opciju povratka na prethodni izbornik. <br/>


#### 6.9.1.2. Dijagram slijeda Podrška
![Dijagram slijeda FZ-9](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/assets/126599319/0b2a5fa7-5196-4ece-9350-967941e77d0a)
#### 6.9.1.3. Dijagram klasa Podrška
![Dijagram klasa FZ-9](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/assets/126599319/a9f7f962-a865-4c6a-802b-1ac896396160)
#### 6.9.1.4. ERA model Podrška
![ERA model FZ-9](https://github.com/foivz/rpp23-project-lpamer20-mfranjic21-msasko1/assets/126599319/f60c5a9c-dce4-433d-818a-0c8ff8b044e9)
