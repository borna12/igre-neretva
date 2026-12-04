# Rijekom neretvanskih riječi — zavičajna osmosmjerka

Interaktivna online osmosmjerka izrađena prema rukopisu **„Mali slikovni zavičajni rječnik neretvanskog kraja“** (popis od 201 riječi; izvorna datoteka `Popis za Josipa.docx` nalazi se u mapi `križaljka`).

## Kako otvoriti

Najjednostavnije: dvaput kliknite na `index.html` — igra radi i bez interneta jer su fontovi, logo i svi podaci ugrađeni u datoteku.

Ako je preglednik iz sigurnosnih razloga ne otvori lokalno, pokrenite mali poslužitelj u mapi `igre neretva`:

```bash
python3 -m http.server 8000
```

pa otvorite <http://localhost:8000/osmosmjerka/>.

## Kako igrati

- U svakoj igri nasumično se odabire **10 novih neretvanskih riječi**.
- Riječi su u mreži i na popisu zapisane **bez akcenata** (npr. `BOSTAN`).
- Povucite mišem ili prstom od prvog do zadnjeg slova riječi. Riječi mogu ići u **svih osam smjerova** — vodoravno, okomito i dijagonalno, naprijed i natrag.
- Može se i dvaput kliknuti: prvo prvo slovo, zatim zadnje slovo riječi.
- Kad pronađete riječ, njezina slova u mreži i na popisu dobiju **akcente** (npr. `BÒSTAN`), a ispod mreže otkrije se standardno značenje (`dinja`).
- Gumb **Pomoć** označi polje na kojem tražena riječ počinje.
- Gumb **Popis neretvanskih riječi** otvara pop-up tablicu **svih 201 riječi iz rječnika** i njihovih standardnih značenja, poredanih abecedno.
- Gumb **Ispis** otvara ispis radnog lista: mreža 15 × 15 i popis riječi za pronalaženje, bez rješenja.
- Gumb **Nova igra** slaže novu mrežu.

Primjer: u mreži se traži **`BOSTAN`**; kad ga pronađete, polja pokažu **`BÒSTAN`**, a na popisu se otkrije **`dinja`**.

## Objava na internetu

Datoteka je samostalna (jedan HTML, bez vanjskih ovisnosti). Dovoljno ju je prenijeti na bilo koji web poslužitelj ili hosting pod imenom `index.html`. Radi i na GitHub Pages, Netlifyju i sličnim servisima.

## Izvor i zahvale

- Sadržaj riječi i značenja preuzet je iz rukopisa „Mali slikovni zavičajni rječnik neretvanskog kraja“.
- Logotip „rnr“ preuzet je sa stranice [rnr.jezik.hr](https://rnr.jezik.hr/) i nalazi se u datoteci `rnr-logo.png`; u igri je ugrađen izravno u HTML.
- Logotip Instituta za hrvatski jezik preuzet je sa stranice [rnr.jezik.hr](https://rnr.jezik.hr/) i nalazi se u datoteci `ihj-logo.png`; također je ugrađen izravno u HTML.

## Tehnički detalji

- Čisti HTML/CSS/JavaScript, bez okvira i bez baze podataka.
- Tipografija: **Montserrat** za naslove i **Raleway** za tekst, prema stranici rnr.jezik.hr; fontovi su ugrađeni u HTML.
- Mreža je **15 × 15** polja, a riječi se slažu u osam smjerova.
- Od 201 zapisa iz rječnika u igri se koristi **191 jednočlanih zapisa** duljine 4–10 slova; ostali zapisi (višečlani izrazi i kraće riječi) ostaju dostupni u pop-up popisu svih riječi.
- Akcenti se čuvaju u podacima, a u mrežu se upisuju bez njih; pronalaskom riječi akcenti se vraćaju na pojedina slova.
- Responzivno: mreža se prilagođava širini zaslona, a na mobitelu se popis riječi slaže ispod mreže.
- Nasumični odabir pamti već korištene riječi u `localStorage` kako se ne bi ponavljale dok se ne potroši cijeli fond.
