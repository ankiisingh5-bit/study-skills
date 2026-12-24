---
name: real-background
description: 'Video ka background aur 360 degree mahaul bilkul real banana — jagah ki consistency, depth/parallax, roshni-parchhai-reflection, camera ghumna, hawa-paani-bheed ki harkat, equirectangular seam/pole. Use when AI video/reel ka background banana ya theek karna ho, camera move par deewaar tedhi/background chipka lage, ya asal 360 video/panorama banana ho. Do not use kisi ki jagah/ghar ki nakal bina ijazat, watermark hatane, AI label chhupane ya paid tool kharidne ke liye. Character ke liye ai-character + realistic-human, edit ke liye video-editing skill saath padho.'
---

# Real Background Skill — background aur 360 mahaul real

## Sach pehle (kadwa, pakka)
- Background tasveer nahi, **jagah** hai. Real tab lagta hai jab
  har cheez apni jagah par rahe: camera ghume to paas ki cheez
  zyada hile, door ki kam; roshni ek disha se aaye; parchhai
  usi ke ulta gire; character ke pair zameen par tikein.
  Ek bhi toota to background "chipkaya hua" lagta hai.
- AI video model ke paas asal 3D jagah nahi hoti — wo 2D
  pattern se andaza lagata hai. Isliye camera ghumte hi
  deewaar rubber jaisi tedhi, building khichti, board ke
  akshar badalte hain. Ye prompt ki galti nahi, geometry
  ki seema hai. Ilaaj: kam maango, ya jagah ko asal me
  banao (plate/depth/3D — neeche raaste).
- **Do alag kaam, pehle tay karo:**
  1. **Normal video (reel/short) ka background** — camera
     ghumne par mahaul real lage. Darshak frame ke andar
     dekhta hai.
  2. **Asal 360 video** — darshak khud ghuma kar har disha
     dekhta hai (YouTube 360/headset). Iska format, seam
     aur pole ka alag khel hai (neeche 360 hissa).
  Reel ke liye asal 360 banana aksar faltu hai; reel ko
  chahiye ghumte camera par tika hua mahaul.
- Jagah kalpanik ya ijazat wali ho. Kisi ke ghar/dukkan/
  pehchan wali jagah ki nakal bina ijazat nahi. **AI label
  kabhi mat chhupao** — account par bhi, har post par bhi.
  Brand-safe, free tools only, paid plan ANKIT ke saaf
  haan bina kabhi nahi. Watermark hatana mana.

## Environment bible — jagah pehle kagaz par
Character bible ki tarah jagah ki sheet banao, har clip me
wahi copy-paste karo, shabd badle to jagah badal jayegi:
- **Jagah:** kya hai (chhoti gali/cafe/baarish wala station),
  samay (subah/shaam/raat), mausam, hawa ki disha.
- **Naksha (top-down socho):** character kahan khada hai,
  camera kahan hai, khidki/darwaza/roshni kahan hai, peeche
  kya-kya hai kis doori par. Camera ghumega to kya dikhega,
  pehle se tay — model ko andaza mat lagane do.
- **Pehchan nishan (2-3 hi):** ek laal board, ek ped, ek
  khidki — zyada bheed = zyada flicker. Nishan har clip me
  wahi jagah, wahi rang.
- **Roshni:** ek mukhya source, disha (baayein upar se),
  rang garam/thanda, kitni tez. Ye line har prompt me wahi.
- **Rang/material:** deewaar, zameen, kapda — 3-4 rang pakke.
  Geeli zameen hai to reflection bhi likho.
- **Kabhi-nahi list:** board par padhne wala text (akshar
  bigdenge), bheed ke chehre paas se, aaina me character,
  ghadi par samay — ye sabse pehle pakde jaate hain.

## Depth — teen parat, yahi parallax hai
- **Foreground:** camera ke paas ki cheez (patta, khamba,
  mez ka kinara) halki dhundhli, frame ke kinare se guzre.
  Yahi sabse sasta "jagah asal hai" saboot hai.
- **Midground:** character aur uske aas-paas ki cheezein —
  yahi focus me, yahi sabse saaf.
