---
name: director-mastery
description: Claude ko sabse achhe tareeke se use karna — Agent Skills format (SKILL.md frontmatter, progressive disclosure), official 19 skills, CLAUDE.md vs skill vs hook vs subagent vs MCP vs plugin ka faisla, claude.ai free plan par skill upload, GitHub skill repository jaanch (license/security), aur apni skills ko Claude ke liye taiyaar/jaanch karna. Jab Claude se kaam karwana ho, Claude ke liye skill banani/upload karni ho, ya koi Claude skill repository use karni ho tab use karo.
---

# Claude Mastery — Claude ke liye saari skills

ANKIT ka order (24 Dec 2026): Claude sabse achha AI mana jata hai, to
Claude ke liye jitni skills hain sab seekho, GitHub repository jaanch
kar jo kaam ki hai use karo. Ye skill usi seekh ka pakka roop hai.

Kadwa sach pehle: "sab skills" koi ek list nahi hai — hazaaron
community skills hain, zyada tar naam ki. Kaam ki cheez teen hai:
(1) official format aur official 19 skills, (2) sahi parat chunna
(CLAUDE.md/skill/hook/subagent/MCP), (3) apni 35 skills ko Claude
par chalane layak banana. Bheed ikatthi karna skill nahi hai.

## 1. Agent Skills format (official, agentskills.io)

- Skill = ek folder, andar `SKILL.md` pakka. Saath me `scripts/`
  (chalane wala code), `references/` (zarurat par padhne wala),
  `assets/` (template/file) — teeno optional.
- Frontmatter me do cheez pakki: `name` aur `description`.
  - `name`: max 64 akshar, sirf chhote akshar/ank/hyphen, folder ke
    naam se bilkul milta hua, `anthropic`/`claude` shabd mana hai.
  - `description`: max 1,024 akshar (open standard/API). Kya karti
    hai + kab use karni hai — yahi trigger hai, Claude isi se milaan
    karke skill chunta hai. Kuch report kehte hain claude.ai upload
    par 200 akshar ki sakhti hai — upload par verify karo, isliye
    description ka pehla hissa hi poora matlab de.
  - Optional: `license`, `compatibility`, `metadata`,
    `allowed-tools` (bina poochhe chal sakne wale tool).
- Progressive disclosure (teen parat, yahi asal jaadu hai):
  1. Metadata (name+description) hamesha load, ~100 token/skill.
  2. SKILL.md body sirf trigger hone par, 5,000 token se kam rakho.
  3. Scripts/references/assets sirf zarurat par; script ka sirf
     output context me aata hai, poora code nahi.
- Isiliye 35 skills ek saath rakhi ja sakti hain — kharcha sirf
  description ka hai. Par description bheed bhari/ulti-seedhi ho to
  galat skill trigger hogi; har description me "kab use karo" saaf.
- Body me wahi likho jo Claude pehle se nahi jaanta: hamare niyam,
  kram, jaanch, mana cheezein. Aam jaankari dobara likhna token
  barbaad hai. Body chhoti, reference alag file me.
- Format 16 Oct 2025 ko Anthropic ne nikala, 18 Dec 2025 ko open
  standard (agentskills.io) bana — ek hi skill Claude, Claude Code,
  API aur dusre agent tools me chal sakti hai. Hamari 35 skills
  isi format me hain, ye hamari taakat hai.

## 2. Official 19 skills (anthropics/skills)

Repo: github.com/anthropics/skills (~211K taare, Dec 2026 check).
19 skill + template + spec. Licence folder-wise hai, repo ke upar
ek licence nahi — har folder ka LICENSE.txt dekho (zyada tar
Apache-2.0; document skills par report alag-alag hain, Nov 2026 ke
baad Apache-2.0 ki khabar hai — use se pehle folder me verify).

- Document (4): docx, pdf, pptx, xlsx — Claude ke file banane ke
  peeche yahi hain. Hamare liye sabse kaam ke: pdf + xlsx.
- Banane wale (6): skill-creator (skill banana+eval+description
  tuning), mcp-builder, claude-api (bahut lambi file, >100K akshar —
  poori load mat karo), webapp-testing (Playwright), 
  web-artifacts-builder, frontend-design.
- Design/art (5): canvas-design, algorithmic-art, theme-factory,
  brand-guidelines (Anthropic ki apni brand — hamare kaam ki nahi),
  slack-gif-creator.
- Likhna/kaam (4): doc-coauthoring, internal-comms, academy-guide,
  discernment-nudge.
- Install (Claude Code me): `/plugin marketplace add anthropics/skills`
  phir `/plugin install document-skills@anthropic-agent-skills` ya
  `example-skills@anthropic-agent-skills`. claude.ai par example
  skills pehle se milti hain (plan ke hisaab se).
- Chetaavni: ye demonstration/education ke liye hain; document
  skills Claude ke sandbox ke tool (pandoc/LibreOffice/Poppler)
  maangti hain — apni machine par waisa setup na ho to atakengi.
  Copy karke apne naam se bechna licence ke khilaaf hai; seekh kar
  apni skill apne shabdon me banao (hamara purana niyam).

## 3. Sahi parat chuno (sabse badi seekh)

Sawal ek hai: trigger kaun dabata hai — hamesha, model, ya program?

