---
name: trading-report
description: 'Paper trading ki roz ki report aur backtest replay sahi tareeke se likhna. Use when paper trade ka din ka hisaab, no-trade din ki report ya strategy replay test karna ho. Do not use asli paisa lagane ya dusre ke account me trade karne ke liye.'
---

# Trading Report Skill

## Pakke niyam
- Asli paisa tabhi jab paper test ka gate pass ho aur saaf haan mile.
  Usse pehle sirf paper. Signal na aaye to trade nahi — zabardasti
  (forced) trade hamesha nuksan deta hai, ye seekha hua sabak hai.
- Dusre ke naam/account me trade kabhi nahi, marzi ho tab bhi nahi.
  Sirf aam jaankari aur surakshit lambe samay ki baat ho sakti hai.
- Sarkari naukri ho to intraday/F&O nahi, sirf lambe samay ka nivesh.
- Signal bechne wale ko paisa kabhi nahi. Offshore forex nahi.

## Roz ki report (har din, trade ho ya na ho)
1. Test ka naam aur equity alag-alag label karke likho; do test ke
   aankde kabhi mat milao.
2. Har trade: samay, disha, entry, SL/target, exit, munafa/nuksan.
3. Wajah aisi bhasha me jo samajh aaye — candle, level, volume.
   Machine-rule se chala trade ko apni samajh wala faisla mat batao;
   saaf kaho rule se chala tha.
4. No-trade din bhi report do, wajah ke saath. Chup rehna galat hai.
5. Din ka stop/target hit hua to batao, position khuli hai ya band.
6. Seekh ek line me: aaj kya sikha, kal kya dekhna hai. Naya filter
   seedha engine me nahi — pehle observe/backtest, phir haan ke baad.
7. Koi jeet ki guarantee nahi. Range wale din breakout dono taraf
   dhokha de sakta hai, ye sach likho.

## Backtest / replay tareeka
- Time Machine tareeka: setup ko hazaaron baar purane data par replay
  karke dekho, paisa lagane se pehle. Entry se pehle exit aur risk plan.
- Position size pehle tay karo; ek trade ka risk seema me rakho.
- Creator/reel ke daave pehle jaancho: asli hai ya funnel/hype.
  Wealth-flex aur guarantee wale daave chhodo, tareeka seekho.
- Din ke beech niyam mat badlo. Badlaav sirf din ke baad, haan ke saath.

### Backtest ka pakka kram (repository seekh, 24 Dec 2026)
1. Pehle sawal saaf likho: kaun sa ek niyam parakh rahe hain (jaise
   retest entry, VWAP filter) — ek baar me ek badlaav, sab ek saath nahi.
2. Data asal wala lo: Upstox read-only candle pehle (neeche dekho).
   Data ka samay, instrument, candle size (1-min/5-min) report me likho.
   Aadha/toota data ho to backtest ka number bharose layak nahi — batao.
3. Niyam code me likhne se pehle kagaz par: entry shart, SL, target,
   time stop, din ka stop, zyada-se-zyada trade. Band candle par faisla,
   wick par nahi; aage ka data (lookahead) kabhi mat ghusao — jo us
   pal pata nahi tha, wo backtest me bhi nahi pata hona chahiye.
4. Spot candle par signal parakho, phir option ka P&L alag nikalo:
   premium, charges (STT/brokerage/GST), slippage jod kar net. Spot ke
   point ko seedha option ka munafa mat batao — theta/IV premium ghata
   sakta hai sahi disha me bhi.
5. Do hisse rakho: purana hissa niyam banane ke liye, baad wala hissa
   parakhne ke liye (out-of-sample). Jo niyam sirf banane wale hisse me
   chamke aur parakh wale me gire, wo overfit hai — engine me nahi jayega.
6. Parameter thode rakho. Hazaaron combination ghuma kar sabse accha
   chunna khud ko dhokha hai (vectorbt seekh). Paas ke parameter par bhi
   nateeja theek rahe tabhi niyam majboot hai.
7. Nateeja sirf munafa nahi: trade ginti, jeet-dar, ausat jeet/haar,
   expectancy, sabse badi girawat (max drawdown), lagatar haar, charges
   ke baad net, R-multiple. 20-30 trade ka sample chhota hai — Sharpe/
   Kelly jaise number us par dhokha dete hain, pehle drawdown/net dekho.
