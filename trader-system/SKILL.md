---
name: trader-system
description: 'Trader ki 5 skills ek system me chalana — data analysis, research, focus, self-control/discipline aur record keeping/journal. Use when paper trade se pehle discipline gate, roz ka journal, hafta/mahina review ya setup ka asal edge naapna ho. Do not use asli paisa lagane, signal bechne ya dusre ke account me trade karne ke liye.'
---

# Trader System — 5 skills, ek roz ka system (paper pehle)

## Kadwa sach pehle
- Ye 5 skills alag-alag salah nahi hain, ek band loop hai:
  research → focus (ek setup) → data analysis → discipline gate
  → record → review → ek sudhaar → phir research. Loop toota
  to skill kagaz par hai, kaam me nahi.
- Paper hi hai abhi. Real paisa gate pass + saaf haan ke baad hi.
  Forced trade kabhi nahi, no-trade bhi position hai. Dusre ke
  naam/account me trade kabhi nahi. Offshore forex/crypto nahi.
  Signal bechne wale ko paisa kabhi nahi. Sarkari naukri ho to
  intraday/F&O nahi.
- SEBI sach: FY22–FY24 me 93% individual F&O trader nuksan me the.
  Isiliye jeet ka daava nahi, naapna hai: journal hi saboot hai.
- Chart padhna trading-pro skill me hai, roz ki report
  trading-report skill me. Ye skill un dono ko chalane wala
  system hai — dohraav nahi, bandhan hai.

## 1. Data analysis — number se faisla, bhavna se nahi
- Har setup ka asal edge journal se naapo: trade ginti, jeet-dar,
  ausat jeet/haar, expectancy (rupaye aur R dono), profit factor,
  max drawdown, lagatar haar, charges ke baad net.
- Ek saath teen hisaab alag rakho: (a) saare trade, (b) niyam
  wale (clean) trade, (c) galti (mistake) wale trade. Clean aur
  mistake ka antar hi discipline ki keemat hai — wahi sabse
  pehle sudhaarne wali cheez hai.
- Setup/regime/samay ke hisaab se tod kar dekho: kaun sa setup,
  kis regime me, kis samay (9:30–11:30 / 11:30–13:30 / baad me)
  asal me jeetta hai. 20–30 trade ka sample chhota hai — us par
  bada daava ya Sharpe/Kelly ka dhokha nahi.
- Ek baar me ek badlaav. Badlaav pehle observe/backtest, phir
  haan, phir engine. Din ke beech niyam kabhi nahi badlega.
- Auzaar: `scripts/discipline_gate.py review journal.csv` —
  bina install, shudh Python. Number haath ke hisaab se milao.

## 2. Research — din se pehle, din ke beech nahi
- Subah ki taiyaari (15 min, bazaar khulne se pehle likho):
  aaj expiry hai kya, RBI MPC/CPI/GDP/budget jaisa bada event,
  result season, Gift Nifty gap, Asia/US futures disha, India
  VIX, kal ke PDH/PDL/PDC, aaj ke level. Ye sab filter hai,
  din ke trade ka signal nahi — signal price/level se hi.
- Event din ka niyam pehle likho: IV crush ka khatra, premium
  mehnga, size chhota ya no-trade. Event ke baad sahi disha me
  bhi premium gir sakta hai.
- Research ka matlab khabar jama karna nahi: har observation ko
  testable sawal banao ("chop din ORB retest kitna jeetta hai?")
  aur replay/paper data se jawab lo. Bina test ke raay trade
  nahi banti.
- Source pakka wala: RBI/NSE/MOSPI ki official jaankari pehle.
  Hardcoded calendar purana pad jata hai — har saal official
  list se taaza karo, tareekh andaaze se kabhi nahi.

## 3. Focus — ek bazaar, ek setup, ek samay
- Hamara kshetra pakka: Nifty/BankNifty index options hi.
  Stock options (liquidity/spread kharab), forex, crypto —
  nahi. Gehraai ek jagah hi edge banati hai.
- Ek samay me ek setup parakhna: 5 setup ki soochi trading-pro
  me hai, par hafta ka dhyaan ek setup par — usi ka journal
  number pakka karo, phir dusra.
- Din me ek hi kaam ek samay: trade ke samay chart+gate, review
  ke samay journal. Reel/creator dekhna research samay me,
  trade ke beech kabhi nahi — dusre ki jeet dekh kar apna
  plan badalna focus todna hai.
- No-trade din focus ki haar nahi hai. Signal na aaye to din
  safal hai agar niyam nahi toota.

## 4. Self-control / discipline — gate pehle, entry baad me
Entry se pehle discipline gate chalao
(`scripts/discipline_gate.py gate ...`). BLOCK matlab trade
nahi, chahe candle kitni bhi sundar ho:
- Plan likha nahi (entry/SL/target/time stop/invalidation) → BLOCK
- Regime chop + breakout setup → BLOCK (23 Dec 2026 dono loss
  yahi the — false breakout chase)
- Confluence score 6 se kam (8 me se, trading-pro wala) → BLOCK
- Target:risk 1:2 se kam → BLOCK (hisab na baithe to trade
  chhodo, size badha kar hisab mat bithao)
