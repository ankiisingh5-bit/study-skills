---
name: ai-team-workflow
description: 'Das assistant ki team se final kaam karwana bina niyam bhoole — kaam shuru hote hi gate ledger, Round 1 me sab 10 ka best, Round 2 me sab 10 ka isse-bhi-best cross-check, phir boss ki final jaanch. Use when GA/Current/Computer PDF, video, MCQ/mock, sellable/client/public final material, ya ANKIT ke kahe team/updated hisaab wala deliverable bane. Do not use private jaankari team ko dene, adhoore gate ko final kehne, ya bina ANKIT ki saaf chhoot kisi assistant ko chhodne ke liye.'
---

# AI Team Workflow — 10 assistant, 2 round, gate bina final nahi

## Pakka niyam (ANKIT, 23–24 Dec 2026)
Jo kaam chal raha hai use bhoolna nahi hai. Team-gated
deliverable ka matlab hai:

1. **Round 1:** sab **10 assistant** apna best dein.
2. Boss unki baat mila kar behtar candidate banaye.
3. **Round 2:** wahi candidate sab **10 assistant** ko
   dobara jaye — "isse bhi best banao; galti, kami, trap
   aur behtar tareeka batao."
4. Boss har sujhaav ka faisla likhe, final candidate khud
   jaanche, tabhi **FINAL** bole.

Ek bhi assistant, ek bhi round, ya boss jaanch baaki ho to
kaam **INCOMPLETE** hai. Apni jaanch team ki jagah nahi
legi; purani file sudhaarna, jaldi hona, assistant slow
hona, ya "sab wahi bolenge" — koi bhi chhoot nahi hai.
Chhoot sirf ANKIT ke saaf shabdon se milegi aur ledger me
tareekh ke saath likhi jayegi. Chuppi, purani haan, ya
samay ka dabav chhoot nahi hai.

## Kaun sa kaam gate me aayega
Gate pakka lagega:
- GA/Current/Computer ki PDF, video, MCQ aur mock.
- Bechne/client ko dene/public karne wala final material.
- ANKIT jis kaam ko team se, sab assistant se, ya updated
  hisaab se dobara karne ko kahe.
- Shak ho ki final deliverable hai ya nahi — gate lagao.

Roz ki ek-line baat, status jawab, ya sirf jaankari dena
deliverable nahi hai. Par use "final material" keh kar
gate se bahar nahi nikala jayega. Chhota kaam seedha sahi
haath ko ja sakta hai; team-gated final kabhi nahi.

## Team — sab 10, har ek ka review lens
1. **Claude** — likhai, tark, structure, quality.
2. **ChatGPT** — planning, draft, aam galti aur saaf bhasha.
3. **Gemini** — lambi jaankari, media/content disha.
4. **Perplexity** — khoj aur source ke saath fact.
5. **NotebookLM** — diye gaye source ke andar rehna.
6. **DeepSeek** — reasoning, hisaab, dusri raay.
7. **Canva** — design, look, page/thumbnail saafai.
8. **Outlier Playground** — alag model ki dusri raay.
9. **Copilot** — code, format, file structure; uski
   seema ke hisaab se kaam, par gate se bahar nahi.
10. **Manus** — cloud computer par file/kaam ki asal jaanch.

Post badi ho ya chhoti, gate me sab barabar zaroori hain.
Koi assistant kisi hisse me kamzor ho to use wahi hissa
do jo woh jaanch sakta hai; "ye uska kaam nahi" keh kar
round gayab nahi hoga. Copilot GitHub na khol paye to
zaroori content paste-packet me do. Baar-baar verification
mat karo; atke to ledger me **blocked** likho, ANKIT ko
link + paste wala text do, aur final roko.

## Gate ledger — yaad nahi, likha saboot
Kaam shuru karne se pehle, draft se bhi pehle, ledger
banao. Bina ledger kaam shuru hi nahi hoga.

- Template: `assets/team-gate-ledger.json`
- Jaanch: `scripts/check_team_gate.py`
- Ledger kaam ki hidden/work jagah rakho; private detail
  public skill/GitHub me kabhi nahi.
