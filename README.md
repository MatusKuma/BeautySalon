# Luna Beauty Studio – demo web

Demo prezentačný web pre fiktívny beauty salón **Luna Beauty Studio**.

Projekt slúži ako ukážka jednoduchej landing page pre lokálnu firmu. Cieľom je nacvičiť celý proces tvorby webu – od prvého návrhu, cez úpravu textov, obrázkov a dizajnu, až po nasadenie cez GitHub Pages.

---

## Typ projektu

Jednoduchá prezentačná stránka pre beauty salón.

Web je vhodný ako základ pre podobné lokálne služby:

- beauty salón,
- kozmetika,
- kaderníctvo,
- barber,
- masáže,
- nechtové štúdio,
- wellness / spa,
- menšie lokálne prevádzky.

---

## Použité technológie

- HTML
- CSS
- JavaScript
- GitHub Pages
- Web3Forms pripravený pre formulár
- Google Maps iframe pre mapu
- lokálne obrázky v priečinku `assets/`

---

## Štruktúra projektu

```txt
index.html
styles.css
script.js
README.md
assets/
```

Dôležité: súbor `index.html` musí byť priamo v hlavnom priečinku repozitára, nie v ďalšom vnorenom priečinku.

---

# Postup tvorby webu

## 1. Vygenerovanie prvého návrhu

Na začiatku bol vytvorený základný návrh webu podľa požiadaviek:

- typ firmy: beauty salón,
- cieľ webu: predstaviť služby, cenník, galériu, kontakt a rezerváciu,
- štýl: moderný, elegantný, ružovo-zlatý, vhodný pre beauty segment,
- technológie: HTML, CSS, JavaScript,
- hosting: GitHub Pages.

Výstupom bol ZIP súbor so základnými súbormi:

```txt
index.html
styles.css
script.js
README.md
assets/
```

---

## 2. Stiahnutie ZIP súboru

Po vygenerovaní bol ZIP stiahnutý a rozbalený do samostatného priečinka.

Správna štruktúra:

```txt
projekt/
  index.html
  styles.css
  script.js
  README.md
  assets/
```

Nesprávna štruktúra:

```txt
projekt/
  vnutorny-priecinok/
    index.html
    styles.css
```

---

## 3. Otvorenie projektu vo VS Code

Projekt bol otvorený vo VS Code.

Upravované súbory:

- `index.html` – štruktúra a obsah stránky,
- `styles.css` – farby, layout, responzivita a dizajn,
- `script.js` – mobilné menu, animácie, rok vo footeri,
- `assets/` – logo, favicon, fotky, obrázky a vizuály.

---

## 4. Vytvorenie Git repozitára

V priečinku projektu bol otvorený terminál a spustené príkazy:

```bash
git init
git add .
git commit -m "Initial demo website"
```

Potom bol na GitHube vytvorený nový repozitár a projekt sa prepojil s GitHubom:

```bash
git branch -M main
git remote add origin URL_REPOZITARA
git push -u origin main
```

---

## 5. Nasadenie cez GitHub Pages

Po nahratí projektu na GitHub bol zapnutý GitHub Pages:

```txt
Settings → Pages → Deploy from a branch → main → /root → Save
```

Po chvíli bol web dostupný na adrese vo formáte:

```txt
https://pouzivatel.github.io/nazov-repozitara/
```

Táto adresa slúži ako testovacia verzia pred vlastnou doménou.

---

## 6. Úprava textov

Texty boli upravené tak, aby web pôsobil ako reálna stránka beauty salónu.

Upravovalo sa hlavne:

- `<title>`,
- `meta description`,
- hero nadpis,
- hlavný popis služby,
- sekcia služieb,
- cenník,
- galéria,
- rezervácia,
- kontaktná sekcia,
- footer.

Dôležité pravidlo: v texte webu nemá byť napísané „demo“, „pri reálnom klientovi“ alebo podobné poznámky. Klient si má ukážku vedieť pozrieť ako hotový web.

---

## 7. Branding a názov firmy

Pre demo bol použitý názov:

```txt
Luna Beauty Studio
```

Pri reálnom klientovi sa nahradí:

- názov firmy,
- logo,
- kontaktné údaje,
- služby,
- ceny,
- fotky,
- sociálne siete,
- mapa,
- predmet emailu z formulára.

---

## 8. Logo a favicon

Logo bolo vložené do priečinka:

```txt
assets/logo.png
```

V navigácii je použité takto:

```html
<img src="assets/logo.png" alt="Luna Beauty Studio logo" class="brand-logo" />
```

Favicon je nastavený v `<head>`:

```html
<link rel="icon" href="assets/logo.png" type="image/png" />
```

