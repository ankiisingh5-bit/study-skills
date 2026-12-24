---
name: character-consistency
description: 'Har character ki pehchan (chehra/kapde), voice aur activity (harkat/aadat/boli) har video me ek jaisi rakhna — character pack, version lock, drift jaanch. Use when ek se zyada character chalane hon, series/page ke character har video me same rakhne hon, ya character dheere-dheere badal (drift) raha ho. Do not use kisi asal insaan ka chehra/awaaz bina ijazat copy karne, face-swap, AI label chhupane ya paid tool kharidne ke liye. Chehra banane ke liye ai-character, real lagne ke liye realistic-human, bolne ke liye real-voice skill saath padho.'
---

# Character Consistency Skill — pehchan, voice, activity har video me same

## Sach pehle (kadwa, pakka)
- Consistency koi ek button nahi hai. Ye **production ki
  aadat** hai: character ek baar pakka karo, har shot usi se
  banao, har shot usi se jaancho. Tool badalte rahenge, ye
  aadat nahi badlegi.
- Teen cheezein alag-alag bhatakti hain, teeno alag bandhni
  padti hain: **pehchan** (chehra, baal, kapde, nishan),
  **voice** (awaaz, raftaar, boli), **activity** (chal,
  ishaare, aadat, pratikriya). Ek sahi aur doosri badli to
  darshak ko "ye wo nahi hai" lagta hai — khaaskar voice
  badli to chehra sahi hone par bhi character ajnabi lagta hai.
- Model ki yaad nahi hoti (ai-character skill). Har video
  shunya se banta hai — jo same rakhna hai, wo har baar
  reference se dikhana aur fixed shabd se bolna padega.
- 100% same kabhi vaada mat karo. Chhoti cheezein pehle
  bhatakti hain: til, baali, logo, ungli, kapde ka rang.
  Lakshya: pehle 3 second me "ye wahi hai" lage, poori video
  me kahin atke nahi.
- Character **kalpanik vayask (adult)** hoga. Kisi asal
  insaan ka chehra/awaaz/harkat bina saaf likhit ijazat kabhi
  nahi — girlfriend, teacher, celebrity koi nahi. ANKIT ka
  chehra sirf ANKIT ke kahe par usi kaam ke liye; Feb 2027 US
  page par kabhi nahi, disclosed AI persona hi chehra hai.
- **AI label kabhi mat chhupao** — account par bhi, har post
  par bhi, kitna hi same/real lage. Brand-safe, nudity kabhi
  nahi. Free tools only, paid ANKIT ke saaf haan bina nahi.
  Watermark hatana, face-swap, dhokha dena mana hai.

## Character pack — ek character, ek folder, ek version
Har character ka ek pack banao aur wahi sach ka kagaz hai.
Bina pack ke video banana mana hai:

```
characters/<naam>-v1/
  bible.md          # likha hua pakka varnan
  master.png        # pehchan ka anchor (saamne, barabar roshni)
  sheet/            # 6-10 approve photo: saamne, 3/4 dono taraf,
                    # profile, poora shareer, bhaav (khush/gambhir/
                    # bolte hue), 2-3 roshni me
  voice/            # saved voice ID + setting + 3 namuna line
  activity.md       # harkat/aadat ki soochi
  settings.md       # model, seed, prompt block, lens, grade
  log.md            # har video: tareekh, kya bana, drift mila?
```

- **Version pakka:** pack badlo to v2 banao, v1 mitao mat.
  Purani video v1 se bani thi — naya character purane se
  kitna alag hai, ye dikhna chahiye. Ek series ke beech me
  version badalna ho to jaan-bujh kar, ANKIT ko bata kar.
- Naam file me version ke saath: `meera-v2-front.png`.
  "final-final2" wali galti yahi se shuru hoti hai.
- Pack me jo nahi hai, wo video me nahi aayega. Naya kapda,
  nayi aadat, naya shabd pehle pack me jodo, phir video me.

## Pehchan bandhna (chehra + kapde)
- Bible me camera ko dikhne wali bhasha: umr ka band, chehre
  ka aakar, jabda, aankh ka rang-aakar, naak, honth, skin
  tone, **ek pehchan nishan** jo door se dikhe, baal ka rang/
  lambai/maang, kad-kaathi, khade hone ka andaaz.
