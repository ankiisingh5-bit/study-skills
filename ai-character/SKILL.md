---
name: ai-character
description: 'Video ke liye ek hi AI character har baar ek jaisa banana — character sheet, reference photo, fixed prompt, seed, kapde aur awaaz consistency. Use when recurring AI persona/character banana, usi chehre ko naye scene/video me rakhna, ya character drift theek karna ho. Do not use kisi asal insaan ka chehra/awaaz bina ijazat copy karne, face-swap, AI label chhupane ya paid tool kharidne ke liye.'
---

# AI Character Skill — ek character, har video me ek jaisa

## Sach pehle (kadwa, pakka)
- Video model ki yaad nahi hoti. Har clip shunya se banta hai —
  jo ek jaisa rakhna hai, wo har baar **dikhana** (reference
  photo) aur **bolna** (fixed shabd) padega. Sirf prompt se
  chehra 2-3 clip me badalne lagta hai.
- **Seed jaadu nahi hai.** Seed wahi prompt dobara banane me
  thoda madad karta hai; prompt badla (naya angle/action) to
  seed fix hone par bhi chehra badlega. Google khud kehta hai
  seed determinism ki guarantee nahi deta. Seed likh kar rakho,
  par bharosa reference par karo.
- **Reference photo sabse majboot pakad hai,** phir fixed shabd,
  phir seed. Teeno ek saath lagao — ek akela hamesha leak karega.
- 100% ek jaisa kabhi vaada mat karo. Chhoti cheezein (til,
  logo, ungli, kaan ki baali) sabse pehle bhatakti hain — vendor
  docs bhi yehi kehte hain. Pehla aur aakhri shot saath rakh
  kar jaancho, tab publish karo.
- Character **kalpanik vayask (adult)** hoga. Kisi asal insaan
  ka chehra/awaaz bina uski saaf likhit ijazat kabhi nahi —
  girlfriend ka bhi nahi, teacher ka bhi nahi, celebrity ka
  bhi nahi. ANKIT ka chehra sirf ANKIT ke kahe par, usi kaam
  ke liye. Feb 2027 US page par ANKIT ka chehra kabhi nahi,
  disclosed AI persona hi chehra hai.
- **AI label kabhi mat chhupao** — account par bhi, har post
  par bhi. Bina label realistic AI Insta par recommendation se
  bahar ho sakta hai; YouTube par disclosure/Partner Program ka
  khatra. Sponsor wala label AI label se alag hai, dono lagenge.
- Brand-safe, nudity kabhi nahi. Free tools only — paid
  plan/trial/card ANKIT ke saaf haan bina kabhi nahi. Watermark
  hatana, face-swap, kisi ko asal insaan samjha kar dhokha
  dena mana hai.

## Character bible — ek baar likho, hamesha wahi
Character banane se pehle ek page likho. Yahi sach ka kagaz hai,
har shot isse jaancha jayega:

- **Naam:** ek chhota naam (har prompt me wahi naam).
- **Umr aur kad-kaathi:** pakki umr (adult), height, chal-dhal.
- **Chehra:** aakar, aankh ka rang, skin tone, **ek pehchan
  nishan** jo sadak paar se dikhe (til, chashma, khaas baal).
- **Baal:** rang, lambai, kaise girte hain, maang kis taraf.
- **Kapde:** signature outfit — 2 kapde, 2 pakke rang (hex code
  likho, "laal" har baar alag laal banta hai).
- **Hamesha saath:** ek cheez jo har video me dikhe (ghadi,
  bag, topi, prop) — yahi pehchan bandhti hai.
- **Kabhi nahi:** jo kabhi na dikhe (topi nahi, makeup nahi,
  dusra rang nahi) — negative list bhi pakki.
- **Swabhaav aur boli:** kaise bolta hai, kya quotable line hai,
  comedy ka andaaz. Photo se follow nahi milta, character se
  milta hai — glamour akela nahi chalega.