- **Background:** door ki deewaar/imaarat/aasmaan — halka
  dhundhla (shallow depth of field), kam detail. Dhundhla
  background flicker bhi kam karta hai, model ko kam
  banana padta hai.
- **Parallax ka niyam:** camera side ghume to paas ki cheez
  frame me zyada khisakti hai, door ki kam. Teeno parat ek
  saath ek jitna khiskein = chipki hui tasveer, turant
  pakda jata hai. Prompt me parat alag-alag naam se likho:
  "foreground leaves blurred, subject midground, distant
  buildings soft out of focus".
- Seedhi lakeer wali jagah (kamra, gali, imaarat) sabse
  kathin hai — tedhaapan turant dikhta hai. Ped, baadal,
  kheth, paani jaisi organic jagah galti chhupa leti hai.
  Pehli reel organic jagah par rakho.

## Camera ghumna — kam maango, sahi maango
- **Ek clip = ek camera move.** Push-in (aage badhna) sabse
  surakshit, halka pan beech ka, side track aur poora
  orbit (character ke chaaron or ghumna) sabse kathin —
  model ko chhupi hui jagah invent karni padti hai.
- Move chhota aur dheema rakho. Zyada ghumaya = zyada nayi
  jagah invent = zyada tedhaapan. 5-8 second me halka sa
  ghumna hi kaafi hai.
- **Ek samay par ek harkat:** ya camera ghume (background
  tika rakho), ya mahaul hile (baarish/hawa, camera tika).
  Dono ek saath manga to flicker pakka.
- Lens likho: lamba lens (85mm jaisa) peeche ki jagah ko
  dabata hai, tedhaapan chhupata hai. Chauda lens (wide)
  kinare khinchta hai, galti dikhata hai. Reel ke liye
  35-85mm wali bhasha surakshit hai.
- Horizon seedha rakho. Camera jhuka to poori duniya jhuki
  lagti hai, darshak ko chakkar jaisa lagta hai.
- Motion blur halka rakho — ghumte waqt kinare thode
  dhundhle hon to asal camera lagta hai, har frame pin-
  sharp ho to game lagta hai.

## Roshni, parchhai, reflection — character ko jagah me bithao
- **Ek mukhya roshni, ek disha.** Character ke chehre par
  roshni baayein se hai to background ki parchhai bhi usi
  hisaab se gire. Do suraj = nakli, turant pakda jata hai.
- **Sampark parchhai (contact shadow):** pairon ke neeche
  gehri chhoti parchhai. Ye nahi to character hawa me
  tairta lagta hai, chahe sab sahi ho. Mez/kursi ke neeche
  bhi wahi.
- **Cast parchhai:** lambi parchhai roshni ke ulta, kinara
  doori ke saath naram. Dopahar = chhoti parchhai, shaam =
  lambi. Samay aur parchhai ka mel pakka rakho.
- **Rang ka asar (color bleed):** hari deewaar ke paas
  chehre par halki hari jhalak, garam lamp ke paas garam
  jhalak. Character par background ka rang bilkul na aaye
  to wo kata hua sticker lagta hai.
- **Reflection:** geeli sadak, sheesha, paani me ulta
  aks — roshni ke source ke seedh me. Reflection hai par
  character ka aks nahi, ya aks galat disha me — dono
  nakli. Mushkil ho to geeli zameen hi mat rakho.
- **Exposure/white balance ek:** character zyada chamke aur
  background feeka, ya ulta — alag camera se kata lagta
  hai. Aakhir me poori frame par ek halka grain/grade
  lagao, dono ek ho jate hain (video-editing skill).
- Focus ek jagah: character saaf to usi doori ki cheezein
  saaf, aage-peeche dhundhli. Sab kuch pin-sharp = nakli.

## Mahaul ki harkat — zinda jagah, par niyam se
- Hawa ek disha se: baal, kapda, ped, parda, dhuaan — sab
  ek hi taraf jhukein. Ek idhar ek udhar = nakli.
- Baarish: boondein, zameen par chheente, geeli chamak —
  teeno saath. Sirf boondein girti hon aur zameen sookhi
  ho to pakda jata hai.
