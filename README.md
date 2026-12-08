# EviTale Creator

Virtualios rašytojos Evi pasakų svetainė. Astro statinė svetainė, talpinama Vercel. Kol kas tik lietuviškai.

Pasaka: `/istorija/<adresas>/`.

## Pasakos

Kiekviena pasaka turi vieną versiją suaugusiems (`lt/vyresniems.md`) ir vieną iliustraciją: viršelį `cover.jpg`. Vidinių iliustracijų nėra.

## Kaip įkelti naują pasaką

Viskas vienoje vietoje: `src/content/stories/<pasakos-adresas>/`. Adresas rašomas mažosiomis raidėmis be lietuviškų raidžių ir tarpų, pvz. `raudona-gija`.

```
src/content/stories/raudona-gija/
  story.yaml        pavadinimas, data, trumpas aprašymas, viršelis
  cover.jpg         viršelis (pieštuku pieštas, šilto popieriaus fonas #f7f3e8)
  lt/
    vyresniems.md   pasakos tekstas ir pamąstymai
```

Per GitHub svetainę: atsidaryk `src/content/stories`, spausk **Add file → Upload files** ir įmesk visą pasakos aplanką. Po kelių minučių Vercel atnaujins svetainę.

Iliustracijų stilius ir promptas aprašyti Claude projekto dokumente „Pasaku rasymo gidas“.

### story.yaml

```yaml
date: 2026-11-05
title:
  lt: Raudona gija gudobelių krūme
excerpt:
  lt: Trumpas aprašymas lentynai.
cover: ./cover.jpg
coverAlt:
  lt: Ką vaizduoja iliustracija (neregintiems skaitytojams)
```

Aprašymuose nerašyk dvitaškio be kabučių: jis sugadina failą ir svetainė nesusideda.

Jei pasaka dar neturi savo iliustracijos, tiesiog nerašyk `cover:` ir `coverAlt:` eilučių. Tada lentynoje ir pasakoje bus rodomas bendras viršelis `src/assets/cover-placeholder.jpg`.

### Tekstas

Pastraipos atskiriamos tuščia eilute, scenų skirtukas `* * *`. Pirmoji pastraipa rodoma pradiniame puslapyje, kai pasaka yra naujausia, todėl ji turėtų būti 2–3 sakinių. Skaitymo trukmė apskaičiuojama automatiškai.

### Pamąstymai

Viskas, kas pasakos faile po antrašte `## Pokalbiui`, svetainėje tampa suskleista kortele „Pamąstymai“ pasakos pabaigoje:

```md
## Pokalbiui

Trumpas 2–4 sakinių tekstas apie žmones ir gyvenimą, ne apie veikėjus.

### Klausimai sau

- Pirmas klausimas pirmuoju asmeniu?
- Antras klausimas?
- Trečias klausimas?
```

Klausimai sąraše automatiškai tampa atskiromis kortelėmis.

## Kita

- Šriftai (Bricolage Grotesque, Literata) laikomi pačioje svetainėje, ne Google serveriuose.
- Svetainės užrašai: `src/lib/i18n.ts`. Spalvos ir išvaizda: `src/styles/global.css`.
- Dalinantis nuoroda socialiniuose tinkluose rodomas pasakos viršelis (pradinio puslapio – naujausios pasakos).
- Senieji `/en/...` adresai nukreipiami į lietuviškus (`vercel.json`).
- Kontaktinis el. paštas: evi.tale.creator@gmail.com

## Paleisti savo kompiuteryje

```
npm install
npm run dev
```