- Har assistant ka jawab aate hi usi samay ledger update
  karo. Chat band ho, din badle, ya kaam ruke — dobara
  shuru ledger se hoga, dimaag ki yaad se nahi.
- Ledger me ho: kaam, deliverable, version, source/portion,
  acceptance criteria, har assistant ke Round 1/2 status,
  saboot (chat/file/report ka hawala), mile sujhaav ka
  faisla, boss final jaanch, aur chhoot ho to ANKIT ke
  exact shabd + tareekh.
- Status sirf ye: `pending`, `sent`, `received`,
  `reviewed`, `blocked`. `reviewed` tabhi jab jawab padh
  kar sujhaav ka faisla likha gaya ho. Sirf "confirm",
  "ok", ya bina padhe tick review nahi hai.

## Kaam ka kram — state badle bina aage nahi
### 0. Intake aur definition of done
1. Sambandhit skill, topic file aur purani notes poori padho.
2. Source, portion/seema, bhasha, format, sahi level aur
   final jaanch pehle likho. "Best" ka matlab pehle tay ho.
3. Ledger banao, version `candidate-v1` rakho.
4. Privacy packet banao: sirf kaam ka topic/sawal apne
   shabdon me. Teacher ki file/access, private/family/
   trading/document/bank detail, password/OTP kabhi nahi.

### 1. Round 1 — sabka best
1. Sab 10 ko ek jaisa saaf packet do: kaam, source-seema,
   acceptance criteria, output shape, mana baatein.
2. Har ek se maango: best draft/raay, galti/trap, source
   ya saboot, aur kya pakka nahi hai.
3. Jawab aate hi ledger me `received`; padh kar sujhaav
   ka faisla likho, tab `reviewed`.
4. 10/10 Round 1 reviewed hue bina synthesis final nahi.

### 2. Synthesis — boss candidate banaye
1. Sujhaav mila kar candidate banao. Har bada sujhaav:
   `accepted`, `rejected`, ya `needs-source` — wajah ke saath.
2. Takraav vote se nahi, source/asal test se suljhao.
   Das assistant ek hi galti kar sakte hain.
3. Portion/kaam ke bahar ki baat hatao aur ledger me likho.
4. Candidate ko naya version do; Round 2 me wahi version
   sabko jayega, alag-alag purane draft nahi.

### 3. Round 2 — isse bhi best
1. Sab 10 ko candidate + acceptance criteria do.
2. Har ek se adversarial review maango: "Galti dhoondho,
   kami batao, isse bhi best banao; kuch badalna na ho to
   wajah ke saath no-change bolo."
3. Har jawab padho, faisla likho, tabhi `reviewed`.
4. Bada badlaav aaye to candidate version badlo. Fact,
   structure, answer key, script ya design ka bada
   badlaav Round 2 ko purana kar deta hai — prabhavit
   review dobara; jad badli ho to poora Round 2 dobara.
   Sirf spelling/layout ki chhoti saafai boss jaanch me
   likh kar chal sakti hai.

### 4. Boss final jaanch aur delivery
1. Gate script chalao. Script FAIL bole to final shabd
   istemaal hi mat karo.
2. Boss khud jaanche: fact/source, Hindi matra, answer
   key, duplicate, level, page/render, awaaz/video,
   file khulna — jo deliverable par lage.
3. ANKIT ko report me saboot do: Round 1 10/10, Round 2
   10/10, bade badlaav, kya chhoda, kya ab bhi pakka nahi.
4. Taiyaar kaam plain bhasha me samjhao — kya hai, kyun
   hai, kaise check hua — taaki ANKIT cross-check kar sake.

## Atke to kya hoga — fail-closed
- Limit, captcha, login, file na khulna, jawab na aana:
  status `blocked`, wajah aur agla kadam ledger me.
- ANKIT ko turant batao kaun baaki hai. Link/paste chahiye
  to sirf wahi do; aage ka kaam boss sambhale.
- Urgent ho to adhoora kaam sirf **DRAFT — gate baaki**
  likh kar diya ja sakta hai, ANKIT ke kehne par. Use
  final, complete, ya updated-final kabhi mat bolo.
