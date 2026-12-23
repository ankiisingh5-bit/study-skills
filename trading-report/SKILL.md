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
