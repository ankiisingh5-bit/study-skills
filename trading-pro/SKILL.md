---
name: trading-pro
description: 'Pro trader ki tarah Nifty/BankNifty intraday chart padhna — indicator, chart pattern, price action, regime, confluence, entry/exit aur risk ek saath. Use when chart analysis, setup banana, indicator/pattern samajhna ya paper trade ka logic jaanchna ho. Do not use asli paisa lagane, signal bechne ya dusre ke account me trade karne ke liye.'
---

# Trading Pro Skill (Nifty/BankNifty intraday options, paper pehle)

## Kadwa sach pehle
- Indicator aur pattern bhavishya nahi batate. Indicator peeche ka
  hisaab hai (lagging), pattern pehchan aadhi subjective hai. Edge
  ek indicator se nahi banta — regime + level + price action +
  risk + journal, paanchon milkar banta hai, wo bhi paper par
  saboot ke baad.
- SEBI sach: FY22–FY24 me 93% individual F&O trader nuksan me the.
  Isiliye kram pakka hai: seekho → backtest/replay → paper →
  gate pass + haan → tabhi asli paisa. Paper trading hi hai abhi,
  real paisa nahi. Forced trade kabhi nahi, signal na aaye to
  no-trade bhi position hai.
- Dusre ke naam/account me trade kabhi nahi. Offshore forex/crypto
  nahi. Signal bechne wale ko paisa kabhi nahi. Sarkari naukri ho
  to intraday/F&O nahi.

## Pro trader ka kram (har din, isi order me)
1. **Regime pehle:** aaj trend din hai ya range/chop? Pehchan:
   din ka range, VWAP ke upar-neeche keemat kitni der, pehle
   30 min ka breakout fail = chop ka sanket, Nifty-BankNifty ek
   disha ya alag, market breadth (advance/decline), India VIX.
   Chop din me breakout strategy band — yahi sabse bada filter hai
   (23 Dec 2026 dono loss range din ke false breakout the).
2. **Badi tasveer (HTF bias):** 15-min/1-hour par HH-HL (uptrend),
   LH-LL (downtrend) ya sideways. Bias ke khilaf trade sirf
   level par reversal saboot ke saath, warna nahi.
3. **Level map:** PDH/PDL/PDC, opening range 9:15–9:30 high/low,
   VWAP, swing high/low, gol number, range ka 50% (equilibrium),
   kal ki range. Level zone hai line nahi; 2-3 wajah ek jagah =
   mazboot level. Entry level ke paas, beech chart me nahi —
   beech me SL bada aur target chhota hota hai.
4. **Setup:** neeche wale setup me se ek, pehle se likha hua.
   Setup ke bina entry nahi, chahe candle kitni bhi sundar ho.
5. **Confirmation:** band (close) candle, wick nahi. Level ke paar
   close + VWAP sahi taraf + volume tasdeeq. Pehla breakout chase
   kabhi nahi — retest ya pullback confirmation.
6. **Risk pehle:** SL points, rupee-risk, lot size formula se,
   target kam-se-kam 1:2, time stop 30–45 min. Hisab na baithe
   to trade chhodo, size badha kar hisab mat bithao.
7. **Journal:** har trade ka kaaran, R-multiple, charges ke baad
   net. Fail setup ka kaaran ginna — jo trap sabse zyada mare,
   pehla filter usi par.

## Indicator — kaun sa, kis kaam, seema kya
Indicator signal nahi, filter/tasdeeq hai. Ek kism ke do indicator
ek saath lagana ek hi baat do baar sunna hai. Kul 3-4 se zyada
chart par nahi.

### Trend wale
- **VWAP (sabse zaroori intraday):** din ki ausat keemat. Upar
  sirf CALL soch, neeche sirf PUT. VWAP ke aas-paas baar-baar
  katna = range din. VWAP band (±1/±2 sigma) se zyada door
  keemat = thaki hui, chase khatarnak, pullback ka intezaar.
- **EMA 9/21 (5-min) aur EMA 50:** disha aur pullback zone.
  EMA ke upar keemat + EMA upar ki taraf = trend saath hai.
  Sideways me EMA cross baar-baar dhokha deta hai — regime
  filter ke bina EMA cross par entry nahi.
- **Supertrend (10, 3×ATR):** trend disha + trailing SL ka
  andaaza. Range me flip-flop karta hai, wahi uski seema hai.
- **ADX (14):** trend ki taakat, disha nahi. ADX 20 se neeche =
  range, breakout par bharosa kam; 25 se upar = trend me jaan.
  ADX badh raha ho to trend majboot ho raha hai.

### Momentum wale
- **RSI (14):** 50 ke upar bullish jhukaav, neeche bearish —
  intraday me ye 70/30 overbought se zyada kaam ka hai. Trend
  din me RSI 70 ke upar der tak reh sakta hai, sirf RSI dekh
  kar ulta trade kabhi nahi. Divergence (keemat naya high, RSI
  nahi) chetaavni hai, entry nahi — level par price action
  mile tabhi matlab.
