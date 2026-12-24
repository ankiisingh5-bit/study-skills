---
name: browser-verification
description: 'Cloudflare/human verification ("Verify you are human", "Just a moment") se sahi tareeke se nipatna taaki ANKIT ko baar-baar verify na karna pade — ek hi signed-in browser session, dheere insaan jaisa kaam, clearance cookie bacha kar rakhna, challenge aaye to ek baar shaanti se pass, loop ho to wajah jaanch. Use when browser kaam me Cloudflare/Turnstile/human check aaye, baar-baar verification maange, ya site challenge loop me phase. Do not use captcha-solver service, stealth/fingerprint chhupana, proxy badal-badal kar, cookie dusri machine par le jaakar, ya site ke niyam tod kar verification bypass karne ke liye.'
---

# Browser Verification — human check se sahi nipatna

## Kadwa sach pehle
- **100% guarantee koi nahi de sakta.** Cloudflare ke official
  docs saaf kehte hain: browser automation framework (Selenium,
  Puppeteer, Playwright, Cypress) production challenge solve
  karne ke liye supported nahi hain. Isliye kabhi-kabhi check
  aayega hi. Skill ka kaam check ko **kam se kam** karna hai,
  khatm karne ka jhootha vaada nahi.
- Check ladne ki cheez nahi hai. Baar-baar click/refresh/retry
  karne se risk score aur bigadta hai aur check aur zyada
  aata hai. Jeet shaanti aur ek-jaise session se milti hai.
- ANKIT ka Google account browser me signed-in rahega, kabhi
  sign out nahi. Signed-in session hi sabse badi pehchan hai —
  wahi check kam karta hai.

## Check kyun aata hai (samjho, phir ilaaj)
Cloudflare pehle chup-chaap JavaScript jaanch chalata hai
(proof-of-work, browser ki khaasiyat, vyavhaar ke sanket).
Sab theek lage to bina kuch dikhaye pass. Sanket ajeeb lage
to checkbox ("Verify you are human") dikhata hai.
- **Turnstile ke 3 mode:** Managed (risk par checkbox),
  Non-Interactive (sirf spinner), Invisible (kuch nahi dikhta).
  Checkbox sirf Managed me aata hai.
- **Pass hone par `cf_clearance` cookie milti hai** — ye
  "pass ki raseed" hai. Jab tak ye valid hai, wahi site dobara
  check nahi maangti. Samay site tay karti hai (Challenge
  Passage setting, aam taur par ~30 minute).
- Cookie **usi visitor/device se bandhi** hoti hai. Browser,
  profile, network/IP ya pehchan badli to raseed bekaar —
  check phir aayega. Isi liye ek session, ek browser, ek
  network pakka niyam hai.
- Session ka vyavhaar ajeeb lage (bahut tez, bahut saare
  page, baar-baar retry) to clearance ghata/di ja sakti hai
  aur check beech me phir aa sakta hai.

## Pakka tareeka (har browser kaam me)
1. **Ek hi browser, ek hi profile, signed-in.** Google
   signed-in rakho, cookies/site data saaf mat karo, incognito
   me kaam mat karo (wahan raseed bachi nahi rehti). Naya
   browser/profile kholna matlab nayi pehchan, naya check.
2. **Pehle Google se kholo.** Site par seedha ghusne ke bajaye
   Google signed-in session se search karke site kholo — ANKIT
   ka apna tareeka, pehchan pehle se bani rehti hai.
3. **Dheere, insaan ki raftaar.** Page khulne do, padho, phir
   agla kadam. Ek saath bahut tab/page mat kholo, ek kaam
   khatm karke dusra. Tez machine-jaisa vyavhaar hi check
   bulata hai.
4. **JavaScript aur cookies hamesha on.** Ye band hue to
   check kabhi pass hi nahi hoga — loop pakka hai.
5. **Extension ka dhyaan.** Ad-blocker/privacy extension
   Cloudflare ki script rok sakta hai aur loop bana sakta
   hai. Check phase to pehle extension band karke jaancho.
6. **Network ek rakho.** VPN/proxy on-off ya Wi-Fi/mobile
   baar-baar badalna pehchan todta hai. Jo network hai usi
   par kaam pura karo.
7. **Browser updated rakho.** Purana/unsupported browser
   check ka aam kaaran hai.

## Check aa jaye to (shaanti wala kram)
1. **Ruko, ghadi bhar intezaar karo.** Aadhe check bina click
   ke khud pass ho jaate hain. Turant refresh mat maaro —
   har refresh jaanch naye sire se shuru karta hai.
2. Checkbox dikhe to **ek baar** shaanti se click karo, phir
   pass hone ka intezaar. Baar-baar click karna risk badhata
   hai.
3. Pass ho jaye to **usi tab/session me kaam aage badhao.**
   Tab band karke naya kholna raseed ka fayda khatm karta hai.
