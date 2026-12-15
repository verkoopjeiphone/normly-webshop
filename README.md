# NORMLY webshop

Statische website voor GitHub Pages: losse HTML-, CSS- en JS-bestanden, zonder framework.

## Online zetten
1. Maak op GitHub een nieuwe repository aan, bijvoorbeeld `normly-webshop`.
2. Zet de inhoud van deze map in die repository en push via GitHub Desktop.
3. Ga op GitHub naar Settings › Pages en kies "Deploy from a branch", branch `main`, map `/ (root)`.
4. Na een paar minuten staat de site op `https://<gebruikersnaam>.github.io/normly-webshop/`.
5. Eigen domein (normly.nl): registreer het domein, vul het in bij Settings › Pages › Custom domain en zet de DNS-records die GitHub noemt. GitHub maakt dan zelf een `CNAME`-bestand aan.

## Pagina's
- `index.html`: homepage
- `wellness.html`, `cadeaus.html`, `accessoires.html`, `nieuw.html`: categorieën met filters en sorteren
- `gua-sha-hoorn-xl.html`: productpagina
- `klantenservice.html`, `over-ons.html`, `404.html`
- `sitemap.xml`, `robots.txt` (staan op normly.nl)

## Nog te doen
- Afrekenen met Stripe: de knoppen "In winkelwagen" tonen nu een melding dat bestellen binnenkort kan.
- Productpagina's voor de andere producten (tekst, materiaal, afmetingen en gewicht nodig).
- Algemene voorwaarden, privacyverklaring, cookieverklaring en het modelformulier voor herroeping.
- Nieuwsbrief koppelen (nu nog een melding).
- Sjaalfoto's in hogere resolutie.