- Kapde: signature outfit 2 pakke rang **hex code** ke saath
  ("laal" har baar alag laal hai), ek hamesha-saath wali cheez
  (chashma, ghadi, bag, topi) — ye sabse sasti pehchan hai,
  darshak isi ko pakadta hai. "Kabhi nahi" soochi bhi pakki.
- Pakad ka kram (ai-character se): reference photo sabse
  majboot, phir fixed shabd akshar-akshar copy-paste, phir
  seed. Wording badalna drift ki sabse badi wajah hai — sirf
  action/camera badlo, pehchan wala hissa kabhi dobara mat
  likho.
- Har shot ki **still keyframe pehle approve** karo, phir
  image-to-video. Still me chehra badla to video pakka badlega.
- Roshni drift ka sabse aam kaaran hai: wahi chehra dusri
  roshni me dusra lagta hai. Isliye sheet me 2-3 roshni wali
  photo, aur har video me ek roshni disha + ek grade pakka
  (real-background skill). Lens bhi pakka: close-up ek hi
  focal andaaz, warna chehre ka aakar badla lagta hai.
- Do character ek frame me: dono ke pack alag, dono ki sheet
  alag. Model do chehre mila deta hai — pehle dono ko alag
  shot me pakka karo, saath wala shot aakhir me, chhota rakho.

## Voice bandhna (awaaz + boli)
- Ek character = **ek saved voice ID**, setting ke saath
  bible me likhi hui (raftaar, stability, style). Setting
  har video me badli to awaaz badli. Varnan dobara chalane se
  nayi awaaz aati hai — saved ID hi pakad hai.
- Kalpanik character ke liye designed/library voice sahi hai
  (ijazat jhanjhat nahi). Clone sirf apni/ijazat wali awaaz.
- Boli bhi pehchan hai: vakya ki lambai, roz ke shabd, ek
  catchphrase se zyada nahi, kya kabhi nahi bolega. Script
  likhne wale ko ye soochi do — awaaz wahi, shabd badle to
  bhi character badla lagta hai.
- Bolne ka tareeka real-voice skill se: saans-tukde, rukna,
  zor. Har character ka rukna-zor andaaz alag pakka karo
  (ek dheere soch kar bolta hai, doosra tez).
- License jaal: kamai wale kaam me awaaz ka raasta saaf ho
  (real-voice skill — edge-tts kamai me saaf nahi, Kokoro/
  Chatterbox saaf par seema ke saath). Awaaz badalni pade to
  ye character badalna hai — pehle ANKIT ko batao.

## Activity bandhna (harkat + aadat)
- Ye sabse sasti aur sabse tikau pehchan hai: chhoti dohraai
  jaane wali harkat door wale shot me bhi pehchani jaati hai,
  jahan chehra chhota hota hai. activity.md me likho:
  - **Sochte hue:** sir jhukana, baal peeche karna, pen ghumana.
  - **Khush/gussa/sharm:** har bhaav me shareer kya karta hai.
  - **Chal aur khada hona:** kandhe, haath kahan rehte hain.
  - **Pratikriya kram:** pehle nazar, phir sir; ya pehle
    muskurahat, phir bolna. Kram hi aadat hai.
  - **Kabhi nahi:** jo harkat ye character kabhi nahi karega.
- Har video me kam se kam **ek pehchan wali harkat** zaroor
  rakho, chahe kahani kuch bhi ho. Yahi "ye wahi hai" wala
  pal hai.
- Ek clip = ek main action + ek secondary harkat + ek camera
  move (realistic-human). Zyada harkat = zyada drift. Clip
  chhota rakho (3-5 second), cut se jodo — lamba clip zyada
  bhatakta hai.
- Camera move bhi pakke 2-3 hi rakho poori series me. Har
  video naya camera andaaz = naya character jaisa lagta hai.

## Har video ka kram (runbook)
1. Pack kholo, version pakka karo. Bible + sheet saamne rakho.
2. Shot list pehle: shot number, jagah, samay, pose, kapde,
   camera, lambai. Bina shot list generate karna mana hai.
3. Har shot ki still keyframe banao, sheet se mila kar
   approve karo. Galat still par video mat banao.
4. Image-to-video, fixed prompt block copy-paste, sirf
   action/camera badla hua.