Pri reálnom klientovi sa použije buď jeho existujúce logo, alebo sa pripraví nové jednoduché logo.

---

## 9. Úprava farieb

Farby sa nastavujú hlavne cez CSS premenné v `:root`.

Použitý štýl:

- burgundy,
- rose-gold,
- champagne,
- tmavšia ružová,
- teplé svetlé pozadie.

Príklad premenných:

```css
:root {
  --bg: #fbf3ef;
  --surface: #fffaf7;
  --text: #241415;
  --primary-dark: #5f252d;
  --accent: #c89464;
  --gold: #c89464;
}
```

Výhoda: pri ďalšom klientovi sa dá celý vizuál zmeniť hlavne úpravou farieb v `:root`.

---

## 10. Úprava tlačidiel

Tlačidlá boli upravené tak, aby ladili s ružovo-zlatým štýlom.

Upravovali sa najmä:

- `nav-cta`,
- `btn-primary`,
- `btn-secondary`,
- hover efekty,
- tiene,
- farby,
- okraje.

Pri ďalšom webe je dobré mať farby tlačidiel cez samostatné premenné, napríklad:

```css
--cta-bg: #2a1417;
--cta-bg-hover: #5f252d;
--cta-border: #c89464;
--cta-text: #ffffff;
```

---

## 11. Obrázky

Do projektu boli doplnené vlastné obrázky v priečinku `assets/`.

Použité názvy môžu byť napríklad:

```txt
woman.jpg
salon.jpg
kozmetika.jpg
starostlivost.jpg
sluzba-plet.jpg
sluzba-obocie.jpg
sluzba-licenie.jpg
sluzba-relax.jpg
```

Pri reálnom klientovi je najlepšie použiť:

- fotky od klienta,
- reálne fotky prevádzky,
- reálne fotky služieb,
- legálne stock fotky,
- alebo AI generované obrázky.

Pinterest obrázky sú vhodné skôr na interné demo a testovanie vzhľadu. Pri reálnom klientskom webe treba riešiť licencie alebo použiť vlastné fotky.

---

## 12. Hero obrázok

Do hero sekcie bol vložený hlavný obrázok:

```html
<img src="assets/woman.jpg" alt="Elegantný beauty salón" class="hero-image" />
```

Veľkosť a orezanie obrázka sa nastavujú v CSS:

```css
.hero-image {
  width: 100%;
  max-width: 460px;
  height: 540px;
  object-fit: cover;
  object-position: center top;
  border-radius: 38px;
  box-shadow: var(--shadow);
}
```

Treba skontrolovať, či obrázok dobre vyzerá aj na mobile.

---

## 13. Sekcia služieb

Služby boli pripravené ako karty s obrázkom, nadpisom a popisom.

Príklad jednej karty:

```html
<article class="service-card reveal">
  <div class="service-image-wrap">
    <img src="assets/sluzba-plet.jpg" alt="Kozmetické ošetrenie pleti" class="service-image" />
  </div>

  <h3>Kozmetické ošetrenie</h3>
  <p>
    Čistenie pleti, hydratácia a starostlivosť prispôsobená typu pokožky
    a aktuálnemu stavu pleti.
  </p>
</article>
```

Pri obrázkoch služieb treba dávať pozor, aby mali podobný štýl, pomer strán a kvalitu. Inak môžu pôsobiť rozhádzane.

---

## 14. Cenník

Cenník je riešený cez karty.

Každá karta obsahuje:

- názov služby,
- cenu,
- krátky popis.

Príklad:

```html
<article class="price-card reveal">
  <h3>Základné ošetrenie pleti</h3>
  <p class="price">od 39 €</p>
  <p>Čistenie, hydratácia a odporúčanie domácej starostlivosti.</p>
</article>
```

Ak karta obsahuje badge, napríklad `Obľúbené`, je vhodné ho umiestniť absolútne do rohu, aby neposúval nadpis.

---

## 15. Galéria

Galéria obsahuje tri obrázky:

```html
<div class="gallery-grid">
  <img src="assets/salon.jpg" alt="Beauty salón interiér" class="reveal" />
  <img src="assets/kozmetika.jpg" alt="Kozmetické ošetrenie" class="reveal delay-1" />
  <img src="assets/starostlivost.jpg" alt="Detail beauty služby" class="reveal delay-2" />
</div>
```

Obrázky sa zjednotili cez CSS:

```css
.gallery-grid img {
  width: 100%;
  height: 360px;
  object-fit: cover;
  object-position: center;
  display: block;
  border-radius: 30px;
}
```

---

## 16. Sociálne siete

Do navigácie boli pridané ikonky sociálnych sietí:

- Instagram,
- Facebook,
- TikTok.

Externé odkazy majú používať:

