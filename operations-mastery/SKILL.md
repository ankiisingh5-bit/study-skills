---
name: operations-mastery
description: ChatGPT ko sabse achhe tareeke se use karna — Agent Skills format (SKILL.md, progressive disclosure, $skill/@plugin), plugin vs skill vs app/MCP vs Project vs custom instructions/memory ka faisla, Custom GPT band hone ke baad ka raasta, free plan seema, GitHub skill repository jaanch (openai/plugins, openai/skills deprecated, licence/security), aur apni skills ko ChatGPT/Codex ke liye taiyaar/jaanch karna. Jab ChatGPT se kaam karwana ho, ChatGPT ke liye skill/plugin banana ho, ya koi ChatGPT/Codex skill repository use karni ho tab use karo.
---

# ChatGPT Mastery — ChatGPT ke liye seekhne layak skills

ANKIT ka order (24 Dec 2026): ChatGPT ki jo skills seekhne layak
hain sab seekho, Claude wala hi tareeka, GitHub jaanch ke saath.

Kadwa sach pehle: ChatGPT par "skills" ab teen parat me hain aur
naam tezi se badal rahe hain — (1) Agent Skill (SKILL.md wala
tareeka), (2) Plugin (skill + app/MCP ka packet), (3) Project /
custom instructions / memory (context ki parat). Custom GPT purana
raasta hai, band ho raha hai. Hazaaron community skills naam ki
bheed hain; kaam ki cheez format + sahi parat + licence jaanch hai.

## 1. Agent Skills format (ChatGPT/Codex, official)

- Skill = folder + `SKILL.md` pakka. Saath optional: `scripts/`,
  `references/`, `assets/`, aur `agents/openai.yaml` (dikhawa,
  bulane ka niyam, tool nirbharta).
- Frontmatter: `name` (folder se milaan) + `description` (kya +
  kab trigger, kab nahi — yahi chunav ka aadhaar hai). Body me
  kram, faisle ke mod, output shape, misaal, jaanch.
- Progressive disclosure: shuru me sirf name+description+path ki
  soochi (context ka max ~2% ya 8,000 akshar budget report);
  poori SKILL.md tabhi khulti hai jab skill chuni jaye; baaki file
  zarurat par. Isiliye description bheed bhari ho to sahi skill
  soochi se gir sakti hai — pehle shabd hi trigger hain.
- Bulana: Codex/IDE me `$skill-name` ya `/skills`; ChatGPT me
  `@` se plugin/skill chuno. Model khud bhi description milaan se
  chun sakta hai; khud-bulana rokna ho to `agents/openai.yaml`
  me `allow_implicit_invocation: false`.
- Jagah (Codex): project `.agents/skills/` (repo ke saath commit),
  apni `$HOME/.agents/skills/`, admin `/etc/codex/skills`, aur
  Codex ke saath aayi system skills. Purana `.codex/skills` naam
  ab docs me nahi — nayi skill `.agents/skills` me rakho.
- Ek skill ek kaam, ek pehchan wala lakshya. Skill MCP tool ka
  kram sikha sakti hai; tool tak pahunch app/MCP deta hai, skill
  nahi. Nirbharta `agents/openai.yaml` me ghoshit karo.

## 2. Sahi parat chuno (sabse badi seekh)

| Parat | Kab | Seema |
|---|---|---|
| Custom instructions | har chat ke chhote pakke niyam | Free/Go ~1,500 akshar report; lamba tareeka nahi |
| Memory | ANKIT ke baare me sthir baatein | galat yaad sudhaarna padta hai; private seema |
| Project | ek kaam/client ke chats+files+instructions | Free 5 file/project report; file purani padti hai |
| Skill | dohraaya jaane wala tareeka | model chhod sakta hai; pakka gate nahi |
| App / MCP | bahari service ka live data/tool | account/ijazat; har action approval seema |
| Plugin | skill+app ka packet, dusro ko dena | banana/share plan-workspace par nirbhar |
| Custom GPT | sirf purana chalta ho to | 11 Dec 2026 retire report; naya mat banao |

- ChatGPT Director (Operations) hai: kaam baantna, draft, jaanch
  soochi, doosra nazariya — iske liye Project + standing
  instruction + hamari skills ka packet sahi hai.
