# Rijekom neretvanskih riječi — zavičajne igre

Mapa sadrži dvije samostalne igre izrađene prema rukopisu **„Mali slikovni zavičajni rječnik neretvanskog kraja“** i popisu od 201 zavičajne riječi.

## Online

Igre su dostupne na <https://borna12.github.io/igre-neretva/>.

## Sadržaj

- `index.html` — početni izbornik s poveznicama na obje igre.
- `križaljka/` — križaljka: neretvanska riječ s akcentima, upisuje se standardno značenje.
- `osmosmjerka/` — osmosmjerka: u mreži se traže neretvanske riječi bez akcenata; pronalaskom se akcenti vraćaju.

Svaka igra je samostalna datoteka `index.html` s ugrađenim fontovima, logotipima i podacima, pa radi i bez interneta.

## Pokretanje

Iz ove mape pokrenite:

```bash
python3 -m http.server 8000
```

pa otvorite <http://localhost:8000/>. Izravne adrese su <http://localhost:8000/križaljka/> i <http://localhost:8000/osmosmjerka/>.