```html
target="_blank" rel="noopener noreferrer"
```

Pri reálnom klientovi treba nahradiť demo odkazy za skutočné odkazy na profily.

---

## 17. Kontakt

Kontaktná sekcia obsahuje:

- email,
- telefón,
- adresu,
- otváracie hodiny.

Email sa rieši cez:

```html
mailto:
```

Telefón cez:

```html
tel:
```

Adresa smeruje na Google Maps.

---

## 18. Mapa

Mapa je vložená cez Google Maps iframe.

Príklad pre adresu Vajnorská 68, Bratislava:

```html
<div class="map-card">
  <iframe
    src="https://www.google.com/maps?q=Vajnorska%2068,%20Bratislava,%20Slovensko&output=embed"
    width="100%"
    height="320"
    style="border:0;"
    allowfullscreen=""
    loading="lazy"
    referrerpolicy="no-referrer-when-downgrade">
  </iframe>
</div>
```

Pri inom klientovi sa vymení adresa v URL.

---

## 19. Kontaktný formulár

Formulár je pripravený cez Web3Forms.

V HTML je:

```html
<input type="hidden" name="access_key" value="TVOJ_WEB3FORMS_ACCESS_KEY" />
```

Pre reálne odosielanie treba:

1. vytvoriť Web3Forms access key,
2. vložiť ho do HTML,
3. nastaviť predmet emailu,
4. otestovať formulár,
5. skontrolovať doručenie emailu.

Predmet emailu:

```html
<input type="hidden" name="subject" value="Luna Beauty Studio – nový dopyt z webu" />
```

---

## 20. Testovanie

Po úpravách treba otestovať:

- desktop zobrazenie,
- mobilné zobrazenie,
- navigáciu,
- scrollovanie na sekcie,
- tlačidlo „Späť hore“,
- klik na telefón,
- klik na email,
- odkazy na sociálne siete,
- mapu,
- formulár,
- veľkosti obrázkov,
- responzivitu,
- favicon,
- logo.

---

## 21. Commit a push zmien

Po každej väčšej úprave:

```bash
git add .
git commit -m "Update website design and content"
git push
```

GitHub Pages následne automaticky aktualizuje verejnú verziu.

---

# Podklady od reálneho klienta

Pri reálnom klientovi treba získať:

- názov firmy,
- logo,
- email,
- telefón,
- adresu,
- otváracie hodiny,
- zoznam služieb,
- cenník,
- fotografie,
- sociálne siete,
- preferované farby,
- informáciu, či chce formulár,
- informáciu, či chce rezervácie,
- informáciu, či má doménu,
- informáciu, či chce mesačnú správu.

---

# Odovzdanie klientovi

Po dokončení webu:

1. poslať klientovi testovací link,
2. prejsť pripomienky,
3. zapracovať úpravy,
4. skontrolovať mobilnú verziu,
5. otestovať formulár,
6. otestovať odkazy,
7. napojiť doménu,
8. spustiť finálnu verziu,
9. odovzdať web,
10. dohodnúť prípadnú mesačnú správu.

---

# Čo treba riešiť pred ostrým nasadením

- vlastná doména,
- DNS nastavenia,
- HTTPS,
- finálne kontaktné údaje,
- funkčný formulár,
- reálne fotografie,
- finálne texty,
- SEO title,
- meta description,
- favicon,
- Open Graph obrázok,
- responzívne zobrazenie,
- rýchlosť načítania,
- funkčnosť všetkých odkazov.

---

# Checklist pre ďalší klientsky web

- [ ] Získať informácie od klienta
- [ ] Získať alebo vytvoriť logo
- [ ] Získať fotky od klienta
- [ ] Pripraviť alebo doplniť vhodné vizuály
- [ ] Pripraviť štruktúru webu
- [ ] Vygenerovať alebo napísať základný HTML/CSS/JS
- [ ] Upraviť texty podľa klienta
- [ ] Upraviť farby podľa brandingu
- [ ] Doplniť služby
- [ ] Doplniť ceny
- [ ] Doplniť kontaktné údaje
- [ ] Doplniť sociálne siete
- [ ] Doplniť mapu
- [ ] Nastaviť formulár
- [ ] Otestovať klik na telefón
- [ ] Otestovať email
- [ ] Otestovať sociálne siete
- [ ] Otestovať mapu
- [ ] Otestovať formulár
- [ ] Otestovať mobilnú verziu
- [ ] Otestovať desktop verziu
- [ ] Nahrať na GitHub
- [ ] Zapnúť GitHub Pages
- [ ] Poslať klientovi testovací link
- [ ] Zapracovať pripomienky
- [ ] Napojenie domény
- [ ] Finálne odovzdanie

---
