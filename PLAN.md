# Uzbeki — ish rejasi

![Uzbeki](assets/brand/uzbeki-logo.jpg)

Bu Uzbeki coffee uchun **Membership, CRM, Loyalty, Partner Club va Inventory** platformasi.
Savdo va fiskal chek boshida tayyor sertifikatlangan POS orqali qilinadi. Uzbeki'ni boshqalardan ajratib turadigan qismni (Club) esa noldan o'zimiz quramiz.

---

## 1. Maqsad

- Barista hech narsani qo'lda yozmaydi: **QR skan qilinadi, member aniqlanadi va coffee ayiriladi.**
- Har bir sotuv inventorydan retsept bo'yicha ingredientlarni **avtomatik** ayiradi.
- Egasi har kuni bitta dashboard'da ko'radi: revenue, AOV, a'zolar, renewal, COGS, waste.
- Asosiy savolga javob beriladi: **qaysi membership pul olib kelyapti, qaysi biri marjani yeyapti.**

## 2. Ilovalar

| Ilova | Kim uchun | Format |
|---|---|---|
| **Barista App** | barista va kassir | PWA (planshet yoki telefon), QR skaner |
| **Uzbeki Club** | mijoz | PWA va Telegram Mini App: QR karta, balans, ballar, partnerlar |
| **Partner App** | partner bizneslar | yengil PWA: QR skan qilinadi, chegirma tasdiqlanadi |
| **Admin Dashboard** | egasi va menejer | veb: hisobotlar, menyu, retseptlar, inventory, tariflar |
| **Backend** | — | Supabase (Postgres, Auth, Edge Functions, Realtime) |

## 3. Texnik stek