- Paani/aag/dhuaan sabse zyada morph hota hai — chhota
  rakho, peeche rakho, dhundhla rakho.
- Bheed: door, dhundhli, peeth dikhe to behtar. Paas ke
  chehre badalte rehte hain. Bheed ka chalna ek disha me,
  pair zameen par tikein — phisalte pair turant pakde
  jaate hain.
- Board/text/ghadi/number plate: model akshar nahi likh
  sakta, har frame me badlenge. Ya to text rakho hi mat,
  ya baad me edit me saaf text chipkao.

## Flicker aur morph — sabse badi bimari, ilaaj kram se
1. Background ko ek chhoti line me band karo: "soft blurred
   cafe interior, warm window light" — lambi soochi
   (bheed+board+baarish+neon) flicker bulati hai.
2. Ek harkat ka niyam (upar) — camera ya mahaul, ek hi.
3. Still keyframe pehle approve karke image-to-video karo;
   pehla aur aakhri frame dono diye ja sakein to aur tika.
4. Motion amount kam rakho; zyada motion = zyada badlaav.
5. Clip chhota rakho, cut se jodo. Lamba ek hi clip
   kheenchne se jagah dheere-dheere badal jati hai
   (extend/chain me drift pakka aata hai).
6. Phir bhi bigde to jagah badlo — organic, dhundhli,
   kam seedhi lakeer wali. Zid mat karo, shot badlo.

## Raaste — kaam ke hisaab se chuno
1. **AI clip seedha (sabse aasan):** upar ke niyam, chhota
   move, dhundhla background. Reel ke liye aksar kaafi.
2. **Plate + character alag (zyada pakka):** background ki
   still/video plate pehle banao, character alag banao,
   edit me jodo. Roshni/parchhai/grain haath se milao.
   Jagah har clip me bilkul wahi rahegi.
3. **2.5D depth parallax:** ek still jagah ki depth map
   bana kar parat alag karo, camera halka ghumao — paas-
   door asal hisaab se khiskega. Chhota move hi chalega,
   zyada ghumaya to kinare phatenge (chhupi jagah nahi hai).
4. **3D jagah (Blender/splat):** jagah asal 3D me banao ya
   photo se Gaussian splat banao, camera kahin bhi ghumao,
   roshni-parchhai asal physics se. Sabse pakka, sabse
   bhaari — GPU aur samay chahiye, abhi seekh hi hai.
5. **Asal 360 (neeche):** darshak ghumaye, tabhi.

## Asal 360 — equirectangular ka khel
- **Format:** 2:1 chaudi tasveer (jaise 5760x2880) jo gole
  par lipat ti hai. Baaya kinara aur daaya kinara asal me
  ek hi jagah hai — wahi **seam** hai, sabse pehle wahi
  pakda jata hai. Seam ko sabse boring disha (khaali
  deewaar/aasmaan) par rakho, chehra/board seam par kabhi
  nahi. Tasveer ko ghuma (offset) kar seam wahan le jao.
- **Pole (zenith upar, nadir neeche):** upar-neeche ki
  tasveer khinch kar smear ho jati hai. Aasmaan/chhat aur
  zameen saada rakho, wahan text/logo/chehra kabhi nahi.
  Neeche ka kaala gaddha (tripod wali jagah) sabse aam
  galti hai — zameen ka patch bharo.
- **Horizon beech me, bilkul seedha.** Thoda jhuka 360
  headset me chakkar deta hai. Khade khambe/darwaze seedhe
  dikhne chahiye, do disha me jaancho.
- **Resolution ka sach:** 4K 360 me darshak ek samay par
  uska chhota hissa dekhta hai — asal me ~1K jaisa dikhta
  hai. 5.7K-8K master rakho, bareek text 360 me padha hi
  nahi jayega, rakho hi mat.
- **Banana:** pehle 360 still panorama approve karo (seam/
  pole/horizon jaanch), phir harkat. AI se bane panorama
  me seam par cheez kat ti hai — kinare mila kar dekho,
  zaroorat ho to cubemap ke 6 hisso me baant kar theek
  karke wapas jodo (FFmpeg v360).
