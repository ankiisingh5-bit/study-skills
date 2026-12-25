---
name: youtube-class-pdf
description: YouTube ya kahin ki bhi recorded class/video ko sun-padh kar poori class ki achhi PDF banana — transcript nikaalna, teacher ke kram me nichod apne shabdon me, Hindi+English, jaanch karke dena. Jab bhi ANKIT bole is class/video ki PDF chahiye tab use karo.
---

# YouTube Class se PDF Banana

## Kab use karein
Jab ANKIT koi YouTube class, recorded lecture, playlist ki ek video, ya kahin ki bhi class de aur bole "iski PDF banao", "poori class PDF me do", "turant banao". Ye skill apne aap me poori hai: transcript nikaalna, teacher ke kram me nichod banana, Hindi+English PDF taiyaar karna aur jaanch karke dena — sab isi skill se hoga.

## Sach pehle (seema)
- Teacher ne jaise padhaya, usi kram aur usi gehrai me nichod banege — par shabdon me apna hoga. Teacher ki boli hui line jyon-ki-tyon, unki slide, unki file, unka thumbnail PDF me copy karke nahi chipkega. Ditto matlab kram aur baat ditto, copy-paste nahi.
- Video ki lambai ke hisaab se samay lagega. Chhoti class (30-45 minute) ki PDF turant usi baithak me; lambi class (2-3 ghante) ko hisson me baant kar batao kitna samay lagega, jhoothi "2 minute" wali baat kabhi nahi.
- Transcript kachcha hota hai: naam, number, date, angrezi shabd galat sun sakta hai. Jo pakka na ho use video ke us hisse ko dobara sun kar jaancho, phir bhi shak ho to PDF me "pakka nahi" likho.
- Paid batch ki class, login ke peeche ki class, ya dusre ki private video — ANKIT ke apne padhne ke liye nichod ban sakta hai, par wo PDF bahar baantna, bechna ya public daalna kabhi nahi. Teacher ki mehnat ki chori nahi hogi.

## Class milte hi (pehle 5 minute)
1. Video ka naam, teacher/channel, tareekh, lambai aur link note karo. Ye cover par aayega.
2. Dekho transcript/caption hai ya nahi. Hindi caption, English caption, auto-caption — jo hai uski quality pehle 2 minute se jaancho. Auto-caption Hindi me aksar galat hota hai, bharosa aankh band karke nahi.
3. Class ka dhaancha pehle banao: teacher kis kram me padha raha hai (parichay, main vishay ke hisse, misaal, sawal, aakhir me revision/homework). Video ke chapters/timestamp hon to unhi se hisse banao.
4. ANKIT ne koi khaas hissa bola ho ("sirf ye topic", "poori class") to wahi seema rakho, apne mann se chhota-bada mat karo.

## Transcript nikaalna (raaste, kram se)
1. Pehle video ka apna transcript/caption — sabse tez raasta, bina kuch download kiye.
2. Caption na ho ya bahut galat ho to awaaz ko likhne me badalna (transcription), Hindi bhasha chun kar. Chhota model tez par kamzor, naam-number jaanchna padega.
3. Screen par board/slide dikhe to us hisse ke number, table, diagram ki baat alag se note karo — sirf awaaz se board wali baat choot jaati hai.
4. Transcript ko samay (timestamp) ke saath rakho. Har main baat ke saath video ka samay likho (jaise 12:40) taaki ANKIT chahe to wahi hissa dobara dekh sake aur jaanch asaan ho.

## Nichod banana (teacher ke kram me)
1. Kram teacher wala hi rakho: jis order me padhaya, PDF me wahi order. Apne mann se aage-peeche karne se class ka pravah toot jata hai aur ANKIT confuse hota hai.
2. Har hisse me: heading, teacher ki main baat apne shabdon me, misaal jo teacher ne di (apne shabdon me), aur "Yaad rakhen" box me ek line ka nichod.
3. Number, date, formula, naam — alag table/box me pakke likho aur transcript ke samay se mila kar jaancho.
4. Teacher ne galti ki ho ya purani jaankari di ho to chup mat raho: PDF me alag se likho "yahan sudhaar hai" aur sahi baat saboot ke saath. ANKIT ko galat ratna nahi hai.
5. Class ke aakhir wala hissa (revision, homework, agli class ka ishara) alag hisse me rakho — ye ANKIT ke aage ke kaam ki list hai.
6. Bhasha Hindi+English dono: heading Hindi me, neeche English line, mushkil shabd ka matlab asaan Hindi me. Exam wali class ho to shabd wahi rakho jo paper me aata hai.

## PDF banana aur jaanch
1. Tareeka: HTML + WeasyPrint, font Noto Sans Devanagari, Hindi ke liye ReportLab kabhi nahi — matra toot jaati hai.
2. Sajawat: rang-birange numbered box, saaf heading, table jahan number hon, "Yaad rakhen" aur "Galti wala hissa" (trap) alag box, line-height ~1.75, crammed kabhi nahi.
3. Cover par sach: class ka naam, teacher/channel, tareekh, video lambai, link, transcript se bani ya sun kar bani, koi hissa choota ho to wo bhi.
4. Bhejne se pehle har page tasveer bana kar aankh se dekho: matra sahi, heading kati nahi, number sahi, duplicate nahi.
5. ANKIT ko PDF ke saath plain shabdon me batao: isme kya hai, kya choota, kitna samay laga. Bina samjhaye file mat bhejo.

## Playlist / lambi class ho to
1. Ek video = ek PDF, naam me kram number (Class 01, Class 02) taaki filein gum na hon.
2. Har PDF ke aakhir me agli class se jod wali ek line: aaj kahan ruke, agli class kahan se shuru hogi.
3. Poori playlist ka ek index page banao: kaun si class ho gayi, kaun si baaki, har ek ki PDF kahan hai. Coverage sach, hamesha.

## Kaam aane wale auzaar (licence jaanch 25 Dec 2026, kuch install nahi)
- youtube-transcript-api (MIT) — video ka caption/transcript nikaalna, bina key ke, tez raasta.
- yt-dlp (Unlicense) — video ki jaankari, caption file, zaroorat par audio nikaalna. Chetaavni: YouTube se download uski sharton ke khilaf ja sakta hai, isliye pehle caption wala raasta, download sirf ANKIT ki haan aur apne padhne ke liye, baantna kabhi nahi.
- faster-whisper (MIT) / whisper.cpp (MIT) — caption na ho to awaaz likhne me, Hindi chalta hai, naam-number jaanch zaroori.
- Tesseract (Apache-2.0) / EasyOCR (Apache-2.0) — board/slide ki tasveer se text, Devanagari dono me, matra jaanch zaroori.
- WeasyPrint (BSD-3) — HTML se PDF, hamara pakka raasta.
- Niyam: auzaar tabhi chalao jab ANKIT haan bole, licence istemaal ke din dobara check karo, model ki licence code se alag ho sakti hai, private/paid class bahar ke tool par upload kabhi nahi.

## Niyam (kabhi mat todo)
- Teacher ki file, slide, awaaz, line copy karke mat baanto. Nichod apne shabdon me, kram teacher wala.
- Jo nahi suna/padha wo suna hua mat likho. Coverage sach, hamesha.
- Paid/private class ki PDF sirf ANKIT ke padhne ke liye, bahar kabhi nahi.
- PDF bhejne se pehle har page aankh se jaancho.