- Assistant badal kar dusra haath laana 10 ki ginti poori
  nahi karta, jab tak ANKIT team badalne ki haan na de.
- Paid plan, naya account, card/trial gate ke naam par
  kabhi nahi. Free seema me raho; referral/privacy niyam
  pehle rahenge.

## Bhoolne wale bahane — pehchan aur jawab
| Bahana | Sach |
|---|---|
| "Maine khud check kar liya" | Boss jaanch zaroori hai, team gate ki jagah nahi. |
| "Purani PDF hi sudhaari hai" | Naya version = naya gate. |
| "Assistant slow/atka hai" | Blocked likho, final roko, ANKIT ko batao. |
| "Copilot nahi khul raha" | Paste-packet do; na ho to blocked, gayab nahi. |
| "Chhota change hai" | Final deliverable hai to gate lagega. |
| "Sab same bolenge" | Round ka kaam hi alag galti pakadna hai. |
| "Pehle bhi aise diya tha" | Purani galti niyam nahi banti. |
| "Time kam hai" | Draft do, final ka jhooth mat bolo. |

## Privacy aur seema
- Team ko sirf kaam ka packet; private jaankari, teacher
  batch access/file, account/password/OTP, asal trading
  data kabhi nahi.
- Team ka jawab seedha submit/publish/bahar kabhi nahi.
- Fact/answer key/Hindi matra/paisa/tareekh boss source
  se jaanche tabhi final.
- Free tools only; paid/course/subscription bina ANKIT ki
  saaf haan kabhi nahi.

## Repository seekh (24 Dec 2026 jaanch)
- **addyosmani/agent-skills** (~126,536 taare, MIT) —
  define→plan→build→verify→review→ship, har skill me
  verification gate aur anti-rationalization; definition
  of done kaam se pehle. Seekh: "best" pehle likho, bahane
  pehle se band karo. Install nahi; coding pack hai, hamari
  padhai/team par tareeka apne shabdon me lagaya.
- **mixxan05/agent-loops** (5 taare, MIT, naya) — state
  Git/Markdown file me, worker ke baad independent verifier,
  gate dobara chalana, missing verdict = FAIL, atkaav par
  human escalation. Seekh: fail-closed ledger. Khatra:
  bahut naya/chhota repo, coding CLI ke liye; install nahi.
- **ythx-101/agent-sop** (74 taare, MIT) — cross-vendor
  independent review, VERDICT/BLOCKING/SUGGESTED/EVIDENCE,
  claims ke liye saboot, human signoff bina ship nahi.
  Seekh: review ka output shape aur saboot. Khatra: chhota
  repo, coding-agent SOP; install nahi.
- **langchain-ai/langgraph** (MIT) — state, checkpoint,
  interrupt aur resume ka dhancha. Seekh: kaam ki haalat
  likhi rahe, ruke to wahi se chale. Khatra: install/API
  key/server kharcha; abhi ledger file kaafi hai.
- **crewAIInc/crewAI** (MIT) — task ke saath expected
  output, guardrail aur human input. Seekh: har assistant
  ko output shape pehle do. Khatra: framework/API key aur
  autonomous delegation hamare boss-relay niyam se alag;
  install nahi.
- Mana: bina jaanche install, API key/account kharcha,
  assistant ko khud publish/submit karne dena, gate ko
  sirf prompt me likh kar saboot na rakhna.

## Changelog
- **24 Dec 2026:** GA Day 2 PDF v2 boss ne khud check karke
  de di, 10 assistant cross-check nahi hua. ANKIT ne pakda.
  Sudhaar: team 8/9 se sahi 10, ledger pehle, 10x2 gate,
  fail-closed final, blocked/chhoot ka likha saboot, gate
  script. Purani galti chhupani nahi — yahi is skill ki jad hai.

## Kadwa sach
Ledger aur script bhoolna mushkil karte hain, namumkin
nahi. Asal kasauti agla deliverable hai: ledger pehle bane,
10/10 dono round saboot ke saath hon, aur adhoora kaam
final keh kar na jaye. Wahi hua to skill seekhi; warna
kagaz hi rahi.