- **Awaaz:** ek saved voice (neeche), uski setting ke saath.

## Reference sheet — turnaround banao
1. Ek master photo: saamne se chehra, barabar roshni, saaf
   background, chehra bada aur saaf. Yahi sabse zyada kaam
   karegi, is par sabse zyada mehnat karo.
2. Turnaround jodo: saamne, 3/4, side profile, peeche, poora
   shareer, aur 1-2 bhaav (muskurahat, hairani). Sab me wahi
   kapde, wahi roshni, wahi background.
3. Angle badalte waqt prompt me **sirf angle wala shabd**
   badlo, baaki sab akshar-akshar wahi. Wording badli to
   chehra badla — drift ki sabse badi wajah yahi hai.
4. Teen achhi reference, nau alag-alag se behtar. Jo photo
   aapas me mel nahi khaati, wo model ko uljha degi — phenk do.
5. Jagah aur prop ki bhi ek-ek reference rakho (kamra, dukaan,
   bag) — character ke saath jagah bhi ek jaisi rahegi.

## Fixed prompt block — akshar-akshar wahi
- Character ka varnan ek baar likho (60-120 shabd: chehra,
  baal, kapde, rang, style, roshni) aur har prompt me
  **copy-paste** karo. Dobara apne shabdon me kabhi mat likho.
- Har prompt ka dhancha: reference ka naam + fixed block +
  sirf naya action/camera/jagah + aakhir me consistency line:
  "same face, same hair, same outfit as reference".
- Style bible bhi fixed rakho (camera, rang, roshni ka
  andaaz) — style badla to wahi chehra bhi doosra lagta hai.
- Ek video me 2 main character se zyada mat rakho; bheed me
  chehre aapas me milne lagte hain.

## Kaam ka kram — pehle still, phir video
1. **Shot plan pehle likho:** har shot me kya hoga, jagah,
   kapde, roshni — pehla clip banane se pehle tay karo.
2. **Har shot ki still keyframe banao** reference se, sheet se
   mila kar jaancho. Still galat hai to video pakka galat hoga
   — sasta still pehle theek karo, mehnga video baad me.
3. **Image-to-video chalao:** approved still hi pehla frame
   bane. Ho sake to first + last frame dono do, beech ka
   motion model bharega — dono sire tumhare haath me.
4. Lagatar action me pichhle shot ka aakhri approved frame
   agle shot ka pehla frame rakho — look aage badhta rahega.
5. Motion prompt photo se zyada door mat le jao; photo me jo
   nahi hai wo mangoge to model cut/transition maar dega ya
   chehra badal dega.
6. Text-to-video sirf wahan jahan pehchan matter nahi karti
   (B-roll, khaali jagah). Character wale shot me hamesha
   reference/image-to-video.
7. Har clip ko sheet ke saath rakh kar jaancho (neeche list).
   Bhatka clip publish mat karo — dobara banao ya kaat do.

## Tool ke reference feature (Dec 2026 sthiti, dobara jaancho)
- **Kling Elements:** ek character ke 2-4 reference (1 main
  saamne wala + 3 tak supplementary); 3-8 second ke video se
  bhi element banta hai, 5-30 second awaaz se voice bandh
  sakti hai. Kling 3.0 me 3 element tak start/end frame se
  bandhte hain.
- **Runway Gen-4 References:** ek generation me 3 reference
  tak; pehle still banta hai, phir animate karo. Ek reference
  se bhi alag roshni/jagah me pehchan rakhne ka daava hai —
  daava hai, jaanch apni karo.
- **Google Veo 3.1 Ingredients:** 3 reference photo tak;
  reference ke saath clip 8 second ka hi banta hai (API me).
  First/last frame aur reference ek saath nahi chalte — ek
  chuno.
- **Midjourney (paid hai, abhi lena nahi):** version jaal —
  `--cref/--cw` sirf V6/Niji 6, `--oref/--ow` sirf V7, V8 me
  Edit model 4 reference tak. Purani guide padh kar galat
  parameter mat chalao; version pehle pakka karo.
