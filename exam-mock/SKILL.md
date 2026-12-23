---
name: exam-mock
description: 'Bilingual exam mock test ek HTML file me Final Submit, accuracy, graph aur solution ke saath. Use when student portion complete bole aur MCQ mock, online paper ya practice test banana ho. Do not use portion complete hone se pehle.'
---

# Exam Mock Skill

## Kaam
Padha hua portion complete hone ke baad mock test. Mock sirf student ke
"complete" bolne ke baad, pehle kabhi nahi. Poora portion + purane
repeat sawal, sawal ginti fixed nahi.

## Format (pakka, har mock me yahi)
- Ek hi HTML file, sawal JSON array me (q, options, answer, why).
  Offline chale, Telegram par bhejna aasan. Data alag, design alag —
  naya mock matlab sirf JSON badalna.
- Har sawal Hindi + English dono me (Hindi subject sirf Hindi).
- Timer: GA/Current/Computer 40 sawal / 15 minute, Hindi 40 / 30 minute,
  Reasoning/Math 40 sawal / 50 marks / 30 minute.
- Test ke beech sahi/galat NAHI dikhega — chuna option sirf neela,
  "Attempted" count dikhega, score submit ke baad hi.
- "Final Submit" button upar bhi, neeche bhi. Ek sawal karke bhi submit
  ho. Dabate hi timer ruke, test khatm.
- Submit ke baad hi: score, accuracy %, kul samay, graph (hara sahi,
  laal galat, dhusar chhoda).
- "Solution Dekho" button submit ke baad — galat jawab laal, sahi hara,
  samjhaya saath me, timing har sawal ke aage hi (alag list nahi).
- Negative marking quarter-marks me rakho (+4 sahi, -1 galat, aakhir me
  4 se bhaag) — decimal ki galti nahi hogi. Ek hi finish() function,
  double-click rokne ka locked flag, sawal text textContent se lagao.

## Sawal banane ke niyam
1. Level asli exam jaisa — pehle previous-year paper ka level/type dekho.
   Paper conceptual ho to aasan factual one-liner kabhi nahi.
2. Portion ke bahar ka sawal nahi; team sujhaav de to hatao aur batao.
3. Duplicate nahi — dedup ledger rakho, purane sawalon se milaan karo.
4. Answer key do baar check karo. Galat key = student ki izzat ka sawal,
   kyunki wo material aage bhejta hai.
5. Team tareeka: aathon assistant se sawal banwao, do round
   best-se-best, final apni jaanch ke baad.

## Delivery
- Mock ke saath usi portion ki PDF bhi bhejo; private Telegram channel
  par PDF + mock ek saath rakho taaki student jab chahe de sake.
- Result par sachhi baat: kamzori kahan hai (attempts/speed ya accuracy),
  agla kadam kya. Number ki guarantee kabhi nahi.

## Aam galtiyaan
- Complete bole bina mock de dena.
- Beech me sahi/galat dikha dena.
- Timing alag list me dena (har sawal ke aage chahiye).
- Aasan sawal bana kar khush kar dena, exam level bhool jana.