- **MACD (12,26,9):** trend + momentum ek saath, par sabse
  lagging. Cross entry ka kaaran nahi, disha ki tasdeeq hai.
  Histogram ghata = momentum thak raha hai.
- **Stochastic:** range din me level par kaam ka, trend din me
  baar-baar galat. Hamare breakout kaam me peeche rakho.

### Volatility wale
- **ATR (14):** din/candle ki aam chaal. SL ATR ke hisaab se
  rakho (jaise 1–1.5× ATR 5-min), andaaze se nahi. ATR bahut
  chhota = sust din, premium theta khayega; bahut bada =
  SL fisalna (slippage) zyada, size ghatao.
- **Bollinger Bands (20, 2σ):** band sikudna (squeeze) = badi
  chaal ki taiyaari, disha nahi batata. Band ke bahar close +
  volume = momentum; band ko chhoo kar wapas andar = range
  me rejection. Squeeze ke baad pehla breakout bhi retest
  maangta hai, chase nahi.

### Volume wale
- Spot index ka volume nahi hota — futures volume dekho, tulna
  usi samay ke aam volume se. Breakout candle par 1.5–2× volume
  = jaan; kam volume breakout aksar wapas aata hai.
- **OBV / volume profile:** keemat upar par OBV neeche =
  kamzori ki chetaavni. Zyada volume wala daam-kshetra (value
  area) support/resistance ki tarah kaam karta hai.
- Option chain OI/PCR/max-pain sirf tasdeeq, entry ka kaaran
  kabhi nahi. OI badhne ka matlab writing bhi ho sakta hai,
  buying bhi.

## Chart pattern — intraday me jo asal me kaam ke
Pattern tabhi gino jab level par bane aur band candle se
confirm ho. Pattern ka target = pattern ki unchaai, par pehle
1:2 risk hisaab baithe tabhi trade.
- **Flag / pennant:** tez chaal ke baad chhota ulta jhukaav,
  phir wahi disha. Trend din ka sabse saaf continuation setup.
  Breakout retest par entry, SL flag ke dusre kinare.
- **Triangle (ascending/descending/symmetrical):** sikudti range,
  ek taraf level baar-baar test. Test zyada = level kamzor.
  Close se break + retest; symmetrical me disha pehle se tay
  mat karo, break jo kahe wahi.
- **Rectangle / range:** upar-neeche saaf seema. Range ke beech
  trade nahi; kinare par rejection ya close-break + retest.
  Range din me yahi asal khel hai, breakout chase jaal hai.
- **Double top / double bottom:** ek level do baar fail, beech
  ki gardan (neckline) toote tab confirm. Dusri baar volume
  kam ho to reversal ki sambhavna zyada. Neckline retest entry.
- **Head & shoulders (ulta bhi):** intraday me kam banta hai,
  bane to neckline close-break hi confirmation hai, pehle
  andaaza lagana galti hai.
- **Wedge (rising/falling):** sikudta jhukaav, aksar ulta
  mudta hai par trend me continuation bhi ho sakta hai —
  VWAP/HTF bias se faisla, pattern akela nahi.
- **Cup & handle, bade pattern:** ye roz/hafte ke chart ke hain,
  5-min intraday me inka naam lena khud ko dhokha hai. Timeframe
  ke hisaab se pattern chuno.
- **Candlestick pattern:** engulfing, pin bar/hammer, shooting
  star, morning/evening star — sirf pehle se bane level par,
  band candle par. Doji range ke beech me koi signal nahi.
  Candle akeli kabhi kaafi nahi: level + candle + volume.

## Price action aur structure
- HH-HL = uptrend, LH-LL = downtrend, barabar high-low = range.
  Structure toote (aakhri HL ke neeche close) to bias badlo,
  purani soch se chipke mat raho.
- Liquidity sweep: level ke paar wick, SL hunt, phir wapas andar
  close = jaal tha, ulta move ki taiyaari. Sweep ke baad
  confirmation candle mile tabhi ulta socho, wick dekh kar
  turant nahi.
- Displacement: badi body wali candle level ke paar band =
  iraada saaf. Chhoti body + lambi wick = ladai, iraada nahi.
- Pullback entry VWAP/EMA/level zone par + confirmation close =
  sabse safe entry, thoda late. Breakout chase = sabse kharab
  price. Retest beech ka raasta. Kaun si entry hamare model par
  jeetti hai ye replay/paper se naapna hai, andaaze se nahi.

## Setup soochi (paper par parakhne layak)
1. **ORB retest:** opening range close-break → retest level
   pakde + VWAP sahi taraf + volume → entry, SL level paar.
2. **VWAP pullback:** trend din, keemat VWAP/EMA21 par wapas,
   rejection candle band → trend disha entry.
3. **Range kinara rejection:** range din, kinare par sweep +
   wapas andar close → dusre kinare ki taraf, chhota target.
4. **Flag continuation:** tez chaal + flag + close-break retest.
5. **Double top/bottom neckline:** neckline break + retest.
Har setup pehle kagaz par: entry shart, SL, target, time stop,
kis regime me chalega, kis me band. Bina likhe setup trade nahi.