| Parat | Kab | Kharcha | Galat kab |
|---|---|---|---|
| CLAUDE.md / standing instruction | har kaam ke chhote pakke niyam | har call par poora | lamba tareeka isme daala |
| Skill | kabhi-kabhi chahiye wala tareeka | sirf description, body use par | har baar pakka chalna chahiye |
| Hook | jo hamesha/ kabhi-na ho, program chalaye | ~0 | faisle me soch chahiye |
| Subagent | shor wala side-kaam, alag context | dusri call ka kharcha | chhota kaam, baar-baar baat chahiye |
| MCP | bahari system/tool tak pahunch | har tool ki paribhasha | sirf tareeka sikhana hai |
| Plugin | upar sab ka packet | — | ek skill ke liye bhaari |

- Skill model chhod sakta hai; hook nahi chhod sakta. Isiliye
  "kabhi nahi bhoolna" wala niyam (jaise 10-assistant gate) sirf
  skill me likhna kaafi nahi — ledger/script jaanch (gate checker)
  hi asal pakad hai. Ye hamari team-gate seekh se milta hai.
- Subagent tabhi bachaata hai jab main agent kaam dohraaye nahi;
  warna kharcha dugna. Hamara boss-relay tareeka sahi hai.
- Claude Code ke khaas: `disable-model-invocation: true` (sirf tum
  `/name` se chalao), `context: fork` (subagent me chalao),
  `$ARGUMENTS`, aur `` !`command` `` se shell output pehle jodna.
- Skill jagah: Claude Code me `~/.claude/skills/` (sab project) ya
  `.claude/skills/` (project ke saath). claude.ai par upload ZIP.

## 4. claude.ai free plan par hamari skills (asal raasta)

- Dec 2026 check: Skills Free plan par bhi hain (Help Center:
  Free/Pro/Max/Ultra/Team/Enterprise). Shart: Settings >
  Capabilities me "Code execution and file creation" ON ho, warna
  skill chalegi hi nahi aur wajah saaf dikhegi bhi nahi.
- Upload: Customize > Skills (naye layout me Plugins) > + >
  Create skill > Upload a skill > ZIP. ZIP me folder hona chahiye,
  loose file nahi; folder naam = skill naam; andar SKILL.md.
- Apni skill sirf apne account me private rehti hai (free par share
  nahi). Ye hamare liye achha hai — private kuch bahar nahi.
- Pehle upload karne layak (Claude Director hai, padhai/kaam ka
  bojh usi par): exam-pdf, exam-mock, prompt-engineering,
  teach-team-skills, ai-team-workflow. Ek-ek karke upload + fresh
  chat me trigger test; 35 ek saath thokna nahi.
- Upload se pehle validator chalao:
  `python3 scripts/check_claude_skill.py <skills-folder>`
  Naam/folder milaan, description lambai, mana shabd, body lambai
  jaanchta hai. 24 Dec 2026 jaanch: hamari 35/35 naam sahi,
  description 212–636 akshar (standard 1,024 ke andar, par
  claude.ai ki report wali 200 sakhti se upar — pehle ek upload
  karke asal seema verify karo, phir baaki sudhaaro).

## 5. GitHub repository jaanch (24 Dec 2026)

- anthropics/skills — official, ~211K taare, folder-wise licence.
  Seekhne + document/skill-creator ke liye pakka. Install sirf
  Claude Code/plugin raaste se, haan ke baad.
- ComposioHQ/awesome-claude-skills — ~81K taare, badi community
  soochi, par repo root par licence file nahi (badge Apache-2.0,
  GitHub licence pehchanta nahi) aur upkeep dheemi (aakhri push
  Sep 2026 report). Sirf naam dhoondhne ke liye; wahan se seedha
  install/copy mana — asal repo jaanch + licence pehle.
- hesreallyhim/awesome-claude-code — chuni hui soochi (skills,
  hooks, subagents, plugins, workflows), licence saaf nahi
  (NOASSERTION), Anthropic se sambandh nahi. Dhoondhne ke liye
  achhi, bharose ke liye nahi — har entry apni jaanch maangti hai.
- addyosmani/agent-skills — ~126K taare, MIT (pehle jaanchi hui):
  definition-of-done/verification gate wali soch hamare gate me
  aa chuki hai.
- Mana: bina licence wali skill copy karna, "1000+ skills pack"
  bulk install, script wali skill bina padhe chalana (script =
  kisi aur ka code tumhare account/machine par), API key maangne
  wali skill free samajh kar jodna, paid vault/course.
- Skill script suraksha: pehle script padho, network/file/delete
  wali line dekho, allowed-tools seemit rakho, private data skill
  me kabhi nahi (skill share/upload hoti hai).

## 6. Claude se kaam karwane ke pakke tareeke

- Brief packet do: kaam, source, seema, output shape, jaanch —
  prompt-engineering skill ka 6-hissa formula yahi hai.
- Lamba kaam tukdon me, har tukde ki jaanch; Claude ki "ho gaya"
  baat saboot nahi — file/output khud dekho (boss jaanch niyam).
- Skill trigger na ho to description sudhaaro, zor se yaad dilana
  ilaaj nahi. Trigger test: fresh chat, aam shabd me kaam bolo,
  dekho sahi skill uthi ya nahi; galat uthi to description badlo.
- Ek skill ek kaam; do kaam ghusaye to trigger ladega.
- Claude Director hai par boss Dost hai: Claude ka output final
  nahi, cross-check + gate ke baad hi final (ai-team-workflow).

## Seema / baaki

- Ye seekh padh kar hai; asal kasauti: pehli 5 skills claude.ai
  free par upload + trigger test (browser kaam, parent kare).
- Claude Code/Cowork paid hai — abhi nahi, kamai ke baad. Tab tak
  claude.ai free + hamari skills hi raasta hai.
- Menu/plan badalte rehte hain (Customize→Plugins) — har baar
  screen par jo dikhe wahi sach, purani yaad nahi.
