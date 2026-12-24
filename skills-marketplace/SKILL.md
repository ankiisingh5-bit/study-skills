---
name: skills-marketplace
description: 'AI agent skills (SKILL.md) ko bundle bana kar marketplace par bechna — keemat, listing, payout, copy se bachaav. Use when skill bechne, bundle banane, Agensi/Gumroad/PromptBase listing ya copy complaint ka kaam ho. Do not use teacher ka material, private jaankari ya guarantee wala daava bechne ke liye.'
---

# Skills Marketplace Skill

## Sach pehle
Skill matlab kaam ka tareeka (method), content nahi. Teacher ka
material, kisi aur ka file/video, private jaankari kabhi nahi bikegi.
Bikri ki guarantee kabhi nahi — marketplace par 47,500+ skills pehle
se hain (Agensi, Dec 2026), bheed bahut hai. Pehchan milna pehla
kadam hai, paisa baad ka.

## Skill taiyaar karna (spec)
1. Folder ka naam = frontmatter `name` (chhote akshar, hyphen).
2. `description` hi trigger hai: kya karti hai + kab use karein +
   kab nahi. 1,024 akshar ke andar, saaf keyword ke saath.
3. Body 500 line se kam. Lambi baat `references/` me, taiyaar
   template `assets/` me, chalne wala code `scripts/` me.
4. "Kyun" samjhao, sirf "MUST" mat thopo. Ek kaam = ek skill.
5. Bhejne se pehle 3 asal case par chala kar dekho; galti sudhaaro.
6. Security: script me koi chhupa command, bahar data bhejna,
   API key maangna bilkul nahi — marketplace scan (Agensi 8-point
   scan + AI review, 24-48 ghante) me atke ga aur bharosa jayega.
   Validator se jaanch sakte ho (skillland-io/skill-validator,
   MIT — pehle code padho, bina jaanch install nahi).

## Bundle banana
- Ek hi kaam ke aas-paas ki 4-6 skills = ek bundle. Pehla bundle:
  exam-pdf + exam-mock + study-video + hindi-typing +
  ai-team-workflow ("Indian Exam Prep Skill Pack").
- Free GitHub version: sirf SKILL.md (namuna). Paid bundle:
  SKILL.md + template + example output + update. Warna kharidne
  wala poochhega paisa kyun diya.
- Trading, Outlier, freelancing-platform skills abhi mat becho —
  niyam badalte hain, paisa-khatra aur galat salah ka jhanjhat hai.
- Har bundle me README: kiske liye hai, kiske liye nahi, andar
  kya-kya hai (ginti ke saath), kaise install karein, update
  kab tak milega, licence kya hai.

## Keemat (Dec 2026 jaanch, andaaza — guarantee nahi)
- Agensi guide: ek kaam ki skill $3-9 ($5 sweet spot), badi
  multi-file skill $12-25; creator guide $5-15 aam, $20-50 gehri
  maharat wali. Formal bundle pricing Agensi par abhi nahi hai —
  sambandhit skills description me cross-link karo.
- PromptBase par skills $3.99-19.99 (median ~$7.99); Gumroad par
  pack $39-49 tak dikhte hain kyunki wahan kharidne wala apni
  audience se aata hai.
- Hamara pehla bundle $19-29 andaaza rakho, Joeri ke jawab aur
  asal bikri dekh kar badlo. Keemat badalna baad me aasan hai.
- Hisab saaf rakho: Agensi 70% deta hai ($19 par $13.30, $29 par
  $20.30). Gumroad direct 10% + $0.50 + card fees, Discover se
  30%. PromptBase marketplace 20%, apne link se 0%.

## Marketplace chunna
- **Agensi**: listing free, 30% fee, kharidne wala agent connect
  karta hai, skill download nahi hoti (copy mushkil), licence
  trace hota hai. Payout Stripe Connect ya Zoneless USDC
  (14 din baad), minimum $3.50. India me Stripe seedha mushkil
  hai — Zoneless/USDC wala raasta likhit me pakka karo.
- **Gumroad**: apni audience ho to sasta padta hai, merchant of
  record tax sambhalta hai; India payout par uljhan hai (naye
  seller ko PayPal hi mil sakta hai, $100 minimum) — pehle jaancho.
- **PromptBase**: ek SKILL.md bikta hai, bundle nahi; keemat
  kam rehti hai.
- **Lemon Squeezy band ho raha hai** (naye seller Nov 2026 se
  band, Mar 2027 me processing band) — naya account mat banao.
- Ek jagah shuru karo (Agensi), bikri dikhe to doosri jagah jodo.
  Non-exclusive hai to ek hi bundle kai jagah chal sakta hai.

## Listing likhna
1. Title: natija + kiske liye. Pehle 40 akshar me asal keyword.
   Kharidne wala jo search karega wahi shabd: kaam ka verb +
   cheez ka naam. "Pro/Ultimate/Powerful" khaali title nahi chalta.
