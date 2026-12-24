---
name: multilingual-pdf
description: 'Client ki language + English dono me bilingual PDF banana sahi script/font ke saath — Hindi wali jagah client ki bhasha (Arabic, Spanish, Chinese, koi bhi). Use when kisi client ke liye uski country/language me English ke saath PDF, notes, report ya document banana ho. Do not use for sirf Hindi+English exam PDF (exam-pdf skill) ya mock/video.'
---

# Multilingual PDF Skill

## Kaam
Jo Hindi+English PDF hum banate hain, wahi tareeka har client ki bhasha
par: ek taraf English, dusri taraf client ki language — sahi script,
sahi font, sahi disha (LTR/RTL) ke saath. Client jis country ka ho,
usi ki bhasha me PDF milegi, English saath me pakki.

## Pehle pakka karo (brief)
1. Client ki language + country pakka karo, sirf country se andaza nahi:
   ek country me kai bhasha hoti hain (India me Hindi/Tamil/Bengali,
   Canada me English/French, Gulf me Arabic/Urdu/English). Poochho:
   kaunsi bhasha, kaunsi script (Urdu Nastaliq ya Roman Urdu, Chinese
   Simplified ya Traditional, Serbian Cyrillic ya Latin), formal ya
   aam bol-chaal.
2. Layout tay karo: har box me pehle client bhasha phir English (hamara
   Hindi+English wala dhancha), ya aamne-saamne do column. Chhoti PDF
   me upar-neeche, lambi report me do column ya alag-alag section.
3. Tareekh/number/paisa ka format client ke locale se: 1,234.56 (US)
   banam 1.234,56 (Germany), tareekh 12/31 banam 31/12, currency chinh
   aage ya peeche. Ye CLDR data se aata hai, andaze se nahi.

## Script ke hisaab se engine chuno (sabse bada faisla)
Har script ek jaisi nahi hoti. Teen kism:
1. **Seedhi LTR script** — Latin (Spanish/French/German/Portuguese/
   Turkish/Vietnamese), Cyrillic (Russian/Ukrainian), Greek, CJK
   (Chinese/Japanese/Korean), Thai: HTML + WeasyPrint + Noto font,
   hamara maujooda tareeka chalega.
2. **Judne wali / matra wali script** — Devanagari, Bengali, Tamil,
   Telugu, Malayalam, Thai, Khmer, Myanmar: akshar judte hain, matra
   idhar-udhar hoti hai. Shaping engine (HarfBuzz/Pango) pakka chahiye.
   WeasyPrint Pango se ye sahi karta hai (Hindi sabit hai). ReportLab
   kabhi nahi — shaping nahi hai, matra tootegi.
3. **RTL script** — Arabic, Urdu, Persian, Hebrew: daayein se baayein,
   akshar judte hain, beech me English/number ulta kram. **WeasyPrint
   ke official docs (v70 tak) me RTL/bidirectional text unsupported
   likha hai** — font lagane se sahi nahi hoga, vaada mat karo.
   RTL ke liye Chromium engine (Playwright/Puppeteer page.pdf) —
   HarfBuzz shaping + poora bidi algorithm andar hai, dir="rtl" +
   lang lagao, font embed karo. Ya fpdf2 + uharfbuzz shaping ON
   (set_text_shaping) chhote document ke liye.
   arabic-reshaper + python-bidi purana jugaad hai — sirf ReportLab
   jaise bina-shaping wale engine ke liye, line todne/table/mili-juli
   line me toot-ta hai. Naye kaam me mat lagao.

## Font niyam
- Har script ka **Noto** font pehli pasand: Noto Sans (Latin/Cyrillic/
  Greek), Noto Sans Arabic / Noto Naskh Arabic, Noto Nastaliq Urdu
  (Urdu ke liye Nastaliq hi sahi, Naskh Urdu me galat lagega),
  Noto Sans Hebrew, Noto Sans Devanagari/Bengali/Tamil..., Noto Sans
  SC/TC/JP/KR (CJK region ke hisaab se alag — ek hi akshar ka aakar
  China/Japan/Korea me alag hota hai, lang tag se sahi banta hai).
- Noto SIL OFL 1.1 license — muft, bechne wale kaam me bhi chalega,
  font akela bechna mana, license file saath rakho.
- Font file apne paas rakho aur @font-face se embed karo, system font
  ke bharose nahi — dusri machine par dabba (□ tofu) ban jayega.
  base_url pakka do warna font chupchaap nahi milega.
- Font-family ki chain: client script font pehle, phir English font,
  aakhir me sans-serif. unicode-range lagane se har akshar sahi font
  se uthta hai.
- Bold/italic bhi usi script ka rakho — Arabic/Devanagari me nakli
  italic (tedha) bura lagta hai, kuch script me italic hota hi nahi.
