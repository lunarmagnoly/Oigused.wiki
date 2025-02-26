## Ülevaade
See projekt on lihtne Pythoniga loodud skript, mis aitab genereerida privaatsuspoliitika dokumendi HTML- ja JSON-vormingus. Kasutaja sisestab ettevõtte nime, kontaktandmed ja andmete töötlemise tingimused ning skript loob automaatselt vastava faili.

## Paigaldamine ja Kasutamine
### Nõuded:
- Python 3.x
- JSON ja regulaaravaldised (sisaldub Pythoni standardteekides)

### Kuidas käivitada?
1. Laadi alla või klooni projekt.
2. Ava terminal ja käivita skript:
   ```sh
   python Oigused.py
   ```
3. Sisesta vajalikud andmed vastavalt juhistele.
4. Skript genereerib kaks faili:
   - `privacy_template.json` (sisaldab andmeid JSON-vormingus)
   - `privacy_template.html` (valmis veebileht poliitikaga)

## Failide Struktuur
- **Oigused.py** – Pythoni skript, mis kogub andmeid ja loob poliitika.
- **privacy_template.json** – Salvestab sisestatud andmed JSON-vormingus.
- **privacy_template.html** – HTML-fail, mis kuvab privaatsuspoliitika veebilehena.

## Funktsioonid
### Andmete Kogumine
- Kasutaja sisestab:
  - Ettevõtte nimi
  - Kontakt-e-post (sisaldab valideerimist, et e-post sisaldaks `@`)
  - Milliseid andmeid kogutakse?
  - Kuidas andmeid kasutatakse?
  - Kui kaua neid säilitatakse?
  - Küpsiste nõusolek

### Privaatsuspoliitika Generatsioon
- Andmed salvestatakse **JSON-faili**.
- Koostatakse **HTML-leht**, mis sisaldab ametlikult vormistatud privaatsuspoliitikat.
- E-postile tehakse **valideerimine**.

## Täiendused ja Tulevik
- **Tõlked** – võimalus genereerida poliitika mitmes keeles.
- **Automaatne saatmine** – genereeritud poliitika võiks saata e-postiga.
- **Andmebaasi tugi** – võimalus salvestada andmeid SQL/NoSQL baasi.
- **Kasutajaliides** – lihtne GUI rakendus skripti kasutamiseks.

---

See dokument aitab mõista projekti olemust ja kasutamist. Kui sul on ettepanekuid või soovid panustada, võta ühendust!