- Free seema jo mile usi me kaam karo; limit khatm ho to
  ANKIT ko batao, paid apne aap kabhi nahi.

## Kapde consistency
- Signature outfit pehchan hai: wahi 2 rang, wahi style har
  video me, jab tak kahani me badlaav jaan-bujh kar na ho.
- Kapde badalne hon to reference ka zor ghatao (jaise
  Midjourney `--cw 0` sirf chehra rakhta hai) aur naye kapde
  prompt me poore likho — warna purana coat kheench kar
  wapas aa jayega.
- Ek jagah = ek outfit pakka rakho (ghar wala, bahar wala).
  Bina wajah kapde badle to darshak ko doosra insaan lagega.
- Logo/brand ke nishan kapdon par mat rakho — model unhe
  bigaad deta hai aur brand ka jhanjhat alag.

## Awaaz consistency
- **Ek saved voice ID, hamesha wahi.** Awaaz ek baar chuno/
  design karo, save karo, har line usi se banao. Wahi
  varnan dobara chala kar "wahi awaaz" mat banao — har baar
  nayi awaaz aayegi. Seed sirf API me wahi input ke saath
  wahi awaaz deta hai; saved ID hi asal pakad hai.
- Kalpanik character ke liye **designed voice** sahi hai
  (varnan se bani, kisi asal insaan ki nahi — ijazat ka
  jhanjhat hi nahi). Library voice chalegi par wahi awaaz
  doosre bhi use kar sakte hain.
- Clone sirf apni awaaz ka, ya jiski saaf likhit ijazat ho
  usi kaam ke liye. Girlfriend/teacher/celebrity ki awaaz
  clone kabhi nahi.
- Setting bhi fixed likho: stability, speed, pitch, bhaav ka
  andaaz, aur mushkil shabdon ka uchchaaran (pronunciation
  note). Number aur chhote shabd jaise bolne hain waise likho.
- Study video ki awaaz alag pakki hai (hi-IN-MadhurNeural,
  normal raftaar) — character ki awaaz usme mat milao.
- Lip-sync ka kram: pehle awaaz banao, phir video/honth usi
  par chalao. Ulta karoge to honth awaaz se peeche rahenge.
- Realistic AI awaaz par bhi AI label lagega, apni clone
  awaaz par bhi Insta par lagega.

## Seed aur record
- Har generation ka record rakho: tool + model version,
  reference file ke naam, fixed block ka version, seed,
  setting, tareekh. Kal wahi look chahiye to record hi
  raasta hai, yaad nahi.
- Model version badla to look badal sakta hai — series ke
  beech version mat badlo; badalna pade to pehle ek test
  shot purane se mila kar dekho.

## LoRA — kab, kab nahi
- LoRA matlab character ko model me sikha dena: 15-30 saaf
  multi-angle photo, caption, GPU training, chhoti
  `.safetensors` file. Pehchan sabse pakki hoti hai, par
  GPU (12-24GB VRAM) aur samay chahiye.
- Hamare paas abhi GPU nahi, purana MacBook hai — **abhi
  LoRA nahi.** Reference wala tareeka pehle; kamai/GPU aaye
  tab ANKIT ki haan se sochna.
- Dataset ka niyam yaad rakho: jo cheez badalni hai (kapde,
  jagah) use caption me likho, jo hamesha wahi rakhna hai
  (chehra) use trigger shabd me bandho. Ulta kiya to kapde
  chipak jayenge, chehra bhatkega.
- Zyada training = overfit: har photo ek jaisi, bhaav mar
  jayega. Kam rank/steps se shuru, beech ke checkpoint jaancho.

## GitHub repository jaanch (24 Dec 2026, kuch install nahi)
License ka jaal sabse bada hai: code Apache/MIT hone se kaam
commercial-safe nahi hota — andar ka face model (InsightFace)
aksar non-commercial hota hai. Bechne wale kaam se pehle
poori chain ki license padho.