- **Frontend:** Next.js va TypeScript, Tailwind. Monorepo: `apps/barista`, `apps/club`, `apps/partner`, `apps/admin`.
- **Backend:** Supabase. Postgres'da RLS ishlatiladi, biznes-mantiq Edge Functions'da bo'ladi: redeem, sale va renewal.
- **QR:** imzolangan va qisqa muddatli token (HMAC, 60 soniya), shunda skrinshotdan qayta foydalanib bo'lmaydi.
- **To'lovlar:** Payme, Click va Uzum (merchant API), subscription renewal uchun.
- **Fiskal chek:** tayyor POS yoki online-kassa bilan integratsiya. Bu qism noldan yozilmaydi.
- **Bildirishnomalar:** Telegram bot (renewal eslatmasi, tug'ilgan kun bonusi, nofaol mijozlarga xabar).
- **Dizayn:** logotipdagi qora-oq brend, keskin kursiv logotip, minimalistik UI.

## 4. Ma'lumotlar modeli (asosiy jadvallar)

```
customers        — id, ism, telefon, tug'ilgan kun, referral_code, referred_by
tiers            — Signature / Prestige / Platinum: narx, coffee soni, muddat, partner chegirmasi
memberships      — customer, tier, boshlanish, tugash, qolgan_coffee, auto_renew, status
redemptions      — membership, barista, filial, mahsulot, vaqt
products         — menyu: nomi, narxi, kategoriya
recipes          — product → ingredient, miqdor (g / ml / dona)
ingredients      — bean, sut, sirop, stakan, qopqoq, pastry...: birlik, tannarx
stock_movements  — kirim / sotuv / waste / inventarizatsiya (ingredient, miqdor, sabab)
suppliers        — yetkazib beruvchilar, purchase orders
orders, order_items — sotuvlar (POS'dan import yoki o'zimizning kassa)
loyalty_ledger   — ball kirim-chiqimi: sotuv, referral, streak, birthday, reward
partners, partner_redemptions — partner, chegirma %, kim, qachon tasdiqladi
staff, branches  — xodimlar, rollar, filiallar
```

Asosiy qoida: **har bir `order_item` yoki `redemption` `recipes` bo'yicha `stock_movements` jadvaliga avtomatik yozuv yaratadi.**

## 5. Bosqichlar

### Bosqich 0 — Tayyorgarlik (1 hafta)
- [ ] Tariflarni yakunlash: Signature, Prestige va Platinum uchun narx, coffee soni, muddat va partner chegirmasi
- [ ] Menyu va har bir ichimlikning retsepti (gramm va ml)
- [ ] POS tanlash: O'zbekistondagi variantlarni solishtirish (fiskal chek, API, narx)
- [ ] Payme yoki Click merchant shartnomasi
- [ ] Monorepo, Supabase loyihasi, CI va brend tokenlari

### Bosqich 1 — Membership MVP (2–3 hafta) ⭐ eng muhim
- [ ] Mijozni ro'yxatdan o'tkazish (telefon va OTP)
- [ ] Tarif sotib olish va qo'lda faollashtirish (admin)
- [ ] Club App: dinamik QR karta, qolgan coffee soni va muddat
- [ ] Barista App: QR skan qilinadi, "Prestige: 14 / 15 qoldi" ko'rsatiladi, redeem qilinadi
- [ ] Redeem tarixi, barista va filial bo'yicha log
- [ ] Ichki pilot: 20–30 ta member

### Bosqich 2 — CRM va Loyalty (2 hafta)
- [ ] Mijoz profili: tashriflar, o'rtacha chek, oxirgi tashrif, sevimli ichimlik
- [ ] Segmentlar: yangi, faol, xavf ostida (14+ kun kelmagan), nofaol
- [ ] Ballar, referral kodi, streak va tug'ilgan kun bonusi
- [ ] Telegram bot orqali eslatmalar

### Bosqich 3 — Inventory (2 hafta)
- [ ] Ingredientlar, tannarx, yetkazib beruvchilar
- [ ] Retsept bo'yicha avtomatik ayirish
- [ ] Waste kiritish va inventarizatsiya (farqni ko'rsatish)
- [ ] Kam qolgan mahsulot haqida ogohlantirish

### Bosqich 4 — Partner Club (1–2 hafta)
- [ ] Partner kabineti va chegirma qoidalari (tarif bo'yicha %)
- [ ] Partner QR skan qiladi va tasdiqlaydi. Bu log'ga yoziladi, partnerga statistika ko'rsatiladi
- [ ] Club App'da partnerlar ro'yxati

### Bosqich 5 — Dashboard va to'lovlar (2 hafta)
- [ ] Kunlik ko'rsatkichlar: Revenue, Orders, AOV, Active/New Members, Renewal %, Redeemed, COGS %, Waste %
- [ ] **Tarif rentabelligi:** har bir tarif bo'yicha daromad va ishlatilgan coffee tannarxi, ya'ni marja
- [ ] Payme yoki Click orqali onlayn to'lov va auto-renewal
- [ ] POS integratsiyasi: sotuvlarni import qilish (API yoki webhook)

### Bosqich 6 — Masshtab (500+ member, 3+ filial)
- [ ] Ko'p filial: filial bo'yicha zaxira va hisobot
- [ ] O'zimizning to'liq POS (agar tayyor POS cheklasa)
- [ ] Native ilova (agar kerak bo'lsa)

**Jami MVP (bosqich 0–5): taxminan 10–12 hafta.**

## 6. Muvaffaqiyat ko'rsatkichlari

| Ko'rsatkich | Maqsad (3 oy) |
|---|---|
| Faol memberlar | 300+ |
| Renewal | 80%+ |
| Redeem vaqti (skan qilib tasdiqlash) | < 5 soniya |
| COGS | < 30% |
| Waste | < 3% |
| Qo'lda yuritiladigan yozuvlar | 0 |

## 7. Xavflar

- **Fiskal talablar:** chek faqat sertifikatlangan kassa yoki POS orqali chiqariladi. O'zimiz yozmaymiz.
- **QR firibgarligi:** dinamik token ishlatiladi, bir xil QR'ni qayta skan qilib bo'lmaydi.
- **Internet uzilishi:** Barista App'da offline navbat bo'ladi, aloqa tiklangach sinxronlanadi.
- **Tarif zarari:** Platinum'da cheksiz yoki ko'p coffee marjani yeyishi mumkin. Dashboard buni birinchi oydan ko'rsatadi.

## 8. Darhol boshlash uchun kerak bo'lgan narsalar

1. Tariflar jadvali (narx, coffee soni, muddat, chegirmalar)
2. Menyu va retseptlar
3. Hozir ishlatilayotgan kassa yoki POS (agar bo'lsa)
4. Supabase loyihasi (ulash mumkin) va domen
5. Payme yoki Click merchant ma'lumotlari (keyinroq)
