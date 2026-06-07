# Politika privatnosti — Pridruži se

**Poslednje ažuriranje:** 7. jun 2026.

Hvala što koristiš aplikaciju **Pridruži se** (u daljem tekstu "aplikacija" ili "Pridruži se"). Ova politika privatnosti opisuje koje podatke prikupljamo, zašto, gde ih čuvamo i koja prava imaš kao korisnik.

---

## 1. Ko je odgovorno lice za obradu podataka

Aplikacija **Pridruži se** je razvijena i održavana od strane fizičkog lica:

- **Ime:** Milorad Strinic
- **Email:** milorad.strinic@gopro.rs
- **Sedište:** Beograd, Srbija

Sva pitanja u vezi sa privatnošću možeš da pošalješ na navedeni email.

## 2. Koje podatke prikupljamo

### 2.1 Podaci koje pružaš pri registraciji

- **Email adresa** — koristi se za prijavu i komunikaciju u vezi sa nalogom
- **Lozinka** — čuva se isključivo u kriptovanom obliku preko Firebase Authentication servisa (mi nikad ne vidimo tvoju lozinku u čitljivom obliku)
- **Korisničko ime (displayName)** — javno vidljivo drugim korisnicima
- **Datum rođenja** — koristi se za verifikaciju da imaš najmanje 18 godina (aplikacija je dostupna samo punoletnim osobama)
- **Bio (opis)** — opcioni tekst koji možeš da podeliš sa drugima
- **Profilna slika** — opcioni upload sa tvog uređaja

### 2.2 Podaci koje generišeš korišćenjem aplikacije

- **Objave** — tekstualne poruke koje postavljaš na pojedinim lokalima u Beogradu (vidljive svim korisnicima, traju 6 sati i automatski se brišu)
- **Privatne poruke (chat)** — poruke razmenjene sa drugim korisnicima
- **Zahtevi za prijateljstvo i lista prijatelja**
- **Lista blokiranih korisnika**
- **Lista omiljenih lokala**
- **Prijave neprikladnog sadržaja** — kad prijaviš objavu ili korisnika, prijava se čuva isključivo radi pregleda od strane administratora

### 2.3 Tehnički podaci

- **Push token** — anonimni identifikator tvog uređaja, koristi se isključivo za slanje push notifikacija (npr. kada ti neko pošalje poruku)
- **Lokacija (GPS)** — koristi se **samo lokalno na tvom uređaju** za prikaz lokala u tvojoj blizini i **ne šalje se na naše servere** niti se čuva. Aplikacija traži dozvolu samo ako sam aktiviraš opciju "U blizini".

### 2.4 Podaci koje **NE** prikupljamo

- Tvoj broj telefona
- Tvoju tačnu adresu stanovanja
- Sadržaj sa drugih aplikacija
- Tvoju istoriju pretrage
- Tvoje kontakte

## 3. Gde se podaci čuvaju

Svi podaci se čuvaju u **Firebase** infrastrukturi (Google Cloud) u skladu sa Google-ovim sigurnosnim standardima i GDPR regulativom. Firebase serveri se nalaze u Evropi i SAD.

Tehnička podela:
- Korisnički profili, objave, poruke, prijateljstva → **Firestore Database**
- Lozinke → **Firebase Authentication**
- Profilne slike → **Firebase Storage** (kada aktiviramo ovu funkciju)

## 4. Kako koristimo podatke

Tvoji podaci se koriste isključivo za:

- Omogućavanje osnovnih funkcija aplikacije (registracija, prijava, slanje poruka, postavljanje objava)
- Slanje push notifikacija o aktivnostima koje te se direktno tiču
- Prevenciju zloupotrebe (block lista, sistem prijava)
- Verifikaciju da si punoletan/na

**Tvoje podatke ne prodajemo, ne iznajmljujemo i ne delimo sa marketinškim partnerima.** Nikada nećeš dobijati reklame trećih lica kroz našu aplikaciju.

## 5. Sa kim delimo podatke

Tvoji podaci se ne dele sa trećim licima osim u sledećim slučajevima:

- **Firebase / Google Cloud** kao tehnički provajder usluge (procesori podataka po našem nalogu)
- **Expo Push Notification Service** za isporuku push notifikacija (samo tvoj push token, bez sadržaja)
- **Drugi korisnici aplikacije** — vide tvoje javne podatke (displayName, profilna slika, bio, javne objave) shodno funkcionalnosti aplikacije
- **Pravne obaveze** — ako budemo zakonski obavezni da podatke ustupimo nadležnim organima (sud, MUP)

## 6. Koliko dugo čuvamo podatke

- **Aktivan nalog**: dok ne obrišeš nalog
- **Objave**: 6 sati od postavljanja, zatim se automatski brišu
- **Privatne poruke**: dok ti ili druga strana ne obrišete chat
- **Obrisani nalozi**: brišu se u roku od 30 dana iz svih sistema
- **Prijave (reports)**: čuvaju se 12 meseci radi statistike i moderacije

## 7. Tvoja prava (GDPR)

Kao korisnik imaš sledeća prava:

- **Pravo pristupa** — možeš da zatražiš kopiju svih podataka koje imamo o tebi
- **Pravo na ispravku** — možeš sam/a da menjaš profil u aplikaciji (Edit Profile)
- **Pravo na brisanje ("right to be forgotten")** — možeš da obrišeš nalog u bilo kom trenutku
- **Pravo na ograničenje obrade**
- **Pravo na prenosivost podataka**
- **Pravo na prigovor**

Za ostvarivanje bilo kog od ovih prava, pošalji email na **milorad.strinic@gopro.rs**. Odgovor garantujemo u roku od **30 dana**.

## 8. Bezbednost podataka

- Sve komunikacije sa serverima su kriptovane (HTTPS / TLS 1.2+)
- Lozinke se nikada ne čuvaju u čitljivom obliku
- Pristup bazi podataka je strogo ograničen pravilima sigurnosti (Firestore Security Rules)
- Redovno pratimo bezbednosna upozorenja i ažuriramo zavisne biblioteke

## 9. Deca

Aplikacija **Pridruži se** je dostupna **isključivo punoletnim osobama (18+)**. Tokom registracije proveravamo datum rođenja. Ako saznamo da je nalog otvorio maloletnik, taj nalog se odmah briše.

## 10. Promene politike privatnosti

Ovu politiku možemo ažurirati u budućnosti. Ako napravimo materijalne promene, obavestićemo te kroz aplikaciju ili emailom najmanje 14 dana pre stupanja izmena na snagu.

## 11. Kontakt

Sva pitanja, zahtevi i pritužbe u vezi sa privatnošću:

**Email:** milorad.strinic@gopro.rs

Ako smatraš da nismo adekvatno odgovorili na tvoj zahtev, imaš pravo da podneseš pritužbu **Povereniku za informacije od javnog značaja i zaštitu podataka o ličnosti** Republike Srbije (poverenik.rs).

---

*Ovaj dokument je važeći od datuma navedenog na vrhu strane.*
