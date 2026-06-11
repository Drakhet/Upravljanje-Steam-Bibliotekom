# Upravljanje podacima — Steam biblioteka

Projekat iz predmeta upravljanja podacima. Aplikacija prikuplja sopstvenu Steam biblioteku putem Steam Web API-ja, obrađuje i obogaćuje podatke ličnim informacijama (ocena, status, tagovi, beleške), trajno ih čuva u SQLite bazi i analizira navike igranja.

Projekat je organizovan po četiri zahtevana elementa (forma podataka, transformacija, prikupljanje i skladištenje, tok podataka), a unutar njih su raspoređene faze ciklusa upravljanja podacima: **Plan → Collect → Assure → Describe → Preserve → Discover → Integrate → Analyze**.

## Tok podataka

```
Steam API → Učitavanje → Čišćenje (Assure) → Transformacija →
Skladištenje (Preserve) → Pretraga (Discover) → Integracija → Analiza
```

## Forme podataka

- **Polustrukturirani (JSON):** odgovori sa Steam Web API-ja i Steam Store API-ja
- **Strukturirani (SQL/tabela):** pandas DataFrame i SQLite baza sa više povezanih tabela
- **Ručni unos:** lična polja (ocena, status, tagovi, beleške) integrisana sa API podacima

## Šema baze

| Tabela | Kolone | Uloga |
|--------|--------|-------|
| `igre` | appid (PK), name, playtime_forever, sati, status | osnovni podaci sa API-ja |
| `zanrovi` | appid, name, sati, zanr | žanr po igri |
| `korisnicki_podaci` | appid (PK), ocena, licni_status, tagovi, beleska | ručno uneti podaci |
| `metapodaci` | kolona, opis, jedinica, izvor | opis podataka |

## Pokretanje

1. Instaliraj zavisnosti:

   ```bash
   pip install -r requirements.txt
   ```

2. Nabavi Steam Web API ključ na https://steamcommunity.com/dev/apikey

3. Pronađi svoj 64-bitni SteamID (npr. preko https://steamid.io)

4. Postavi profil na **Public** (Steam → Edit Profile → Privacy Settings → Game details = Public), inače API vraća prazan rezultat.

5. Otvori `steam_biblioteka.ipynb` i u ćeliji sa podešavanjima unesi svoj `API_KEY` i `STEAM_ID`.

6. Pokreni sve ćelije redom (Run All).

## Struktura projekta

```
.
├── steam_biblioteka.ipynb   # glavni notebook
├── requirements.txt         # Python zavisnosti
├── .gitignore
└── README.md
```

## Tehnologije

Python, pandas, requests, matplotlib, SQLite (sqlite3).

## Napomena o privatnosti

API ključ i SteamID su lični podaci. Ne postavljaj ih na GitHub — drži ih samo u svojoj lokalnoj kopiji notebooka. Generisana baza (`*.db`) i backup CSV fajlovi su izuzeti preko `.gitignore`.
