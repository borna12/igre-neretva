# Rijekom neretvanskih riječi — zavičajna križaljka

Interaktivna online križaljka izrađena prema rukopisu **„Mali slikovni zavičajni rječnik neretvanskog kraja“** (popis od 201 riječi u datoteci `Popis za Josipa.docx`).

## Kako otvoriti

Najjednostavnije: dvaput kliknite na `index.html` — igra radi i bez interneta jer su fontovi, logo i svi podaci ugrađeni u datoteku.

Ako je preglednik iz sigurnosnih razloga ne otvori lokalno, pokrenite mali poslužitelj u ovoj mapi:

```bash
python3 -m http.server 8000
```

pa otvorite <http://localhost:8000>.

## Kako igrati

- U svakoj igri nasumično se odabire **10 novih neretvanskih riječi**.
- **Pitanje je neretvanska riječ zapisana s akcentima** (npr. `àjvān`).
- Igrač upisuje **standardno značenje** te riječi, i to **bez akcenata** (npr. `stoka`).
- Kad je odgovor točan, polja postaju zelena, a ispod mreže prikaže se standardna riječ.
- Ako neretvanska riječ ima više inačica (npr. `armelína/kàjsija`), dovoljno je prepoznati značenje — upisuje se standardna riječ (`marelica`).
- Gumb **Pomoć** otkriva jedno slovo standardnog odgovora, a **Provjeri** označava netočna slova.
- Gumb **Popis neretvanskih riječi** otvara pop-up tablicu **svih 201 riječi iz rječnika** i njihovih standardnih značenja, poredanih abecedno.
- Gumb **Ispis** otvara ispis radnog lista: prazna mreža s brojevima i popis neretvanskih riječi s akcentima, bez rješenja.

Primjer: na pitanje **`spȗž`** upisuje se **`puž`**, a na **`dȉnja`** — **`lubenica`**.

## Objava na internetu

Datoteka je samostalna (jedan HTML, bez vanjskih ovisnosti). Dovoljno ju je prenijeti na bilo koji web poslužitelj ili hosting pod imenom `index.html`. Radi i na GitHub Pages, Netlifyju i sličnim servisima.

## Izvor i zahvale

- Sadržaj riječi i značenja preuzet je iz rukopisa „Mali slikovni zavičajni rječnik neretvanskog kraja“.
- Logotip „rnr“ preuzet je sa stranice [rnr.jezik.hr](https://rnr.jezik.hr/) i nalazi se u datoteci `rnr-logo.png`; u igri je ugrađen izravno u HTML.
- Logotip Instituta za hrvatski jezik preuzet je sa stranice [rnr.jezik.hr](https://rnr.jezik.hr/) i nalazi se u datoteci `ihj-logo.png`; također je ugrađen izravno u HTML.

## Tehnički detalji

- Čisti HTML/CSS/JavaScript, bez okvira i bez baze podataka.
- Tipografija: **Montserrat** za naslove i **Raleway** za tekst, prema stranici rnr.jezik.hr; fontovi su ugrađeni u HTML.
- Generator slaže deset standardnih odgovora u povezanu mrežu do 13 × 13 polja, s križanjima.
- Od 201 zapisa iz rječnika u igri se koristi **126 zapisa** koji imaju jednočlano standardno značenje prikladno za mrežu (4–10 slova).
- Responzivno: mreža se prilagođava širini zaslona, a na mobitelu se pitanja i popis riječi slažu ispod slagalice.
- Neretvanski zapisi s akcentima čuvaju se za pitanja i tablicu; u mrežu se upisuju standardne riječi bez akcenata.
- Nasumični odabir pamti već korištene riječi u `localStorage` kako se ne bi ponavljale dok se ne potroši cijeli fond.