2. Pehli line sabse keemti: task + file type + platform keyword
   pehle vaakya me. Bada daava nahi, jaanch sakne wali baat
   (ginti, format, samay).
3. Andar kya hai poori list ginti ke saath, asal example output
   ka namuna (before/after sabse majboot), install ke 3 kadam,
   kiske liye nahi hai — ye bhi saaf.
4. Tags muft search jagah hain: category, platform, file type,
   doosre naam (synonym) sab bharo.
5. Demo 30-60 second: input do, output banta dikhao.
6. Update kitne samay tak, refund/licence ki shart saaf.
   Version number aur naya feature dikhao — update bikri lata hai.
7. Jhoothi review, jhootha aankda, "guarantee" shabd kabhi nahi.
   Top listing par bhi review ginti chhoti hoti hai; pehle 1-2
   asal review hi bharosa banate hain.

## Doosron ko dekh kar seekha (Dec 2026)
- Agensi trending keemat zyadaatar $5-10 ($9.99 sabse aam);
  education/exam niche $3.99-13. Pehle ek skill $9.99 par rakh
  kar review lo, $19-29 bundle baad me — bundle upar ki keemat hai.
- $1-2 keemat gambhir nahi lagti, $8-12 behtar chalti hai;
  $30 se upar wajah chahiye (gehri maharat, update, dastavej).
- Free lite version funnel hai: muft namuna -> paid poora pack.
  Hamara free GitHub namuna wahi kaam karega.
- Hamara farak title ki pehli line me: Hindi+English dono,
  Indian exam pattern, PDF+mock+video teeno ek saath.
- Median skill $50/mahina se kam kamati hai; pehli listing
  seekh hai, aamdani ka vaada kabhi nahi.

## Account aur paisa
- Naya account se pehle referral check, ANKIT se poochho kiska
  use karein (khaas Alok ka). Bina check account nahi.
- Payout/KYC ANKIT khud bharega; password/OTP/bank detail chat
  me kabhi nahi, koi assistant nahi bharega.
- Tax: marketplace merchant of record ho to bahar ka tax wahi
  sambhalta hai; apni aamdani ka record rakho, saal ke aakhir me
  CA se poochho. USDC mile to bank me badalne ka raasta aur
  uska tax pehle samjho, andhere me mat lo.

## Copy se bachaav
- GitHub repo me LICENSE pakka: "Copyright Ankit Singh, dekhne/
  seekhne ke liye public, bina ijazat bechna/apne naam se baantna
  mana." Commit tareekh hi sabse bada saboot hai.
- Paid bundle ka asal hissa (template/example/update) public
  kabhi mat rakho. Naam/brand apna rakho, update dete raho —
  copy purana pad jata hai, asal aage rehta hai.
- Har hafte copy watch: GitHub/marketplace par skill ka naam aur
  khaas line search karo.
- Copy mile to: pehle saboot pakka karo (screenshot, link,
  tareekh), phir usi platform par copyright/DMCA complaint karo
  — asal repo link, copy wali file ke naam, licence ki shart jo
  tooti. GitHub par har fork alag naam se likhna padta hai.
  Idea copy hona aur shabd copy hona alag hai; shabd/method ki
  seedhi nakal par hi complaint pakki hoti hai.
- Complaint ke baad ANKIT ko batao kya kiya, kya hua.

## Mana list
- Teacher ka material, kisi ki file/video, private jaankari.
- Jhootha daava, jhoothi review, bikri ki guarantee.
- Bina referral check account, bina jaanch tool install.
- API key/password kisi repository ya marketplace ko dena.

## GitHub repository (seekhne ke liye, copy ke liye nahi)
- anthropics/skills (~211K taare, har skill ka Apache-2.0 alag):
  sahi dhancha aur skill-creator seekho, shabd copy mat karo.
- VoltAgent/claude-code-skills (~38K, MIT, taaza): bazaar me kya
  chal raha hai dekho.
- ComposioHQ/awesome-claude-skills (~82K, root LICENSE nahi,
  push purana): sirf dekhna, yahan se utha kar bechna mana.
- skillland-io/skill-validator (MIT, naya): bhejne se pehle lint,
  code padh kar version pin karke hi.
- aaron-he-zhu/aaron-marketing-skills (Apache-2.0): har
  marketplace/directory me list hone ka playbook; submission
  copy taiyaar rakho, auto-publish kabhi nahi.
- gmvdotdev/skills (MIT, naya): sample asset + evaluation
  contract ke saath skill ka dhancha seekho.
- Bina license wali skill kabhi copy nahi, chahe taare kitne bhi hon.
  Kisi ki listing ke shabd copy karna bhi mana — pattern seekho,
  apna likho.