4. Ek baar fail ho to page ek baar reload karke phir ek
   koshish. **Do-teen koshish se zyada kabhi nahi** — uske
   baad rukna hi sahi ilaaj hai, ladna nahi.
5. Phir bhi atke to ANKIT ko batao: kaun si site, kya dikha,
   kitni koshish hui. Uska ek click uske apne browser me
   aksar turant pass kar deta hai (Copilot 24 Dec 2026 yahi
   hua tha). Paste karne wala text ho to sirf utna bhejo
   jitna paste karna hai, extra line nahi.
6. Kaam wahi se aage badhao jahan atka tha — shuru se dobara
   karke check dobara mat bulao.

## Loop ho jaye to wajah jaancho (kram se)
Cloudflare ke official kaaran: network dikkat, browser
setting/extension script rokna, unsupported browser,
JavaScript band, galat pehchan (detection error).
1. JavaScript + cookies on hain?
2. Extension (ad-blocker/privacy) band karke dekho.
3. Browser updated hai? Dusra browser/device par wahi site
   khulti hai? (ANKIT ke phone par khul jaye to dikkat
   browser/session ki hai, site ki nahi.)
4. Network sthir hai? VPN/proxy band karke ek baar dekho.
5. Session badla to nahi — naya profile, cookies saaf,
   sign-out to nahi hua?
6. Sab theek phir bhi loop: ye site ki setting hai. Site
   maalik hi check hata sakta hai, Cloudflare bhi nahi.
   Error code/Ray ID note karke ANKIT ko report karo, wahi
   saboot hai.

## Mana list (pakki, kabhi nahi)
- Captcha-solver service/API (2captcha, solvecaptcha type) —
  paisa bhi, niyam ke khilaf bhi, account khatra bhi.
- Stealth plugin, fingerprint/User-Agent chhupana-badalna,
  "undetected" browser — pehchan chhupana hi galat raasta hai.
- Proxy/VPN badal-badal kar, residential proxy kharid kar.
- `cf_clearance` cookie copy karke dusri machine/browser/
  program me chalana — bandhi hui raseed hai, chalegi bhi
  nahi, koshish hi shak paida karti hai.
- Baar-baar retry/refresh ka hamla — check aur pakka hoga.
- Site ke niyam todna, rate limit ke paar jaana. Official
  API/raasta ho to wahi pehla raasta hai.

## GitHub repository jaanch (24 Dec 2026)
Seekh ke liye jaanche, kuch install nahi kiya:
1. **cloudflare/skills** — ~3,768 taare, Apache-2.0, Dec 2026
   update. Cloudflare ka apna official skill pack; isme
   `turnstile-spin` hai — Turnstile lagana/sudharna sikhata
   hai (site banane wale ke liye). Hamare liye seekh: check
   kaise kaam karta hai ye official shabdon me. Install
   bina jaanch+haan nahi (script chalte hain, token maangta
   hai — hamare kaam ka nahi).
2. **microsoft/playwright** — ~102,700 taare, Apache-2.0,
   Dec 2026 update. Browser chalane ka sabse bada official
   framework; session/profile bacha kar rakhne ka tareeka
   yahin se samajh aata hai. Seema: Cloudflare khud kehta hai
   automation framework production challenge ke liye
   supported nahi — tool badalne se check gayab nahi hoga.
3. **puppeteer/puppeteer** — ~96,000 taare, Apache-2.0,
   Dec 2026 update. Chrome chalane ki official library.
   Wahi seema jo Playwright ki hai.
4. **browser-use/browser-use** — ~124,200 taare, MIT, Dec 2026
   update. AI agent browser chalata hai; profile/login bacha
   kar rakhne ka vichaar kaam ka. Khatra: cloud wala hissa
   paid hai aur "stealth/CAPTCHA solving/residential proxy"
   bechta hai — woh hissa hamare liye mana hai, lena nahi.
   Telemetry default on hai. Install haan bina nahi.
5. **cloudflare/turnstile-demo-workers** — Cloudflare ka
   official demo, license saaf nahi dikha — sirf padhna,
   code uthana nahi.
6. **Mana list:** solvercaptcha/cloudflare-demo aur
   "cloudflare-bypass" naam wale repo — bypass bechne wale,
   kholna bhi nahi. ZeroCaptcha ki awesome list MIT hai par
   solver company ki hai, bharosa official docs par hi.

## Report ka tareeka
Check aaye to ANKIT ko Roman Hinglish me seedha batao:
kaun si site, check pass hua ya atka, kitni koshish hui,
aage kya. "Ho jayega pakka" kabhi nahi — sach ye hai ki
sahi tareeke se check kam aayega, kabhi-kabhi phir bhi
aayega, aur tab ANKIT ka ek click kaam karega.

## Baaki sach
Padh kar seekha hai (Cloudflare official docs + repository
jaanch), haath se har site par test nahi. Asal test roz ke
browser kaam me hoga: check kitni baar aaya, kahan atka,
wajah kya thi — ye note me likhte jao, tareeka wahi se
pakka hoga.