- **360 me chalna alag baat hai:** panorama gole par chipki
  tasveer hai — sir ghumega, aage badhna nahi hoga. Aage
  badhne wala mahaul chahiye to depth/3D/splat lagega,
  sirf panorama se vaada mat karo.
- Export par spherical metadata pakka lagao, warna player
  use aam chaudi video samjhega. Awaaz bhi disha wali
  (spatial) ho to asal lagta hai, par pehle tasveer pakki.

## GitHub repository jaanch (24 Dec 2026, kuch install nahi)
1. **mpetroff/pannellum** — ~4,952 taare, MIT, 2026 me bhi
   update. Web par 360 panorama dekhne/jaanchne ka halka
   viewer. Seam/pole jaanch ke kaam ka. Example tasveer ka
   license alag (CC BY-SA) — code MIT, tasveer apni rakho.
2. **google/marzipano** — ~2,256 taare, Apache-2.0, par
   repo **archived** (band) hai. Naye kaam me mat lagao,
   sirf padhna hai.
3. **FFmpeg (v360 filter)** — LGPL/GPL build ke hisaab se.
   Equirect ↔ cubemap ↔ flat view badalna, yaw/pitch ghumana.
   Cubic/lanczos interpolation rakho, linear par seam dikhta
   hai. Spherical metadata FFmpeg nahi likhta — alag se
   lagana padega, ye seema pakki yaad rakho.
4. **DepthAnything/Depth-Anything-V2** — Small model
   Apache-2.0 (kamai me chalega), Base/Large/Giant
   CC BY-NC (**kamai me mana**). 2.5D parallax ki depth
   map ke liye Small hi. Size dekh kar license — yahi jaal.
5. **prs-eth/Marigold** — code Apache-2.0, weights RAIL++-M
   sharton ke saath. Depth kinare saaf par dheema; still
   ke liye, har frame ke liye nahi. Shartein padhe bina
   kamai me nahi.
6. **colmap/colmap** — BSD-3, taaza (4.x, 2026). Photo se
   camera ki jagah aur 3D dhancha nikaalta hai — splat/
   NeRF ki neev. CPU par chal sakta hai, samay lega.
7. **nerfstudio-project/nerfstudio + gsplat** — dono
   Apache-2.0, gsplat ~6,119 taare. Photo/video se asal
   3D jagah (Gaussian splat), camera kahin bhi ghumao.
   CUDA GPU chahiye — hamare paas abhi nahi, seekh hai.
   Asal INRIA gaussian-splatting ka license sakht hai,
   gsplat wala raasta saaf hai.
8. **Mana list:** bina license HDRI/texture pack utha kar
   kamai me lagana, kisi ki jagah ke 360 photo apne naam
   se, watermark hatana, archived viewer par naya system,
   NC model (Depth Anything bade size) kamai wale kaam me.

## Jaanch list — bhejne se pehle har clip
- [ ] Camera ghumne par paas ki cheez zyada, door ki kam
      khiski? Teeno parat chipki to nahi?
- [ ] Deewaar/imaarat ki seedhi lakeer tedhi to nahi hui?
- [ ] Ek hi roshni disha? Parchhai usi ke ulta, samay se mel?
- [ ] Pairon ke neeche sampark parchhai hai? Character
      tair to nahi raha?
- [ ] Character par background ke rang ki jhalak hai?
      Exposure dono ka ek hai?
- [ ] Board/text/chehre frame-dar-frame badal to nahi rahe?
- [ ] Hawa/baal/kapda/ped ek disha me hain?
- [ ] Horizon seedha hai? Focus ek doori par hai?
- [ ] 360 ho to: seam boring disha par, pole saada,
      neeche gaddha nahi, metadata laga?
- [ ] AI label account + post par hai? Jagah kalpanik/
      ijazat wali hai?

## Baaki sach
- Ye padh kar seekha hai, haath se test nahi. Feb 2027
  persona ki pehli reel par plate/depth/parallax ke number
  pakke honge. GPU nahi hai, isliye splat/NeRF abhi chalana
  nahi, sirf seekh hai. Jan 2027 last week tool feature aur
  AI label policy dobara jaanchna.
