---
name: excel-data-work
description: 'Excel/Google Sheets data kaam — data cleaning, formula (Table, IF/SUMIFS, XLOOKUP), PivotTable, Power Query, dashboard, delivery jaanch, freelancing VA kaam ke liye. Use when client ki sheet saaf karni, formula/dashboard banana, duplicate/format theek karna ya Excel VA gig ki taiyaari ho. Do not use client ka asal data bahar/AI team ko bhejne, paid tool/course lene, ya bina jaanch ke aankda guarantee karne ke liye.'
---

# Excel Data Work Skill

## Sach pehle
- Excel VA kaam bikta hai, par shuru me rate kam aur bheed zyada hai.
  Dec 2026 jaanch (andaaza, guarantee nahi): Fiverr par data
  cleaning ausat ~$59, dashboard ~$112 fixed; shuruaati kaam
  $10-45, beech ka $45-85, Power Query/VBA wala $90+ (Fiverr
  guide, 2026). Upwork par naye Indian seller ki cleaning gig
  $20 (1,000 row) / $35 (5,000) / $65 (10,000 + Pivot) dikhi.
  India me ek file cleaning Rs500-3,000, dashboard
  Rs2,500-15,000, mahina MIS Rs4,000-20,000 (Naukri Mitra,
  Dec 2026). Anubhavi specialist $35-75/ganta maangte hain —
  ye ANKIT ka shuruaati rate NAHI hai.
- Hisab saaf: $500/mahina = jaise 10 gig x $50, ya 25 gante x
  $20. $1,000 = iska dugna, repeat client ke bina mushkil.
  Ye lakshya hai, vaada nahi. Padhai sabse upar, ye kaam
  2 gante/din ke andar jab tak exam na ho jaye.
- Client ka asal data kabhi bahar nahi: na AI team ko, na
  public GitHub par, na kisi free website par upload. Dost
  kaam taiyaar karta hai, ANKIT jaanch kar khud submit karta
  hai. Free tools only — paid course/tool kabhi nahi.
- Kaam-chalau kabhi nahi: har file ke saath jaanch ka saboot
  (row ginti, total milaap) do, warna client dobara nahi aayega.

## Kaam ki kismein (pehle chhota, phir bada)
1. Data cleaning: duplicate, khaali row, TRIM, date/number
   format, naam/number ek jaisa karna. Sabse pehla kaam.
2. Data entry + formatting: PDF/photo se sheet, header/filter,
   print taiyaar. Samay zyada, rate kam — sirf shuru me.
3. Formula kaam: IF/SUMIFS/XLOOKUP se hisaab, summary grid.
4. PivotTable report: mahina/region/product hisaab se total.
5. Dashboard: KPI card + chart + slicer, refresh hone wala.
6. Power Query automation: har hafte/mahine wahi gandi file
   aaye to ek baar pipeline, phir sirf Refresh.
7. Google Sheets kaam: shared tracker, QUERY/IMPORTRANGE.
   Client Excel chahta hai ya Sheets, pehle poochho — dono
   me formula chalta hai, par Power Query/VBA Sheets me nahi
   bachta aur QUERY/IMPORTRANGE Excel me nahi chalta.

## Runbook — har client kaam isi kram me
1. Brief pakka karo: file kahan hai, kitni row, kya natija
   chahiye, Excel ya Sheets, client ka version (purana Excel
   ho to XLOOKUP nahi chalega), deadline, revision kitne.
   Namuna (sample) dekhe bina keemat pakki mat karo.
2. Asal file ko haath mat lagao. Copy banao: `Raw` sheet me
   jaisa aaya waisa, kaam hamesha copy par. Asal bigda to
   client ka bharosa gaya.
3. Pehle jaanch (profile): row/column ginti, khaali cell,
   duplicate, date/number text me to nahi, ajeeb value.
   Ye ginti note karo — delivery par milaap isi se hoga.
4. Saaf karo (neeche wala kram), phir Table banao (Ctrl+T),
   naam do jaise `Sales`. Table se formula khud bharta hai,
   nayi row apne aap judti hai, Pivot sahi rehta hai.
5. Formula/Pivot/dashboard banao. Sheet alag rakho:
   `Raw` / `Data_Clean` / `Calc` / `Dashboard` / `ReadMe`.
   Data aur summary ek sheet par milana sabse badi galti hai.
6. Jaanch chalao (neeche checklist), total milaao.
7. ANKIT ko dikhao: kya kiya, kya jaancha, kya shak hai —
   plain bhasha me. ANKIT haan bole tabhi submit.
