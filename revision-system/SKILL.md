# Revision System — padha hua exam tak yaad rahe

## Kab use karein
GA/Current/Computer portion, English phrase, formula — jo bhi
exam ke din tak yaad rakhna hai. Naya portion padhna exam-pdf/
exam-mock ka kaam hai; ye skill uske baad ki revision chalati hai.

## Kadwa sach pehle
- Dobara padhna (rereading) aur highlight karna sabse kamzor
  tareeke hain — Dunlosky et al. 2013 ki 10 technique jaanch me
  low utility. Sirf do technique high utility: practice testing
  (active recall) aur distributed practice (spacing).
- Roediger & Karpicke 2006: ek hafte baad recall group ~61%,
  dobara padhne wala ~40%. Dobara padhna aasan lagta hai, wahi
  dhokha hai — mushkil lagna (desirable difficulty) seekhne ka
  saboot hai, kamzori ka nahi.
- Jawab khud banana (recall) option pehchanna (recognition) se
  zyada majboot hai. Isliye pehle bina option bole, phir MCQ.

## Pakka kram (har portion ke liye)
1. Day 0 seekho, aakhir me 5-10 min bina dekhe bolo/likho.
2. Day 1 recall test (purana + naya mila kar — interleaving).
3. Day 3-4 recall, galti wale box dobara.
4. Day 7-8 mixed mock (purane saare portion se sawal).
5. Day 14-15 aur exam se pehle aakhri mixed mock.
- Cepeda et al. 2006 (317 experiment): sahi gap exam tak ke
  samay ka ~10-20% hota hai. Exam 30 din door hai to gap 3-6
  din; exam 7 din door hai to gap 1-2 din. Ek fixed schedule
  sab par nahi chalta.
- Galti wala item schedule se bahar: use agle din phir lao,
  sahi hone par hi gap badhao (FSRS ka DSR vichaar — difficulty,
  stability, retrievability; mushkil item jaldi, pakka item der se).

## Roz ka bojh seema
- Revision naye portion ko kha jaye to system fail hai. Roz
  revision naye padhai ke samay ka ~1/3 se zyada nahi.
- Due list lambi ho to pehle galti wale aur exam-trap wale,
  pakke wale chhodo — sab karna zaroori nahi, sahi chunna hai.
- Mock me galti = revision list ka sabse upar wala item.
  Galti ka kaaran likho (bhool gaya / confuse hua / padha hi nahi).

## Record (bina iske system andha hai)
assets/revision-tracker.csv: item, portion, pehli tareekh,
aakhri recall, natija (sahi/galti), agla due, galti kaaran.
scripts/due_list.py aaj ke due item deta hai.

## Repository jaanch (24 Dec 2026, kuch install nahi)
- open-spaced-repetition/free-spaced-repetition-scheduler — MIT,
  FSRS algorithm ka ghar (DSR model), implementation nahi spec hai.
- open-spaced-repetition/py-fsrs — MIT, Python package; lagana ho
  to ANKIT ki haan se, abhi apna halka script kaafi hai.
- open-spaced-repetition/fsrs4anki — MIT, Anki ke liye; Anki app
  alag seekhna padega, abhi PDF+mock system hi chalega.
- Mana: paid revision app/course, bina jaanch ke deck download
  (galat fact exam me le jayega), teacher material bahar upload.

## Seema
- Ye tareeka yaad pakki karta hai, samajh nahi banata — pehli
  baar samajh kar padhna phir bhi zaroori hai.
- Schedule andaaza hai; asal saboot mock score hai. Score na
  badhe to gap/item badlo, wahi dohrana band karo.
- Haath test baaki: GA Day 1-2 par Day 1/3/7 recall chala kar
  mock score se naapna.