1. **instantX-research/InstantID** — ~12,000 taare, code
   Apache-2.0. Ek photo se pehchan wala generation, training
   nahi. Khatra: InsightFace model non-commercial — kamai
   wale kaam me seedha use mana, sirf tareeka seekho.
2. **TencentARC/PhotoMaker** — ~10,100 taare, Apache-2.0.
   Kuch reference photo se realistic photo. V1 (OpenCLIP)
   commercial chain me saaf mana gaya hai; V2 me InsightFace
   ghus gaya — version pakka kiye bina use nahi. 11GB+ VRAM.
3. **tencent-ailab/IP-Adapter** — ~6,700 taare, Apache-2.0.
   Photo ko prompt ki tarah use karna (style/subject).
   FaceID wala hissa InsightFace par hai — non-commercial.
4. **ToTheBeginning/PuLID** — code Apache-2.0, weights ki
   license saaf nahi. SDXL/FLUX par pehchan; FLUX wala 16GB
   card mangta hai. License saaf hue bina kamai me nahi.
5. **bmaltais/kohya_ss** — ~12,688 taare, Apache-2.0, push
   Dec 2026. LoRA/DreamBooth training ka GUI. GPU 12-24GB+
   chahiye; base model ki license alag se padho (FLUX dev
   non-commercial hai).
6. **KlingAIResearch/LivePortrait** — ~19,700 taare, MIT.
   Photo ko driving video ke bhaav se chalana. Khatra:
   InsightFace cropping — commercial use se pehle detector
   badalna padega. Awaaz se nahi, video se chalta hai.
7. **TMElyralab/MuseTalk** — ~7,300 taare, MIT, push Dec
   2026. Video/photo par lip-sync, model commercial use ke
   liye khula kaha gaya hai; saath wale model (Whisper aadi)
   ki license alag padho. 4GB laptop GPU par fp16 chalne ka
   daava README me hai.
8. **OpenTalker/SadTalker** — ~14,200 taare, Apache-2.0
   (third-party hisse alag). Ek photo + awaaz se bolta
   chehra; par Jun 2024 se update band — purana, pehla
   chunav nahi.
9. **Mana list:** Wav2Lip (non-commercial license), face-swap
   repo, watermark hatane wale tool, kisi asal insaan ke
   photo par identity model chalana, bina license padhe
   weights download karna, API key/login kisi repo ko dena.

## Jaanch list — publish se pehle
- Pehla aur aakhri shot sheet ke saath rakho: chehra wahi?
  baal wahi? pehchan nishan hai? kapde ke rang wahi?
  hamesha-wali cheez dikhi? kabhi-nahi wali cheez to nahi aayi?
- Haath/ungli, kaan, daant, chashma — zoom karke dekho.
- Awaaz wahi saved voice hai? raftaar/bhaav pichhli video
  jaisa? honth awaaz ke saath hain?
- AI label laga hai (account + post)? Sponsor hai to wo
  label bhi? Kisi asal insaan jaisa to nahi lag raha?
- Bhatka clip kaata/dobara banaya, ya "chal jayega" karke
  chhoda? Dusra wala kabhi nahi — kaam-chalau mana hai.
- ANKIT ko saaf batao: kaun sa tool, kitne clip bane, kitne
  bhatke aur kaate, kya jaancha. "Perfect hai" apne mann se
  kabhi mat kaho.

## Baaki sach
- Ye padh kar seekha hai, haath se test nahi — Feb 2027
  persona ki pehli 10 reel par reference/keyframe/awaaz ke
  number pakke honge.
- Tool ke feature/limit/keemat badalte rehte hain — Jan 2027
  last week policy ke saath dobara jaancho.
- GPU aaye to LoRA wala raasta khulega; tab tak reference +
  fixed block + keyframe hi hamara tareeka hai.