- Din ka stop hit → BLOCK, din khatm. Teen SL lagatar → BLOCK
- Haar ke turant baad badla (revenge) trade: kam-se-kam 15 min
  rukna + size kabhi bada nahi. Haar ke baad size badhana
  sabse mehenga pattern hai.
- Pehla breakout chase kabhi nahi — retest/pullback confirmation.
- SL peeche khiskana (widen) mana; 1R pehle wala SL hi hai,
  baad me badla to journal me galti likho.
- Din ka stop/target capital ke % me likho. Seema badi ho to
  report me sach batao; niyam haan ke bina mat badlo. (Paper
  ₹20,000 par ₹3,000 stop = 15% — January summary me charcha
  ke liye flagged hai, gate use badalta nahi, sirf rokta hai
  jab seema hit ho.)
- Bhavna journal me likho (shaant/dar/lalach/gussa) — bhavna
  chhupana nahi, naapna hai. Gusse wale trade ka number alag
  dikhega to pattern khud bolega.

## 5. Record keeping — journal hi asal teacher hai
- Har trade, usi din, ek line: tareekh, samay, test naam,
  instrument, setup, regime, confluence, entry/SL/target/exit,
  risk rupaye, charges baad net, R-multiple, galti (mistake)
  tag, plan follow hua ya nahi, bhavna, ek line seekh.
  Template: `assets/journal-template.csv`. Asal journal:
  `~/workspace/trading/journal/` (private, public skill me
  kabhi nahi).
- No-trade din bhi ek line: regime, kyun nahi liya. Bina iske
  "sabr" ka number kabhi saabit nahi hoga.
- Do test ke aankde kabhi mat milao — test naam har line me.
  Log me jo nahi, report me wo mat banao. Rule-trade ko
  candle-logic kehna galat hai.
- Hafte ka review (30 min): expectancy R me, clean vs mistake
  antar, sabse mehenga trap, ek hi sudhaar agle hafte ke liye.
  Mahine ka review: setup-wise edge, drawdown, niyam badlaav
  ka faisla (observe/backtest + haan ke baad hi).
- Backup: journal file ki copy surakshit jagah; ek file khona
  matlab mahino ki seekh khona.

## Roz ka kram (pakka)
1. Subah research note (15 min) — event/expiry/level/regime andaaza.
2. Bazaar me: regime → level → setup → gate PASS → paper entry.
3. Har trade/no-trade usi din journal me.
4. Shaam report trading-report skill se, test/equity label ke saath.
5. Hafte me ek review, ek sudhaar. Mahine me bada hisaab.

## Repository wale auzaar (GitHub jaanch, 24 Dec 2026)
Kuch install bina jaanch/haan ke nahi. Taare lokpriyata hai,
edge ka saboot nahi. Apna journal CSV + chhota script abhi
kaafi hai; bhaari journal app tabhi jab trade ginti bade.
- **LuxAlgo/trade-journal** (~543–692 taare, MIT, early release):
  self-hosted journal, expectancy/R/drawdown, weekday/samay/
  setup/mistake breakdown, SQLite local. Khatra: early release,
  schema badal sakta hai; Indian broker import pakka nahi;
  Node/Docker chalana padega. Tareeka seekhne ke liye best.
- **Eleven-Trading/TradeNote** (~1,004 taare, GPL-3.0): purana
  mashhoor open journal. Khatra: GPL copyleft; apne kaam me
  free, badla version baanto to source kholna hoga.
- **khata-dev/khata** (Apache-2.0, bahut naya, ~3 taare):
  Indian broker ke liye bana journal, setup/psych/mistake tag.
  Khatra: naya hai, bharosa test ke baad; broker sync matlab
  account access — paper gate se pehle connect kabhi nahi.
- **gillani-hello/ai-trading-journal** (MT5 ke liye): revenge/
  overtrading/SL-widen pakadne wale behavioural flag aur unki
  keemat — ye tareeka hamare script me liya hai. MT5/forex
  hamara kaam nahi, install nahi.
- **tradeloop-tilt-checker** (Apache-2.0, PyPI): haar ke baad
  size badhana/tilt cluster pakadta hai, local CSV, upload
  nahi. Hosted product ka open-core hai — tareeka liya,
  install nahi.
- **Shubhamkumartrichy/claude-trading-skills-india**
  (trading-discipline skill): pre-trade gate PASS/BLOCK +
  circuit breaker (din/hafta/mahina seema) — hamare gate ka
  dhancha yahi se majboot hua. Bina jaanch install nahi.
- **ranaroussi/quantstats** (Apache-2.0, pehle se jaancha hua):
  mahina summary/drawdown report ke liye, haath ke hisaab se
  milaan ke saath.
- Mana: Journalit/Deltalytix jaise source-available par
  non-commercial bandish wale ko "open source" samajhna;
  hosted journal par private P&L upload bina haan; broker
  auto-sync/order access paper gate se pehle; "AI coach
  guarantee" daava.

## Coverage sach
- Padh kar seekha + gate/review script bana kar synthetic data
  par test kiya hai (24 Dec 2026). Asal kasauti roz ka journal
  hai: clean vs mistake ka antar asal paper data par dikhna
  baaki hai.
- Script salah hai, engine nahi — engine ke niyam isse nahi
  badle. Badlaav observe/backtest + haan ke baad hi.
