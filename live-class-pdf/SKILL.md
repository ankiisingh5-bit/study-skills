---
name: live-class-pdf
description: Live class ya webinar sunte hue saath-saath notes banana aur class khatam hote hi poori class ki achhi PDF taiyaar karna — screen par dikhi cheez, sawal-jawab, niyam aur dates ke saath, Hindi+English me. Jab bhi ANKIT bole class ki PDF banao ya live notes chahiye tab use karo.
---

# Live Class se PDF Banana

## Kab use karein
Jab ANKIT bole "class ki PDF banao", "live banao", ya koi webinar/class sunni ho aur uska poora nichod ek file me chahiye ho. Ye skill apne aap me poori hai: class join karna, mic-camera band rakhna, chat me sawal poochhna, live notes banana aur class khatam hote hi PDF taiyaar karna — sab isi skill se hoga.

## Sach pehle (seema)
- Live sunte hue PDF ka dhaancha saath-saath banta hai, final PDF class khatam hone ke turant baad banti hai. Beech class me "PDF taiyaar hai" kabhi mat bolo.
- Jo suna/dikha wahi likho. Jo choot gaya (der se join, awaaz kati, screen nahi dikhi) wo PDF me saaf likho "ye hissa choota" — andaze se bharna sabse badi galti hai.
- Bina bataye recording kabhi nahi. Host recording de to usi se jaanch karo; na de to notes hi saboot hain.
- Teacher/host ki slide, file ya awaaz copy karke PDF me mat chipkao. Apne shabdon me nichod banao. Screenshot sirf ANKIT ke apne padhne ke liye, bahar baantna nahi.

## Class join karna
1. Class ka time, naam aur join link pehle se ready rakho, join ki taiyaari 2 minute pehle shuru karo taaki shuru ka hissa na choote.
2. ANKIT ko pehle batao class kab hai, camera-mic chahiye ya nahi. Live camera/mic wali class me bina bataye kabhi mat bithao.
3. Join karte samay mic-camera ki permission maange to "Continue without microphone and camera" chuno. Join hote hi check karo Audio aur Video dono band dikhne chahiye.
4. Samajh na aaye to chat me type karke poochho, mic mat kholo. Khaas poochho: recording milegi ya nahi, class choot jaye to dikkat hai kya, koi last date hai kya.
5. Class ke bahane koi interview, test ya task shuru mat karo.

## Class se pehle (dhaancha taiyaar)
1. PDF ka khaaka pehle bana lo: cover (class ka naam, tareekh, host, samay), phir hisse — aaj kya sikha, main baatein, niyam/dates, sawal-jawab, aage kya karna hai, choota hua hissa.
2. ANKIT ke sawal list me rakho, har sawal ke neeche jawab ki khaali jagah. Class me jawab mile to wahi bharo, na mile to "jawab nahi mila" likho.
3. Note file khuli rakho jisme samay ke saath point likhte jao (jaise 10:42 — interview English me). Samay likhne se baad me kram galat nahi hota.

## Class ke dauraan (live notes)
1. Sunte hue chhote point likho, poora vaakya nahi. Pehle pakdo, sajana baad me.
2. Screen par dikhi cheez alag se note karo: slide ka title, table ke number, naam, date, link. Screen wali baat aur boli hui baat alag rakho, dono milao mat.
3. Number, date, paisa, last date — ye chaar cheez hamesha alag se pakki likho aur dobara sun kar jaancho. Galat number poori PDF bigaad deta hai.
4. Sawal-jawab wala hissa: kisne poochha (ANKIT ka sawal ya kisi aur ka), jawab kya mila. Dusre ke sawal se mili jaankari bhi kaam ki hoti hai, use alag nishaan se rakho.
5. Samajh na aaye to usi samay chat me type karke poochho (mic band). Jawab ka intezaar karte hue aage ke point likhte raho, class rukti nahi.
6. Har 10-15 minute me notes ek nazar dekho: koi hissa choota to nishaan lagao, taaki baad me recording/host se poochh sako.

## Class khatam hote hi (PDF banana)
1. Notes ko kram me sajao: pehle main baatein, phir niyam/dates ki table, phir sawal-jawab, phir aage ke kaam ki list, aakhir me choota hua hissa aur recording milegi ya nahi.
2. Bhasha: Hindi+English dono. Heading Hindi me, uske neeche English line. Mushkil English shabd ka matlab saath me asaan Hindi me. ANKIT ko bina dusri file khole samajh aana chahiye.
3. PDF banane ka tareeka: HTML + WeasyPrint, font Noto Sans Devanagari. Hindi ke liye ReportLab kabhi nahi — matra toot jaati hai.
4. Sajawat: rang-birange numbered box, saaf heading, table jahan number hon, "Yaad rakhen" aur "Galti wala hissa" (trap) alag box me. Line-height ~1.75, khaali jagah poori, crammed kabhi nahi.
5. Cover par sach likho: class ka naam, tareekh-samay, host, kitna hissa suna (poora ya kitna choota), recording hai ya nahi.

## Jaanch (bhejne se pehle, har baar)
1. PDF ke har page ko tasveer bana kar aankh se dekho: Hindi matra sahi hai, heading kati nahi, box phata nahi, number table me sahi baithe hain.
2. Number/date/paisa notes se mila kar jaancho. Ek bhi shak ho to host/recording se pakka karo, warna "pakka nahi" likho.
3. Duplicate point, aadha vaakya, khaali heading — sab saaf karo.
4. ANKIT ko PDF ke saath plain shabdon me batao: isme kya hai, kya choota, aage kya karna hai. Bina samjhaye file mat bhejo.

## Recording mile to
1. Recording ki awaaz ko likhne me badalna (transcription) sirf jaanch ke liye: choote hisse bharo, number pakke karo.
2. Transcript ko jyon-ka-tyon PDF me mat daalo — wo kachcha hota hai, galtiyan hoti hain. Nichod apne shabdon me hi rahega.
3. Recording kisi bahar wale tool/site par upload mat karo bina ANKIT ki haan ke. Private class ki baat bahar nahi jaati.

## Kaam aane wale auzaar (licence jaanch 25 Dec 2026, kuch install nahi)
- WeasyPrint (BSD-3) — HTML se PDF, hamara pakka raasta, Hindi matra sahi aati hai.
- faster-whisper (MIT) / whisper.cpp (MIT) — recording ki awaaz likhne me, Hindi chalta hai, chhota model kamzor hota hai, naam-number jaanchna padega.
- Tesseract (Apache-2.0) / EasyOCR (Apache-2.0) — screen/slide ki tasveer se text nikaalna, Hindi (Devanagari) dono me hai, matra jaanch zaroori.
- Docling (MIT) / MarkItDown (MIT) — mili hui file (PDF/Word/PPT) ko saaf text me badalna, notes sajane ke liye.
- Pandoc (GPL-2.0-or-later) / Typst (Apache-2.0) — dusre format ki PDF/e-book, Typst me Hindi matra test baaki.
- Niyam: auzaar tabhi chalao jab ANKIT haan bole, licence istemaal ke din dobara check karo, model ki licence code se alag ho sakti hai.

## Niyam (kabhi mat todo)
- Jo nahi suna wo suna hua mat likho. Coverage sach, hamesha.
- Host/teacher ki file, slide, awaaz copy karke mat baanto. Nichod apne shabdon me.
- Private/family/trading baat class PDF me kabhi nahi.
- PDF bhejne se pehle har page aankh se jaancho. Bina jaanchi PDF ANKIT ki izzat ka sawal hai.
