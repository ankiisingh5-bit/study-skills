---
name: study-video
description: 'Study ya kahani video natural Hindi voice me dost samjhane wali bol-chaal ke saath. Use when day-wise portion ka video, kahani video ya samjhane wala video banana ho. Do not use zyada slow voice ke saath kabhi.'
---

# Study Video Skill

## Kaam
Day-wise portion ka video — slide par Hindi + English, awaaz me dost
aaram se samjha raha ho waisi bol-chaal. Kahani video bhi isi tareeke se.

## Voice (pakki)
- edge-tts free voice hi-IN-MadhurNeural. Free hai, seema khatm nahi hoti.
- Raftaar normal insaan jaisi, reference video (day01-ga-video-v2) jaisi.
  Zyada slow KABHI nahi — slow karne par student ne turant pakda tha.
  Zyada se zyada 3% dheemi; shak ho to normal ya halki tez rakho.
- Script bol-chaal me, chhote vakya. Vakya-vakya alag awaaz banao,
  beech me 200ms rukna, hisse ke beech 700ms — ek-sur robot awaaz nahi.
- Script Devanagari me do, Roman Hindi me nahi. edge-tts me SSML nahi
  chalta; sirf rate/pitch/volume badlo, negative value = ke saath.
- Sach hamesha batao: awaaz machine ki hai, kisi asli insaan ki nahi.
  Kisi ki awaaz bina uski saaf marzi ke copy kabhi nahi; teacher ki
  awaaz bilkul nahi. Apni awaaz ka sample mile tab bhi bahar upload
  bina saaf haan ke nahi.

## Slide aur tasveer
- 1280x720, navy slide, Hindi ke neeche English line, dono bhasha pakki.
- Matra sahi shaping se (PIL RAQM layout ya HTML render). Frame nikaal
  kar khud dekho — tooti matra wala video delivery kabhi nahi.
- Scene ki lambai awaaz se naapo (ffprobe), andaaze se nahi.
- Tasveer ko chalti lagane ke liye Ken Burns zoom dheere (100% se
  105-115%), pehle badi scale karo warna zoom kaanpta hai.
- Caption jalao to Noto Sans Devanagari font pakka rakho, warna Hindi
  tootegi. Awaaz loudnorm se barabar, export H.264/AAC +faststart.

## Kahani / animated video
- Photo-slideshow aur chalti-phirti animation alag cheezein hain —
  student ko saaf batao kaun si ban rahi hai.
- Animation me chalna-firna, bhaav, awaaz sab real lage; intro movie
  type aur aakhir me credit tabhi jab maanga jaye.
- Romantic kahani chalegi, explicit/sexy content kabhi nahi.
- Kisi asli ladki/rishtedaar ka chehra copy karke character mat banao.

## Jaanch
1. Frame nikaal kar matra aur English line dekho.
2. Awaaz suno — raftaar normal hai ya slow pad gayi.
3. Samay, size batao. Voice reference se mili ya nahi, student se
   pakka karwao, apne mann se perfect mat kaho.