8. Backtest pass matlab paisa pakka nahi. Kram hamesha: backtest →
   paper par observe → haan → engine/live gate. Backtest ka nateeja
   report me "purane data par" label ke saath, vaade ki bhasha kabhi nahi.

## Candle, level, volume padhna (24 Dec 2026 seekh)
- Breakout band (close) candle se maano, wick se nahi. Level ke paar
  wick + wapas andar close = sweep/rejection. Badi body = iraada saaf,
  chhoti body + lambi wick = ladai. Candle akeli signal nahi — level +
  candle + volume teeno milein tab setup.
- Level zone hai, line nahi: PDH/PDL/PDC, opening range 9:15–9:30,
  VWAP, swing high/low, gol number, range ka 50%. VWAP disha filter:
  upar sirf CALL soch, neeche sirf PUT; VWAP ke aas-paas katna = range din.
- Spot index ka volume nahi hota, futures volume dekho; tulna usi samay
  ke aam volume se. Breakout par ~1.5–2x volume = jaan; kam volume
  breakout aksar wapas. Pullback par volume ghate, continuation par badhe.
- OI/PCR/max-pain sirf tasdeeq, entry ka kaaran kabhi nahi.
- Retest tareeka: close se break → wapas level → level pakde + VWAP
  sahi taraf → entry, SL level ke paar chhota. Chase kabhi nahi.
  Range din ORB dono taraf dhokha deta hai (23 Dec 2026 apna saboot).
  Naya filter engine me observe/backtest + haan ke baad hi.

## Greeks aur strike (buyer ke liye)
- Delta ATM ~0.5; intraday ATM/halki ITM, door OTM lottery. Strike
  premium se nahi delta + SL points se chuno.
- Theta buyer ka roz ka kiraya, expiry paas tez — time stop 30–45 min.
  Gamma expiry din ATM par sabse zyada, slippage bhi wahi sabse zyada.
  IV crush: event ke baad sahi disha me bhi premium gir sakta hai.
- Lot size jaanch kar likho (Dec 2026: Nifty 65 weekly Tue expiry,
  BankNifty 30 monthly last Tue). Charges net me jodo (options STT
  sell premium 0.15%, 1 Apr 2026 se); gross munafa report mat karo.

## Risk aur position size
- Lots = rupee-risk ÷ (SL premium points × lot size), neeche round.
  Size pehle, entry baad me. 1 lot bhi capital ke hisaab se bada ho
  sakta hai — SL points chhota setup aur kam trade hi raasta hai.
- R-multiple aur expectancy dekho, sirf jeet-dar nahi. 1:2 par
  charges se pehle breakeven jeet-dar 33.3%.
- Din ka stop capital ke % me likho; seema aam 2–3% se badi ho to
  report me sach batao, niyam haan ke bina mat badlo.
- SEBI sach yaad rakho: FY22–FY24 93% individual F&O trader nuksan me.
  Paper gate isiliye hai. Guarantee kabhi nahi.
- Journal har trade: level, candle close/wick, VWAP taraf, volume
  tulna, delta/strike, SL points + rupee-risk, charges baad net, R.
  Log me jo nahi, report me wo mat banao.

## Repository wale auzaar (GitHub seekh, 24 Dec 2026 — jaanch ke saath)
Kuch install bina jaanch/haan ke nahi. Har auzaar ka kaam, license aur
khatra pehle dekho; taare/update badal sakte hain, lagane se pehle
dobara jaancho. Koi repository signal ya munafe ki guarantee nahi deti.

### Candle data — asal data pehle
- **upstox/upstox-python** (official SDK, MIT): sabse bharosemand raasta.
  Historical/intraday 1-minute candle, option chain Greeks ke saath,
  expired instrument ki purani candle — replay/Time Machine isi se
  majboot hoga. Read-only Analytics Token (1 saal) hi paper gate tak;
  order wala access alag hai, gate + haan bina kabhi nahi. Token/secret
  kabhi chat, note ya repo me nahi. Rate-limit (429) aaye to ruk jao,
  zor mat lagao.