## Options ki khaas baat (buyer)
- Delta ATM ~0.5; intraday ATM/halki ITM, door OTM lottery.
  Strike premium se nahi delta + SL points se chuno.
- Theta buyer ka kiraya — time stop SL jitna zaroori. Gamma
  expiry din ATM par sabse zyada, slippage bhi wahi. IV crush:
  event ke baad sahi disha me bhi premium gir sakta hai.
- Lot size/expiry/charges jaanch kar likho (Dec 2026: Nifty 65
  weekly Tue, BankNifty 30 monthly last Tue; options STT sell
  premium 0.15%). Net hamesha charges ke baad.

## Risk — pro trader ki asal pehchan
- Lots = rupee-risk ÷ (SL premium points × lot size), neeche
  round. Size pehle, entry baad me. 1 lot bhi capital se bada
  ho sakta hai — tab SL chhota setup aur kam trade hi raasta.
- R-multiple/expectancy dekho, jeet-dar akeli nahi. 1:2 par
  charges se pehle breakeven jeet-dar 33.3%.
- Din ka stop capital ke % me; teen SL lagatar = din khatm
  (badla trade sabse mehenga). Din ke beech niyam kabhi nahi
  badlega; badlaav observe/backtest + haan ke baad hi.
- Samay: 9:15–9:30 range banti hai, pehle 15 min sabse
  khatarnak; 9:30–11:30 asal move; 11:30–13:30 chop + theta;
  14:30 ke baad expiry din gamma tez.

## Confluence score (entry se pehle ginna)
Har point ek: regime sahi, HTF bias saath, level par entry,
band candle confirmation, VWAP sahi taraf, volume tasdeeq,
Nifty-BankNifty ek disha, 1:2 hisaab baitha. 6 se kam ho to
trade chhodo — ye score paper journal me likho, phir naapo
kaun sa score asal me jeetta hai. Score andaaza hai jab tak
paper data use saabit na kare.

## Backtest/replay aur journal
- Ek badlaav ek baar, asal data (Upstox read-only candle),
  lookahead kabhi nahi, spot signal alag + option P&L charges/
  slippage ke saath alag, out-of-sample parakh, parameter kam.
- Nateeja: trade ginti, jeet-dar, expectancy, max drawdown,
  lagatar haar, charges baad net, R-multiple. 20-30 trade ka
  sample chhota hai.
- Journal har trade: regime, level, setup naam, confluence
  score, candle close/wick, VWAP taraf, volume tulna, delta/
  strike, SL points + rupee-risk, net, R, fail kaaran.
  Log me jo nahi, report me wo mat banao — rule-trade ko
  candle-logic kehna galat hai.

## Repository wale auzaar (GitHub jaanch, 24 Dec 2026)
Kuch install bina jaanch/haan ke nahi. Taare lokpriyata hai,
edge ka saboot nahi. Lagane se pehle licence/update dobara jaancho.
- **TA-Lib/ta-lib-python** (~12.6K taare, BSD-2-Clause, Dec 2026
  active): 200+ indicator + 61 candlestick pattern, industry
  reference. Khatra: EMA/RSI/ATR/ADX jaise ~20 indicator ka
  jawab kitna purana data diya is par thoda badalta hai —
  backtest aur live me ek jitna data rakho, warna number alag.
- **bukosabino/ta** (~5.3K taare, MIT): 43 indicator, shudh
  pandas/numpy, padhna aasan, binary nahi chahiye. Hamare
  3-4 indicator ke liye kaafi se zyada.
- **xgboosted/pandas-ta-classic** (MIT, community fork): asal
  pandas-ta repo GitHub se gayab hai — purana naam/fork bina
  jaanch kabhi nahi, fork bhi lagane se pehle dobara jaancho.
- **Bitvested/ta.py** (MIT): 151 indicator, zero dependency,
  shudh Python. Naya hai — tareeka padho, bharosa test ke baad.
- **GAIINAPP/TrendLib** (Apache-2.0): 325 indicator/pattern,
  63 chart pattern samet, Rust core. Oct 2026 ka naya repo —
  chart pattern ki soochi seekhne ke liye, install abhi nahi.
- **tempusoneps/ohlcpattern** (MIT): 40+ candlestick pattern.
  Chhota repo, pattern paribhasha padhne ke liye.
- **tradingview/lightweight-charts** (~18.4K, Apache-2.0):
  chart dikhane ka auzaar, signal nahi deta.
- Mana: Quotex/binary-option bot, autonomous live AI trader
  repo, "90% accuracy/guaranteed profit" signal repo, crypto/
  forex bot. Apna indicator hisaab chhota hai to khud likho —
  VWAP/EMA/RSI/ATR seedha code me aata hai, bhaari library
  tabhi jab asal zaroorat ho.

## Coverage sach
- Padh kar seekha hai (purani trading notes + GitHub jaanch
  24 Dec 2026), haath se har setup ka backtest baaki hai.
- Asal seekh paper journal se aayegi: kaun sa setup, kaun sa
  regime, kaun sa confluence score asal me jeetta hai — wahi
  number is skill ko aage sudharega.