5. Voice saved ID + pakki setting se; script boli-soochi se.
6. Ek pehchan wali harkat har video me hai ya nahi, jaancho.
7. **Drift jaanch:** pehla aur aakhri shot master photo ke
   saath rakho — chehra, nishan, baal, kapde ka rang, awaaz,
   harkat. Ek bhi badla to shot dobara, "chal jayega" nahi.
8. log.md me likho: tareekh, video, version, drift mila to
   kya aur ilaaj kya. Yahi log agli baar bachayega.

## Drift ke aam kaaran aur ilaaj
- **Wording badli** → fixed block copy-paste, haath se dobara
  kabhi nahi.
- **Roshni badli** → sheet me us roshni ki photo jodo, grade
  pakka rakho.
- **Kapde badle** → signature outfit pehchan hai; kapda
  badalna ho to reference ka zor ghatao warna purana kapda
  chipak kar wapas aayega, aur naya kapda pack me pehle jodo.
- **Umr badli lagti hai** → bible me umr band pakka, "young/
  beautiful" jaise shabd umr ghata dete hain, hatao.
- **Voice badli** → saved ID/setting jaancho; script ke shabd
  boli-soochi se bahar gaye to wahi kaaran hai.
- **Do character mil gaye** → alag shot pehle, saath wala
  chhota, dono ki pehchan nishan alag-alag rakho.
- **Dheere-dheere badal gaya (series drift)** → har 5 video
  par master photo se mila kar dekho; naya shot pichhle shot
  se nahi, hamesha master se banao. Pichhle se banana hi
  dheere badalne ki jad hai.

## GitHub repository jaanch (24 Dec 2026)
Kuch install nahi kiya. Code license aur weights license
alag-alag padho — code khula hone se kamai saaf nahi hoti.
1. **instantX-research/InstantID** — ~11,986 taare, code
   Apache-2.0, ek photo se pehchan. Khatra: InsightFace
   hissa non-commercial — kamai me seedha use mana
   (ai-character skill me pakka likha hai).
2. **Tencent-Hunyuan/InstantCharacter** — ~1,045 taare,
   Apr 2025 bana, ek photo se poora character (chehra +
   kapde) FLUX par. License "Other" hai — file padhe bina
   kamai me bilkul nahi.
3. **bytedance/DreamO** — ~1,642 taare, Apache-2.0 code,
   IP (character+kapde) aur ID (sirf chehra) dono kaam.
   Weights/base model (FLUX) ki shart alag padho.
4. **foivospar/Arc2Face** — ~810 taare, MIT code, chehre ki
   pehchan + bhaav badalna. Chhota repo, GPU lagega.
5. **cubiq/ComfyUI_IPAdapter_plus** — ~6,210 taare, GPL-3.0,
   reference photo se pehchan ka ComfyUI raasta. Apr 2025 se
   lekhak ne maintenance dheema kiya — purana pad sakta hai.
   FaceID model InsightFace maangta hai, wahi license jaal.
6. **omnichar/ComfyUI-Omnichar** — ~148 taare, GPL-3.0, naya
   repo: ek `.char` file me reference + LoRA + voice —
   hamare character pack wala hi vichaar. Chhota/naya hai,
   cloud hissa paid ho sakta hai; vichaar seekho, bharosa
   abhi nahi.
7. **Voice:** hexgrad/Kokoro-82M Apache-2.0 code+weights,
   fixed voice ID, clone nahi, CPU; resemble-ai/chatterbox
   MIT, clone + bhaav control, Perth watermark, retired/
   maintenance band (real-voice skill). Ek saved ID wala
   niyam dono par laagu hai.
8. **Mana list:** face-swap repo, watermark hatana, asal
   insaan ke photo/awaaz par identity/voice model, bina
   license padhe koi bhi model kamai me, LoRA training abhi
   nahi (GPU 12-24GB chahiye, hamare paas nahi — reference
   wala tareeka pehle).

## Baaki sach
- Padh kar seekha hai, haath se test nahi — Feb 2027 persona
  ki pehli 10 reel par pack/version/drift-log ka asal test
  hoga. Tab tak ye niyam kagaz par pakke hain, number nahi.
- GPU nahi hai, isliye InstantID/DreamO/LoRA abhi chalana
  nahi, sirf seekh hai. Abhi ka raasta: reference photo +
  fixed shabd + saved voice + activity soochi.
- Jan 2027 aakhri hafte tool feature/policy/license dobara
  jaanch, page shuru hone se pehle.