- **ranaroussi/yfinance** (Apache-2.0, ~26K taare): Yahoo se muft candle,
  roz ke chart/PDH-PDL ki dusri jaanch ke liye. Khatra: unofficial, kabhi
  band/rate-limit; intraday sirf pichhle ~60 din; option premium ka purana
  data nahi milega; data personal use ke liye, bechna nahi.
- **jugaad-py/jugaad-data** (~612 taare): NSE bhavcopy/index/F&O purana
  record. Khatra: license custom "YOLO" (pakki open license nahi), NSE
  site badle to toot sakta hai. Sirf apne record ke liye, baantna/bechna nahi.
- VWAP/indicator ka hisaab apne code me seedha likho — pandas-ta ka asal
  repo GitHub se gayab hai, bina jaanch fork mat lagao.

### Backtest engine
- **kernc/backtesting.py** (AGPL-3.0, ~9.5K taare): ek strategy ka saaf
  backtest + chart, seekhne me sabse aasan. ORB/retest niyam candle par
  parakhne ke liye pehla auzaar. Khatra: ek instrument, options premium/
  Greeks ka model nahi — spot par signal test hoga, option P&L charges/
  slippage jod kar alag nikalo; candle ke andar SL/target ka andaaza asal
  fill se alag ho sakta hai. AGPL: apne research me free, badla version
  service/product me do to source kholna hoga.
- **polakowo/vectorbt** (Apache-2.0 + Commons Clause, ~10.2K taare):
  hazaaron parameter ek saath tez parakhna, walk-forward. ORB samay/SL/
  target ki majbooti jaanchne ke liye. Khatra: overfitting sabse bada —
  pichhle data me chamka niyam aage dhokha de sakta hai; options support
  nahi; Commons Clause matlab software bechna mana; PRO paid hai, lena nahi.

### Report card
- **ranaroussi/quantstats** (Apache-2.0, ~8.1K taare): drawdown, Sharpe,
  mahina-dar-mahina, Monte Carlo report. December/January summary ko ek
  jaise number me badalne ke liye. Khatra: formula kabhi sudhre hain —
  apne haath ke hisaab se milaan pakka; chhote sample (20-30 trade) par
  Sharpe/Kelly dhokha dete hain. Report ka kram: pehle net (charges ke
  baad), max drawdown, jeet-dar, expectancy, lagatar haar — baaki baad me.

### Options hisaab
- **vollib** (MIT; purana py_vollib): Black-Scholes se option price, IV,
  Greeks. Kaam: ATM premium theta se kitna ghatega, IV badhne se kya
  hoga — apna hisaab jaanchna. Khatra: unit sabse bada jaal — theta per
  din hai (intraday ke liye samay ka hissa lo), vega per 1 vol-point;
  galat padha to 100/365 guna galti. Expiry ke paas analytical Greeks
  use karo. Ye model hai, bazaar ka asal premium alag chal sakta hai —
  model ke number ko asal daam mat batao.

### Platform — abhi sirf padhna
- **marketcalls/openalgo** (AGPL-3.0, ~3.2K taare): India ke 35+ broker
  (Upstox samet) ka self-hosted platform, options analytics + sandbox.
  Khatra: asal order bhej sakta hai — paper gate, haan aur SEBI algo/
  static-IP niyam ki jaanch bina live connect bilkul nahi. Server khud
  chalana padega, bhaari hai. Abhi sirf dhancha seekhna hai.

### Mana list (repository me bhi)
- backtrader: mashhoor par 2023 se band — naya kaam is par nahi.
- Crypto/forex bot: hamara kaam sirf Indian market, offshore mana hai.
- "Guaranteed profit / 90% accuracy" signal repository: jaal hai.
  SEBI aankda yaad rakho — 93% F&O trader nuksan me (FY22–FY24).
- Dusre ke account/API key se auto-trade: kabhi nahi. Apna account bhi
  gate ke baad hi, read-only pehle.

### Lagane ka kram (haan ke baad hi)
1. Upstox read-only candle se apna replay/Time Machine majboot karo.
2. backtesting.py se retest/VWAP filter ka backtest — observe + haan ke
   baad hi engine me badlaav.
3. quantstats se mahine ki summary, haath ke hisaab se milaan ke saath.
4. OpenAlgo/live order sabse aakhir me, gate + SEBI niyam jaanch kar.
