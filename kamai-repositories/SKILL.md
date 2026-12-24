---
name: kamai-repositories
description: 'Kamai ke kaam aane wali GitHub repositories ka pakka naksha — faceless YouTube, KDP e-book, print-on-demand aur Notion template ke mukhya tool aur unke saathi, har ek ka licence, kamai me istemaal, khatra aur pehla kadam. Use when kamai skill ke liye tool/repository chunna ho, licence jaanchna ho, ya in chaar khetron me se kisi ka kaam shuru karna ho. Do not use bina licence jaanch install karne, paid plan/trial lene, dusre ka content copy karke bechne, ya kamai ki guarantee dene ke liye.'
---

# Kamai Repositories — chaar khetra, licence jaanch ke saath

Sach pehle: **repository kaam aasan karti hai, kamai nahi deti.**
Kamai graahak, mehnat aur samay se aati hai. Ye skill 25 Dec 2026
ki padh-seekh par hai; haath test abhi baaki hai, isliye koi bhi
tool istemaal se pehle licence usi din dobara check karo. Kuch
install/account/paid plan bina ANKIT ki haan ke nahi. Private
jaankari, token, password kabhi repository/chat me nahi.

## 1. Faceless YouTube

- **MoneyPrinterTurbo** (harry0703, MIT) — topic/script se stock
  footage, TTS awaaz, subtitle jod kar short video. Code MIT hai,
  par stock footage, music, awaaz ka licence alag hai; Edge TTS
  awaaz ke kamai haq saaf nahi. Asal khatra YouTube ka inauthentic
  content niyam hai — template jaisa mass-produced video monetize
  nahi hota. Sirf pipeline seekh hai, autopilot channel nahi.
- **pysubs2** (MIT) — subtitle sudhaarna, samay theek karna.
- **pyloudnorm** (MIT) — awaaz ki unchai naapna, har video ek
  jaisi awaaz.
- **Pillow** (MIT-CMU) — thumbnail/cover code se banana. Hindi
  text ho to raqm jaanch pakki, warna matra toot sakti hai.
- Kram: apni script → pipeline seekh → subtitle safai → awaaz
  naap → thumbnail. AI realistic content par disclosure tick pakka.

## 2. KDP e-book

- **Pandoc** (jgm, GPL-2.0-or-later) — Markdown se EPUB/Word/HTML
  converter. Tool chalakar kitab bechna licence se nahi rukta;
  GPL tab lagta hai jab code apne software me jod kar baanto.
  Conversion me sajawat nahi bachti, sirf dhancha bachta hai.
- **Typst** (Apache-2.0) — print PDF layout, LaTeX ka aasan
  vikalp. Hindi matra haath test bina pakki nahi; Hindi PDF ka
  pakka raasta tab tak HTML+WeasyPrint hi rahega.
- **Calibre** (GPL-3.0) — EPUB jaanch, metadata/cover/TOC theek,
  format badalna.
- **Quarto** (MIT) — ek likhai se kitab ke saare roop.
- **EPUBCheck** (BSD-3) — KDP se pehle official jaanch.
- **Ace by DAISY** (MIT) — kitab sabke padhne layak hai ya nahi.
- **Sigil** (GPL-3.0) — EPUB aankh se dekh kar sudhaarna.
- Kram: Markdown → Pandoc EPUB + Typst print PDF (ya Quarto) →
  Sigil safai → EPUBCheck + Ace → Calibre aakhri dekh → KDP.
  KDP par AI-generated content ka disclosure imaandaari se pakka;
  duplicate/low-content bheed account khatra hai.

## 3. Print-on-demand

- **Inkscape** (GPL-2.0-or-later) — vector design, SVG native,
  bani design apni hoti hai. CMYK kamzor hai, par POD platform
  PNG maangta hai. Trademark wala design kabhi nahi.
- **rembg** (danielgatis, code MIT) — photo ka background hatana.
  Asal jaal: mashhoor BRIA model kamai ke liye paid agreement
  maangta hai. Kamai me sirf free licence wala model (BiRefNet
  MIT ya U2-Net Apache-2.0), model hamesha khud chuno.
- **vtracer** (MIT) — tasveer ko vector design banana.
- **SVGO** (MIT) — design file saaf/halki karna.
- **Real-ESRGAN** (BSD-3) — design print layak bada karna; model
  licence istemaal ke samay dobara verify karo.
- **Krita** (GPL-3.0) — original design haath se banana.
- Kram: original design → vtracer → rembg (sirf free model) →
  Real-ESRGAN → SVGO → platform. Font/stock/trademark ka licence
  design se alag hota hai, har baar check karo.

## 4. Notion template

- **Notion SDK** (makenotion/notion-sdk-js, MIT) — official
  client, page/database code se banana. SDK sirf darwaza hai;
  account aur graahak laana asal kaam hai. Token kabhi
  chat/GitHub me nahi, sirf surakshit jagah.
- **martian** (MIT) — Markdown se Notion page banana.
- **notion2md** (MIT) — template ka backup Markdown me; kuch
  block type abhi adhoore hain, backup test bina bharosa nahi.
- Kram: Markdown likho → martian blocks → SDK page → notion2md
  backup. Dusre ka template copy karke bechna nahi.

## Aur kaam ki repositories (25 Dec 2026)

- **changedetection.io** (Apache-2.0) — result/notice page badle
  to khabar. Tez check se site IP band kar sakti hai; password
  pakka. Dusro ko service bechne par alag commercial shart hai.
- **docling** (MIT) — PDF/Word/Excel ko table ke saath saaf
  Markdown/JSON. Bhaari hai, model licence alag, Hindi matra
  haath test bina bharosa nahi.
- **pdfplumber** (MIT) — PDF se text/table jagah ke saath; box
  ginna, duplicate jaanch. Scan par OCR pehle lagega.
- **auto-editor** (Unlicense) — video ki chuppi kaatna. GUI paid
  hai, lena nahi, free CLI kaafi hai.
- **lightweight-charts** (Apache-2.0) — apna candle chart page;
  TradingView ka naam/link dikhana shart hai, token page me kabhi
  nahi.
- Baaki: Tesseract + OCRmyPDF (Hindi scan OCR), Stirling-PDF
  (sirf MIT build), DuckDB + Polars, sqlite-utils, WhisperX,
  PySceneDetect, restic (band backup).
- **Mana:** PyMuPDF tez hai par AGPL licence kamai me jaal hai.
  Paid GUI/hosted plan/gated token kuch nahi lena.

## Niyam

1. Licence pehle, install baad me — aur install ANKIT ki haan se.
2. Code ka licence media/model/font ka licence nahi hota; har
   hisse ka licence alag check karo.
3. Ek khetra chun kar gehri mehnat; 50 ideas par bhatakna nahi.
4. Padhai pehle. Haath test namuna se, channel/platform par
   daalna alag faisla hai.
5. Jo seekho usi din note + skill me jodo, coverage sach batao.