- Line-height script ke hisaab se: Arabic/Urdu/Devanagari/Thai ko
  zyada jagah (1.75-2.0), Nastaliq ko sabse zyada. Crammed kabhi nahi.

## HTML niyam
- Har hisse par lang=".." pakka (ar, ur, es, zh-Hans, ja...), RTL
  hisse par dir="rtl". Ek element me ek hi bhasha — mili-juli line
  me English naam/number/email ko <bdi> me band karo taaki kram na
  bigde.
- Number hamesha English ank (0-9) ya client ke ank — client se
  poochh kar tay karo, dono mila kar nahi.
- PDF ke andar text copy/search ho sake — tasveer bana kar chipkana
  mana. RTL me text layer kabhi-kabhi ulte kram me store hota hai,
  copy karke jaanch lo.

## Anuvaad quality (script sahi, matlab galat = bekaar)
1. Pehle **glossary** banao: khaas shabd, naam, technical term ka tay
   anuvaad; brand/naam kabhi anuvaad nahi, ek roop har jagah.
2. Anuvaad ke baad **back-translation** jaanch: dusri baar ulta
   anuvaad karke matlab milao — number, "nahi", "kam se kam/zyada se
   zyada" wale shabd sabse zyada bigadte hain.
3. Number/tareekh/naam ki 100% jaanch dono taraf mila kar.
4. **Sach seema:** jis bhasha ko hum padh nahi sakte, uska "perfect"
   vaada kabhi nahi. Bade/public kaam me native bolne wale se jaanch
   client ko saaf batao — ye kamzori nahi, imandari hai, izzat
   bachati hai. Chhota kaam: glossary + back-translation + sample
   pehle client ko dikha kar haan lo, phir poora banao.
5. AI anuvaad ki quality bhasha par hai: badi bhasha (Spanish/French/
   Arabic/Chinese) achhi, chhoti bhasha me galti zyada — pehle sample.

## Jaanch (delivery se pehle, har baar)
1. Har page render karke dekho: dabba (□) kahin nahi, akshar jude
   hue sahi, matra sahi jagah, RTL me line daayein se shuru.
2. Us script ke 3-4 mushkil shabd pehle se tay karke dekho (Hindi me
   मुख्यालय jaisa) — har bhasha ka apna test shabd rakho.
3. Mili-juli line jaancho: client bhasha + English naam + number +
   paisa ek line me sahi kram me hai ya nahi.
4. Box/section ginti English wale se milao — kuch chhoota to nahi.
5. Client ko pehle 1 page sample bhejo, haan mile tab poora.
6. Guarantee kabhi nahi; sample + jaanch dikha kar bharosa banao.

## Repository seekh (jaanch ke saath, kuch install nahi bina haan)
- **Kozea/WeasyPrint** (~9,870 taare, BSD-3, v70 Sep 2026, push Dec
  2026) — hamara mukhya engine LTR + Indic/CJK ke liye. Seema pakki:
  official docs me RTL/bidi unsupported.
- **harfbuzz/harfbuzz** (~6,314 taare, Old MIT, Dec 2026 update) —
  shaping ka asal engine, Chrome/Pango sab yahi use karte hain.
  Seedha use nahi, samajhna hai ki judne wali script kyun sahi banti.
- **notofonts/noto-cjk** (~4,229 taare, OFL 1.1) + notofonts ke har
  script ke alag repo — har bhasha ka muft font yahin se, license
  file saath.
- **py-pdf/fpdf2** (LGPL-3.0) — chhote PDF me uharfbuzz shaping +
  bidi support (2.7.8 se). LGPL shart: library badli ja sake, band
  karke bechna nahi.
- **mpcabd/python-arabic-reshaper** (MIT) + **MeirKriheli/python-bidi**
  — purana jugaad, sirf bina-shaping engine ke liye, naye kaam me mana.
- **python-babel/babel** (BSD-3, CLDR data) — tareekh/number/paisa
  client locale ke hisaab se. CLDR Unicode License, notice rakho.
- Chromium/Playwright page.pdf — RTL ka sabse bharosemand raasta,
  font container/machine me pakka rakho warna dabba.
- Mana: bina license font utha kar bechna, wkhtmltopdf RTL ke liye,
  tasveer-PDF, client ka data kisi anuvaad website par bina haan
  daalna.

## Aam galtiyaan
- Country dekh kar bhasha andaz lena (script galat nikli).
- WeasyPrint par Arabic/Urdu vaada kar dena bina sample jaanche.
- Urdu me Naskh font (Arabic jaisa lagega, Urdu wala nahi).
- Font embed na karna — apni machine par sahi, client ke paas dabba.
- Number/tareekh English format me chhod dena.
- Back-translation bina bhej dena, "nahi" gayab nikla.