- Skill model chhod sakta hai, isliye "kabhi nahi bhoolna" wala
  gate (10-assistant cross-check) ChatGPT skill me likhna kaafi
  nahi — ledger/script jaanch hi asal pakad hai (Claude seekh
  wali hi baat, yahan bhi sach).
- App jodne par approval seema sabse sakht rakho: pehle "always
  ask", padhna alag likhna alag. Gmail/Drive/GitHub jaisi app
  private data tak jaati hai — bina ANKIT haan ke connect nahi.

## 3. Free plan ka sach (Dec 2026 check)

- Free par: aam chat, seemit upload/image/voice/deep research/
  memory, Project (5 file), custom instructions (~1,500 akshar).
- Plugin banana/share karna plan/workspace par nirbhar report hai
  (Free sirf dhoondh/use kar sakta hai, banana Go/Plus/Pro ki
  report) — screen par jo dikhe wahi sach, purani yaad nahi.
- Codex (terminal/IDE/desktop) paid plan se judta hai report;
  abhi nahi, kamai ke baad. Tab tak ChatGPT free + Project +
  standing instruction + brief packet hi raasta hai.
- Custom GPT: personal account par naya banana band, 11 Dec 2026
  retire ki report — is par naya kaam mat banao; purana ho to
  Project ya Plugin me badlo, actions/model saath nahi aate,
  dobara test pakka.

## 4. GitHub repository jaanch (24 Dec 2026)

- openai/plugins — official curated catalog, ~65 plugin, 500+
  SKILL.md report. Root licence nahi; licence plugin-wise hai
  (37 MIT, kuch Apache-2.0, 8 proprietary, 13 bina ghoshna
  report). Public hai matlab copy ki ijazat nahi — manifest +
  folder licence pehle dekho.
- openai/skills — purana official catalog (~29-30K taare, 5 system
  + 39 curated report), ab deprecated; README openai/plugins ki
  taraf bhejta hai. Seekhne ke liye achha, nayi install ka
  aadhaar nahi. System skills: skill-creator, skill-installer,
  plugin-creator, openai-docs, imagegen.
- openai/codex — Codex CLI khud, Apache-2.0 report. openai-cookbook
  MIT (API key lagegi, sirf padhna). Agents SDK MIT — API kharcha,
  abhi nahi.
- Community soochi (khasky/awesome-agent-skills MIT chhota,
  taishi-i/awesome-ChatGPT-repositories CC0 soochi, bade
  3,800+ skill wale pack): sirf naam dhoondhne ke liye. Bada pack
  bulk install mana; validation pass hona suraksha ka saboot nahi.
- Mana: bina licence skill copy, script wali skill bina padhe
  chalana (kisi aur ka code), API key/token maangne wali skill
  free samajhna, "sab skills pack" thokna, paid prompt vault.
- Script suraksha: pehle padho, network/file/delete/token wali
  line dekho, private data skill/plugin me kabhi nahi.

## 5. ChatGPT se kaam karwane ke pakke tareeke

- Brief packet: kaam, source, seema, output shape, jaanch
  (prompt-engineering ka 6-hissa formula). Ek chat ek kaam;
  lamba kaam Project me, file taaza rakho.
- `@` se plugin/skill khud chuno jab pakka chahiye; model ke
  khud chunne par bharosa test ke baad hi.
- Trigger test: fresh chat, aam shabd me kaam bolo, dekho sahi
  skill uthi ya nahi; galat uthi to description sudhaaro.
- ChatGPT ka "ho gaya" saboot nahi — output/file boss jaanche,
  cross-check + gate ke baad hi final (ai-team-workflow).
- Validator chalao upload/install se pehle:
  `python3 scripts/check_chatgpt_skill.py <skills-folder>`

## Seema / baaki

- Ye seekh padh kar hai; asal kasauti: ChatGPT free par Project +
  standing instruction + pehli skill/plugin test (browser kaam,
  parent kare), plan seema screen par verify.
- Menu/naam badalte rehte hain (Apps→Plugins, agent mode→Work) —
  har baar screen hi sach.
