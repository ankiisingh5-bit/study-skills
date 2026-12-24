---
name: aeo-optimization
description: 'AEO/GEO — ChatGPT, Perplexity, Gemini aur Google AI jawab me kisi business ka naam aur citation laana: muft jaanch (khariddar wale sawal AI par), jawab-pehle page, keemat/FAQ table, ek pehchan har jagah + schema, AI crawler Allow, asal review/directory, mahina citation naap. Use when client ya apna business AI jawab me dikhana ho, AEO audit/report banana ho, ya ye service bechni ho. Do not use ranking/citation ki guarantee dene, nakli review/listing banane, ya llms.txt jaise gimmick ko pakka ilaaj batane ke liye.'
---

# AEO Optimization Skill — AI jawab me naam laana

## Sach pehle
SEO me Google par 10 link me upar aana hota hai. AEO
(Answer Engine Optimization) / GEO me ChatGPT, Perplexity,
Claude, Gemini aur Google AI Overview ke EK jawab me apne
business ka naam aur link citation aana hota hai. AI jawab
web se page padh kar banta hai: sawal search me badla,
page uthaye, saaf hisse quote hue. Jeet uski jiska page
aasani se mile, aasani se padha jaye, aasani se quote ho.
Koi formula public nahi hai — mauqa badhta hai, guarantee
kabhi nahi. "ChatGPT me number 1 pakka" wala vaada jhooth
hai, client ko kabhi mat becho.

## Kaam ka kram
1. **Muft jaanch pehle (saboot):** khariddar wale 10-20
   sawal ("mere paas best ___ kaun hai", keemat, samay,
   tulna) ChatGPT/Perplexity/Google par poochho. Naam
   aaya ya nahi, kaun aaya, kis page se citation aaya —
   table me likho. Yahi jaanch client ko dikhane ka sabse
   bada saboot hai, aur mahine baad tulna ka aadhaar.
2. **Neenv wahi purani SEO:** page Google/Bing me index
   ho, tez khule, asal text HTML me ho (sirf JavaScript
   ke peeche chhupa na ho). Google khud kehta hai AI
   Overview ke liye alag jaadu nahi — index + snippet
   layak page chahiye.
3. **Jawab-pehle likho:** har sawal wale heading ke neeche
   pehle 40-60 shabd me seedha jawab, phir detail. Keemat,
   samay, jagah jaise asal number likho; "best/cheapest"
   jaise khokhle shabd nahi. FAQ, keemat wali table aur
   tulna wali table sabse zyada quote hoti hai.
4. **Pehchan ek jaisi har jagah:** business ka naam, kaam,
   sheher ek hi line me website, Google Business Profile,
   directory aur social par. Schema (LocalBusiness /
   FAQPage JSON-LD) lagao taaki machine samjhe ye kaun hai.
5. **AI crawler roko mat:** robots.txt me OAI-SearchBot,
   PerplexityBot, Claude-SearchBot, Googlebot, Bingbot ko
   Allow. Block kiya to AI jawab me aa hi nahi sakte.
6. **Dusron ke munh se naam:** ek jaanch me AI jawab ke
   ~85% brand naam dusri websites (review, directory,
   tulna, samudaay) se aaye, apni site se sirf ~13%
   (Dec 2026 padha aankda, andaaza). Matlab asal review
   maango, sahi directory me listing, sthaniya press/
   community me asal upasthiti. Nakli review/listing
   kabhi nahi — pakda gaya to naam aur kaam dono gaye.
7. **Naapo, phir bolo:** mahine me ek baar wahi 10-20
   sawal dobara poochh kar citation table taaza karo,
   website par AI se aaye log gino. Bina naap ke daava
   nahi, report me purana-naya saath dikhao.

## Gimmick jo nahi lena
- llms.txt / AI-only rewrite ka pakka fayda saabit nahi.
- Ek jaise sau page banana nuksan kar sakta hai.
- Score wala tool 0-100 de to woh taiyaari ka score hai,
  citation ka saboot nahi — dono alag baat client ko
  saaf batao.

## Service kaise bechni hai (exam ke baad, padhai pehle)
- Graahak: chhota business (clinic, coaching, dukaan,
  service wala) jiske graahak AI se poochhne lage hain.
- Package: muft jaanch → ek-baar setup (Google Business
  Profile sahi, sawal-jawab+keemat page, schema,
  robots.txt, directory ek jaise naam se) → mahina report.
- Keemat andaaza hai, pakki nahi (Dec 2026): sthaniya
  chhote business setup ₹5,000-15,000, mahina dekh-bhaal
  ₹2,000-5,000 se shuruaat soch sakte hain; asal keemat
  pehle graahak ke kaam aur natije se tay hogi.
- Bechna natija hai, "AEO" shabd nahi — "AI se poochhne
  wale graahak ko tumhara naam dikhe".

## Repository jaanch (24 Dec 2026, kuch install nahi)
- **elmohq/elmo** — MIT, self-host. ChatGPT/Claude/
  Perplexity/Gemini/Google AI Overview me naam/citation/
  share-of-voice track karta hai. Licence free hai par
  chalana muft nahi: Docker + PostgreSQL + AI/scraper
  API key ka kharcha lagega; cloud $29/mahina se paid.
  Chhota naya project hai — naapne ka tareeka seekho,
  abhi lagao mat. API key/account bina haan ke nahi.
- **Advance-Labs/aeo-toolkit** — Apache-2.0 open core:
  audit engine (44 check — crawler access, schema,
  jawab-taiyaari), crawler, parser, Chrome extension
  khule hain; hosted platform aur MCP server proprietary
  hain (Oct 2026 private repo me gaye). Browser tool
  bina signup muft hai — pehli jaanch yahin se, bina
  install ke. Hosted hisse ko open source mat samjho.
- **Auriti-Labs/geo-optimizer-skill** — MIT, CLI/Python/
  MCP. Site ko 0-100 taiyaari score + sudhaar list deta
  hai; ye NAHI batata AI asal me kya kehta hai. Hosted
  GeoReady paid hai, CLI muft. Score ko citation saboot
  mat bano.
- Kram pakka: pehle bina install muft jaanch (browser
  tool + khud 10 sawal), phir namuna par score tool,
  elmo jaisa tracker tab jab client ka kharcha likhit
  manzoor ho. Licence istemaal se pehle dobara check —
  open-core project me hissa badal sakta hai.

## Pakki seema
- Guarantee kabhi nahi — mauqa badhta hai, bas.
- Nakli review, nakli listing, dusre ke naam par page
  kabhi nahi.
- Client ka data client ka; report me sirf usi ka
  business, pratiyogi naam sirf jaanch table tak.
- Paid tool/API key client ke kharche par sirf likhit
  haan se; apne paise se kabhi nahi.
- Padhai pehle — ye service exam ke baad ki hai, abhi
  sirf seekh aur namuna jaanch.

## Haath test baaki
Apni namuna dukaan/page par 10 sawal ki jaanch karke
table banana, ek page jawab-pehle likh kar schema
jaanchna. Asal client par test exam ke baad.
