# Clash of Candles — pre-launch web

Česká landing page hry Clash of Candles. Čisté HTML/CSS/JS bez build kroku — stačí nahrát složku na jakýkoli statický hosting (GitHub Pages, Netlify, Vercel, Cloudflare Pages).

```
index.html
assets/
  css/styles.css
  js/main.js          config, nav, intro hero, scroll přechod, ranky (obtížnost), odměny (TOP 3 + mlha), Arena, žebříček, statistiky, formulář
  data/rewards.json   PLACEHOLDER ekonomika a produkty — panel odměn, TOP 3 i „mlha“ se kreslí odsud
  js/vendor/gsap.min.js
  fonts/              Archivo (variabilní, self-hosted, OFL)
  img/                panáčci, coiny, srdíčko, auto (img/products), logo, favicony, OG obrázek (1200×630)
robots.txt, sitemap.xml
```

Lokální náhled: `python3 -m http.server` v kořeni repa a otevřít `http://localhost:8000`.
Žádné externí CDN ani Google Fonts. Assety mají `?v=` verzi — při změně CSS/JS ji zvedněte (jinak prohlížeče drží starou cache).

## Struktura stránky (stav 9. 12. 2026, pořadí podle FTMO: účty hned po hero)

0. **Hero** (`#top`) — „Skutečné výzvy. Skutečné odměny.“, CTA Vybrat účet / Jak to funguje.
1. **Účty** (`#urovne`) — 6 karet Trial–Supernova (balance, max. odměna za měsíc, cíle fází, limity, odměna, akademie). Blaze předvybraný jako Nejoblíbenější, barvy úrovní (`c`) stejné jako v appce. Data v inline skriptu (`T`).
2. **Jak to funguje** (`#cesta`) — čtyři kroky od účtu k první odměně + „A pak?“.
3. **Odměny / Analytik** (`#analytik`) — jak se počítá odměna (90 %, bonus za anotace, 1–5 % účtu, 50 obchodů) a růst účtu.
4. **Obchod** (`#obchod`) — Breakout, nebo breakdown? + 4 kroky obchodu.
5. **Přehled ve hře** (`#hra`) — screenshoty Přehled / Výběr účtu.
6. **Pravidla** (`#pravidla`) — denní a celkový limit, stavy V pořádku / Pozor / Porušení, minima.
7. **Akademie** (`#akademie`) — zdarma ke každému účtu: šest modulů podle osnovy z 16. 12. (Start, Obchod, Znalosti, Psychologie, Strategie, Analytik) a simulátor.
8. **FAQ** (`#faq`) — 46 otázek v 6 tématech podle dokumentu „FAQ pro web“ (14. 12. 2026), přepínání témat tlačítky. Otázka o ligách vynechaná, ligy ve hře nejsou. Pak **závěrečné CTA** a patička.

Pozn.: sekce o coins, srdíčkách, ligách, arénách a rankách z dřívějších verzí na webu už nejsou.

## SEO

`<head>` má canonical, Open Graph/Twitter s absolutními URL, JSON-LD (WebSite, VideoGame, FAQPage z FAQ), favicony a `robots.txt` + `sitemap.xml`. **Při přechodu na vlastní doménu** přepsat `https://veruniques.github.io/clash-of-candles/` ve všech třech souborech (index.html, robots.txt, sitemap.xml). Pozn.: `robots.txt` platí jen v kořeni domény, na GitHub Pages pod podsložkou ho vyhledávače nečtou — sitemapu tam zadejte ručně v Search Console.

## Před spuštěním doplnit / potvrdit

- [ ] **Endpoint formuláře.** `index.html` → `<form id="signup" data-endpoint="">`. Formulář posílá `POST` JSON `{ email, adult, source, ts }`. Dokud je prázdný, e-maily se nikam neodesílají (jen `console.warn` a localStorage v prohlížeči hráče).
- [ ] **Produkty v `rewards.json`** — skutečné produkty a ceny dle apple.com/cz (iPhone 18 Pro 34 990 Kč, AirPods Max 13 990 Kč, Apple Watch 10 990 Kč, AirPods Pro 3 6 490 Kč). **Fotky jsou zatím odkazované přímo z Apple CDN** — před spuštěním nahradit licencovanými fotkami shopu/partnera (přepsat `image`). Hodnota srdíčka (50 Kč) a max. sleva 80 % jsou placeholder; ceny v marketplace (♥ + Kč) se z nich počítají automaticky.
- [ ] **Úrovně** jsou podle hry: F → E → D → C → B → A → S → G.O.A.T. (s +/++), získávají se hrou, začíná se na F. Karta Úrovně kopíruje obrazovku ze hry; sloupce Vstup (10–1 000 coins) a Výhra (1–100 srdíček) jsou placeholder. `assets/js/main.js`, pole `RANKS`.
- [ ] **Výherní banky Areny** v hero banneru (500 / 1 000 / 1 500 srdíček) jsou placeholder — `main.js`, `POOL`.
- [ ] **Výhody registrace** (early access, startovní bonus, founder badge) — nechat jen potvrzené.
- [ ] **Mock data** — žebříček, statistiky a Academy kvíz jsou ilustrační (`main.js`, `index.html`).
- [ ] **Právní texty** — patička a FAQ tvrdí: není to investiční služba, coins nelze vyměnit za peníze, 18+. Nechat zkontrolovat právníkem (kupované coins + reálné produkty).
- [ ] Údaje o provozovateli, obchodní podmínky, GDPR — doplnit do patičky (odkazy „Pravidla hry“ a „Ochrana osobních údajů“ v patičce zatím nikam nevedou).
- [ ] `og:image` a další meta používají relativní cesty; po nasazení přepsat na absolutní URL domény.

## Licence třetích stran

- Archivo — SIL Open Font License (`assets/fonts/OFL.txt`)
- GSAP 3.12.5 — GreenSock Standard License (bezplatné použití)
