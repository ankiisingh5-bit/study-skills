---
name: ai-marketing-automation
description: 'AI marketing automation service chhote business ke liye — WhatsApp Business + Meta Business AI setup, lead pakadna + follow-up (Sheet/Apps Script, Activepieces, n8n), appointment/reminder, ek inbox (Chatwoot), content/review madad, mahina report. Use when client ke liye lead/jawab/follow-up system banana ho, automation tool chunna ho, ya ye service bechni ho. Do not use bulk spam, kharidi list par prachar, nakli review, ya unofficial WhatsApp library se client ka number chalane ke liye.'
---

# AI Marketing Automation Skill — chhote business ka system

## Sach pehle
Chhote business ko "AI" nahi chahiye, use chahiye: enquiry
ka turant jawab, chup lead ko follow-up, appointment ki
yaad, aur mahine ke aakhir me saaf hisaab. Automation
wahi becho jo ye chaar kaam kare. Tool baad me, kaam
pehle. Shuruaat muft raaste se — client ka kharcha shunya
ho to haan aasani se milti hai.

## Service ke hisse (free se shuru)
1. **WhatsApp jawab setup (pehla package):** muft
   WhatsApp Business app + Meta Business AI (May 2026 se
   India chhote business ke liye app ke andar — profile/
   catalogue se jawab, lead pakadna, appointment).
   Catalogue, greeting/away message, quick reply set
   karo. Client kharcha ₹0, hamari fees setup ki.
2. **Lead pakadna + follow-up:** website form/WhatsApp
   enquiry Google Sheet me apne aap aaye, tag lage, chup
   lead ko samay par follow-up jaye, malik ko roz ki
   soochi mile. Free raasta: Google Forms/Sheets + Apps
   Script, ya Activepieces free seema. Bada kaam ho to
   self-host n8n — server kharcha client ka (~₹900-1,200/
   mahina andaaza, Dec 2026), likhit haan ke baad hi.
3. **Appointment/reminder:** clinic/coaching ke liye
   booking, yaad-dihani, no-show kam karna.
4. **Ek inbox:** WhatsApp/Instagram/email ke jawab ek
   jagah — Chatwoot (core MIT) tab jab client ka kaam
   aur server kharcha dono ho; chhoti dukaan ke liye
   pehle din se bhaari hai.
5. **Content madad:** Canva free + draft se hafte ke
   post/status, review maangne ka message, offer ka
   prachar sirf unko jinhone haan kaha ho (opt-in).
6. **Mahina report ek page:** kitni enquiry, kitne jawab
   samay par, kitne review, kitne appointment. Bina
   report ke mahina fees nahi tikti.

## Rate ka sach (Dec 2026 jaanch, andaaze — guarantee nahi)
- Freelancer package: ₹15,000 (lead Sheet + ek follow-up)
  se ₹40,000 (AI jawab bot), custom ₹75,000 se upar dikhe.
- WhatsApp API wale tool ₹999-2,999/mahina se shuru,
  marketing message ~₹0.86-1.09 prati, utility
  ~₹0.12-0.15. Isliye shuruaat muft app setup se; API
  wala bada kaam tab jab client ka kaam aur paisa dono ho.
- Koi tool client ke naam par uski haan bina nahi,
  kharcha pehle likhit me.

## Repository jaanch (24 Dec 2026, kuch install nahi)
- **n8n-io/n8n** — Sustainable Use Licence (fair-code,
  open source NAHI). Self-host muft; apne instance par
  client ke workflow bana-chala kar fees le sakte hain,
  shart: client workflow bana/badla na sake (editor
  access diya to commercial licence lagega). n8n ko
  service ki tarah bechna/white-label mana. `.ee.` file
  enterprise licence me hain, chhuo mat. Cloud paid hai.
  Lead/follow-up/report ke liye sabse bada naam, par
  server kharcha + dekh-bhaal client ki likhit haan se.
- **activepieces/activepieces** — core MIT, `ee` folder
  commercial licence. n8n ka halka MIT vikalp: lead aate
  hi jawab/CRM/malik ko khabar. Enterprise hisse (SSO,
  audit, embed) bina licence mat chalao.
- **chatwoot/chatwoot** — core MIT, `enterprise/` folder
  alag licence. WhatsApp/Instagram/email ek inbox;
  Captain AI/SSO/white-label paid hisse me hain. Self-host
  bhaari hai (server, update, backup) — chhote client ko
  pehle din mat do.
- **WhatsApp unofficial library — NAHI leni:** Baileys
  (MIT), whatsapp-web.js (Apache-2.0), WAHA (Apache-2.0).
  Licence muft hai par ye Meta ke official raaste nahi,
  WhatsApp niyam ke khilaf, number band hone ka khatra.
  Client ka number band hua to izzat aur kaam dono gaye.
  Raasta pakka: muft WhatsApp Business app + Meta
  Business AI; bada kaam official Cloud API se, client
  ke kharche par likhit haan se.
- Kram pakka: Sheets/Apps Script ya Activepieces free
  seema pehle → n8n self-host jab kharcha manzoor ho →
  Chatwoot jab jawab sambhalna asal dard bane. Licence
  har istemaal se pehle dobara check, khaas ee/enterprise
  folder.

## Pakki seema
- Kharidi list par bulk prachar kabhi nahi — number band
  hota hai, niyam ke khilaf hai. Sirf opt-in graahak.
- Nakli review kabhi nahi; asal graahak se maango.
- Graahak ka data client ka hai, hamare paas copy nahi.
- AI jawab me keemat/vaada wahi jo client ne likhit
  diya ho; atke to insaan ko handoff, andaza jawab nahi.
- Dost system banaye, ANKIT client se baat/check kare,
  paisa ANKIT ke naam. Client account/password hamare
  paas nahi, setup uske saamne/uske account me.
- Padhai pehle — pehla graahak exam ke baad, abhi seekh
  aur namuna test.

## Haath test baaki
Namuna dukaan par WhatsApp Business AI setup ka test,
Sheet + Apps Script lead follow-up ka chhota namuna,
Activepieces free seema me ek flow. Asal client exam
ke baad.