8. Delivery ke saath chhota note: kaun si sheet kya hai,
   Refresh kaise karein, kya badla (duplicate kitne hate).
   Client ko formula samajh aaye to repeat kaam milta hai.

## Formula kram (isi order me seekho/sikhao)
1. Table (Ctrl+T) + structured reference: `=SUM(Sales[Amount])`.
   Range haath se likhne se nayi row chhoot jati hai.
2. Saaf-safai formula: `TRIM` (faltu space), `CLEAN`,
   `PROPER/UPPER/LOWER`, `TEXTSPLIT`/`Text to Columns`,
   `VALUE` (text-number ko number), date ke liye
   Text to Columns me DMY (Indian export) chunna.
3. Shart wala hisaab: `IF`, `IFS`, `AND/OR`, `IFERROR`,
   `COUNTIFS`, `SUMIFS`, `AVERAGEIFS`. SUMIFS me sum-range
   PEHLE aata hai. Shart cell ki taraf ishara karo, formula
   ke andar number mat ghusedo — tabhi ek formula poori
   summary grid par copy hota hai. 7 IF ghusedne se achha
   chhoti lookup table + XLOOKUP.
4. Lookup: naya kaam `XLOOKUP` se —
   `=XLOOKUP(A2, Products[Code], Products[Category], "Nahi mila")`.
   Exact match default hai, baayein bhi dekhta hai, column
   judne par tootta nahi, na-mile par kya dikhana hai wo
   chautha hissa batata hai. Excel 2021/365 ya Sheets chahiye.
5. VLOOKUP trap: `FALSE` chhoota to approximate match —
   chup-chaap galat jawab. Column number haath se likha hai,
   beech me column juda to galat column uthayega. Baayein
   nahi dekh sakta. Purani file padhni hai to seekho, naya
   kaam isse mat banao. Client ka Excel purana ho to
   `INDEX+MATCH` surakshit raasta hai.
6. PivotTable: Table chuno -> Insert -> PivotTable. Row me
   mahina/region, Values me Sum of Amount, slicer lagao.
   Data badle to Refresh — Pivot khud nahi badalta, ye
   client ko likh kar do. Calculated field se pehle jaancho
   ki hisaab sahi jagah lag raha hai.
7. Power Query (Data -> Get Data): har baar wahi gandi file
   aaye tab. Kadam record ho jate hain, Refresh par dobara
   chalte hain: trim, type badalna, duplicate hatana,
   unpivot (12 mahine ke column -> lambi table), merge
   (join), append (file jodna), folder ki saari file ek saath.
   Applied Steps hi audit trail hai. Ek baar ka kaam ho to
   Power Query zyada hai — seedha formula kaafi hai.
8. Dashboard: KPI upar-baayein, 3-5 chart se zyada nahi,
   slicer ek hi jagah, rang kam. Chart Pivot/Table se juda
   ho taaki Refresh par badle. Sundarta se pehle sahi aankda.
9. Google Sheets alag: `QUERY` (SQL jaisa filter+total),
   `IMPORTRANGE` (doosri file se data), `ARRAYFORMULA`.
   Ye Excel me nahi chalte — delivery format pehle pakka karo.
10. `OFFSET`/`INDIRECT` se bacho: volatile hain, har badlaav
    par poori file dobara gin-ti hai, file dheemi padti hai.

## Data cleaning jaanch (har file par)
- Duplicate: pehle pehchan pakki karo — duplicate matlab
  kya? Sirf email, ya naam+phone, ya poori row? Client se
  poochho, andaze se row mat hatao. Hatane se pehle ginti
  note karo, hataye hue alag sheet me rakho jab shak ho.
- Space/case: `TRIM` ke baad bhi na-mile lookup matlab
  chhupa character ya number-text ka jhagda hai. Dono taraf
  ek jaisa karo (dono text ya dono number).
- Date: 03/04 matlab 3 April ya March 4? Source desh
  poochho. Ek format rakho, behtar YYYY-MM-DD.
- Number text me: jod nahi lagega, Pivot me Count aayega
  Sum ki jagah — yahi sabse aam chhupa nukshan hai.
- Khaali cell: bharna hai, hatana hai ya flag karna hai —
  teeno alag natija dete hain, client se pakka karo.
- Merged cell/header ki do line: pehle kholo, ek header
  row banao, warna Table/Pivot bigdega.

## Delivery jaanch (bhejne se pehle, har baar)
1. Row ginti: Raw kitni, Clean kitni, fark kyun (duplicate/
   khaali) — likha hua hisaab.
2. Total milaap: Raw ka kul jod = Clean ka kul jod (hate
   hue duplicate ghata kar). Na mile to kaam adhura hai.
3. Error khojo: `#N/A`, `#VALUE!`, `#REF!`, `#NAME?` —
   ek bhi dikhe to ya theek karo ya ReadMe me kyun likho.
4. 5 row haath se jaancho: formula khol kar dekho sahi
   cell ki taraf hai, khaaskar pehli/aakhiri row.
5. Refresh test: ek nakli row jodo, Refresh karo, Pivot/
   dashboard badla? Phir nakli row hata kar dobara Refresh.
6. Print/PDF dekho: page kata to nahi, header har page par.
7. File naam saaf: `Client_Sales_Clean_2026-12.xlsx`,
   `final_final2` kabhi nahi. Password-locked formula/VBA
   kabhi mat do — client baad me badal nahi payega.
8. ANKIT ki jaanch ke bina submit nahi. Dost ne banaya,
   ANKIT ne dekha — yehi kram hamesha.

## Aam galtiyan (client yahi pakadta hai)
- VLOOKUP me FALSE bhoolna; SUMIFS me range ulta likhna.
- Asal file par hi kaam karke asal bigaad dena.
- Pivot Refresh na karna, purana aankda bhej dena.
- Duplicate andaze se hatana, asal customer uda dena.
- Formula me number ghusedna (tax/rate badla to sab galat).
- XLOOKUP purane Excel wale client ko bhej dena (#NAME?).
- Sheets ki QUERY wali file Excel maangne wale ko dena.
- Dashboard sundar, par total Raw se nahi milta.
- Keemat namuna dekhe bina pakki karna, phir 50,000 row
  nikal aana. Row ke hisaab se tier rakho (1k/5k/10k).

## Keemat aur gig (andaaza label ke saath)
- Tier banao: Starter (1,000 row tak cleaning), Standard
  (5,000 + format), Advanced (10,000 + Pivot/dashboard).
  Extra row/revision ka daam pehle likho.
- Shuru me chhota kaam, saaf samvaad, samay par delivery —
  review hi agli gig lata hai. Jhootha review/daava kabhi nahi.
- Naya platform account se pehle referral check, ANKIT se
  poochho kiska use karein (khaas Alok ka). Bina check nahi.
- Payout/KYC ANKIT khud bharega; password/OTP chat me nahi.

## Mana list
- Client ka asal data AI team/public jagah/website par upload.
- Paid course/tool/subscription bina ANKIT ki saaf haan ke.
- Bina jaanch install, bina license code copy, API key maangna.
- Aankde ki guarantee, jhootha review, expert ka jhootha daava.
- ANKIT ke naam par test/assessment dena; uske account me
  Dost ka khud submit karna bina poochhe.
- Password-locked file, chhupa macro, bahar data bhejne wala code.

## GitHub repository (seekhne ke liye, Dec 2026 jaanch)
Kuch install nahi kiya gaya; sirf padhna hai. Bina license
copy mana, chahe taare kitne bhi hon.
- pandas-dev/pandas (~50.9K taare, BSD-3-Clause, push
  Dec 2026, release 3.1.2 Nov 2026): badi CSV/Excel safai
  code se karni ho to yehi raasta. Khatra: Python seekhna
  padega, client ko code nahi formula chahiye hota hai —
  peeche ka kaam tez karne ke liye, delivery Excel hi rahegi.
- OpenRefine/OpenRefine (~12.3K taare, BSD-3-Clause, push
  Dec 2026, release 3.10.1 Mar 2026): gande naam/duplicate
  cluster karke saaf karna, apne computer par chalta hai
  (data bahar nahi jata). Khatra: Java chahiye, badi file
  par memory; seekhne me samay. Client data ke liye surakshit
  kyunki local hai, par pehle nakli data par seekho.
- wireservice/csvkit (~6.4K taare, MIT, push Nov 2026):
  CSV ko command-line se kaatna-jodna-jaanchna. Khatra:
  command-line aadat chahiye, Excel client ke liye seedha
  kaam ka nahi; Dost ke peeche ke jaanch kaam ke liye.
- openpyxl (MIT, aakhiri release 3.1.5 Jun 2024, GitHub par
  nahi — Heptapod par hai): Python se .xlsx padhna-likhna,
  pandas isi se Excel kholta hai. Khatra: 2024 se naya
  release nahi, dheema pad gaya hai — purana kaam chalega,
  nayi ummeed mat rakho. Taare ginna yahan lagu nahi.
- Seekhne ka kram: pehle Excel formula/Pivot/Power Query
  pakka, phir zarurat pade to pandas/OpenRefine. Tool
  seekhna kaam nahi hai, client ka natija kaam hai.
