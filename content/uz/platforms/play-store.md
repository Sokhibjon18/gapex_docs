---
title: "Play Store"
description: "Gapex bilan Play Store'ni ulash va sozlash."
weight: 11
---

## Umumiy ma'lumot

Ushbu qo'llanma Google Cloud xizmat hisobini yaratish, JSON hisob ma'lumotlari faylini generatsiya qilish va uni Google Play Console ilovangizga ulash bo'yicha yo'riqnoma bo'lib, Gapex ilovangiz sharhlarini o'qishi va ularga javob berishi uchun mo'ljallangan.

## Talablar

- [Google Cloud Console](https://console.cloud.google.com) ga kirish imkoniga ega Google hisobi
- [Google Play Console](https://play.google.com/console) ga akkaunt egasi sifatida yoki foydalanuvchilarni taklif qila oladigan foydalanuvchi (**Admin**) sifatida kirish imkoni
- Ilovangizning **paket nomi** (package name), masalan `com.company.app`

---

## 1. Google Cloud Console ga kirish

### 1-qadam: Google Cloud ni oching

Brauzerni oching va [cloud.google.com](https://cloud.google.com) ga o'ting.

![Google Cloud ni oching](/images/play-store/01-open-google-cloud.png)

### 2-qadam: Console tugmasini bosing

Sahifaning yuqori o'ng burchagidagi **Console** tugmasini bosing.

![Console tugmasini bosing](/images/play-store/02-click-console.png)

---

## 2. Google Cloud loyihasini yaratish

### 3-qadam: Select a Project tugmasini bosing

Yuqori navigatsiya panelidagi **Select a project** tugmasini bosing.

![Loyihani tanlang](/images/play-store/03-select-project.png)

### 4-qadam: New Project tugmasini bosing

Loyiha tanlash oynasida **New Project** tugmasini bosing.

![Yangi loyiha](/images/play-store/04-new-project.png)

### 5-qadam: Loyiha nomini kiriting

Loyiha nomini kiriting (masalan, `Gapex Play Store`) va **Create** tugmasini bosing.

![Loyiha nomini kiriting](/images/play-store/05-enter-project-name.png)

### 6-qadam: Yangi loyihani tanlang

Loyiha yaratilgani haqidagi bildirishnomani kuting. So'ng yana **Select a project** tugmasini bosing va yangi yaratilgan loyihani tanlang.

![Loyiha yaratilmoqda](/images/play-store/06-project-creating.png)

---

## 3. Xizmat hisobini yaratish

### 7-qadam: IAM and Admin ni oching

Bosh sahifadagi **Quick access** ostida **IAM and admin** ni bosing. Agar u ko'rinmasa, yuqori chap burchakdagi menyuni (☰) ochib, **IAM & Admin** ni tanlang.

![IAM va Admin](/images/play-store/07-iam-and-admin.png)

### 8-qadam: Service Accounts ni oching

Chap yon paneldagi **Service accounts** ni bosing.

![Menyuni oching](/images/play-store/08-open-menu.png)

### 9-qadam: Create Service Account tugmasini bosing

Sahifa yuqorisidagi **Create Service Account** tugmasini bosing.

![Xizmat hisobini yarating](/images/play-store/09-create-service-account.png)

### 10-qadam: Xizmat hisobi nomini kiriting

Xizmat hisobi uchun nom kiriting (masalan, `gapex-playstore`) va **Continue** tugmasini bosing.

![Nomni kiriting](/images/play-store/10-enter-service-account-name.png)

### 11-qadam: Ixtiyoriy qadamlarni o'tkazib yuboring

«Grant this service account access» va «Grant users access» ixtiyoriy qadamlarini o'tkazib yuborishingiz mumkin. **Continue** tugmasini bosing.

![Davom eting](/images/play-store/11-skip-optional.png)

Keyin **Done** tugmasini bosing.

![Davom eting](/images/play-store/11-1-skip-optional.png)

### 12-qadam: Xizmat hisobi elektron pochta manzilini nusxalang

Siz ro'yxatdagi xizmat hisobini ko'rasiz. **Elektron pochta manzilini** nusxalang — u keyinchalik Google Play Console da kerak bo'ladi.

![Emailni nusxalang](/images/play-store/12-copy-service-account-email.png)

---

## 4. Xizmat hisobi kalitini (JSON) yaratish

### 13-qadam: Xizmat hisobi amallari menyusini oching

**Actions** ustunidagi **uch nuqtani (⋮)** bosing.

![Xizmat hisobi amallari](/images/play-store/13-three-dot-actions.png)

### 14-qadam: Manage Keys tugmasini bosing

Ochiladigan menyudan **Manage keys** tugmasini bosing.

![Kalitlarni boshqarish](/images/play-store/14-manage-keys.png)

### 15-qadam: Add Key tugmasini bosing

**Add key** tugmasini bosing.

![Kalit qo'shish](/images/play-store/15-add-key.png)

**Create new key** tugmasini bosing.

![Kalit qo'shish](/images/play-store/15-1-add-key.png)

### 16-qadam: JSON ni tanlang va yarating

Kalit turi sifatida **JSON** ni tanlang va **Create** tugmasini bosing.

![JSON ni tanlang](/images/play-store/16-select-json.png)

### 17-qadam: JSON faylini yuklab oling

JSON hisob ma'lumotlari fayli kompyuteringizga avtomatik ravishda yuklab olinadi. Ushbu faylni xavfsiz saqlang — uni Gapex ga yuklashingiz kerak bo'ladi.

![JSON ni yuklab oling](/images/play-store/17-download-json.png)

---

## 5. Google Play Android Developer API ni yoqish

### 18-qadam: APIs & Services bo'limiga o'ting

Chap yon panelda **APIs & Services** → **Library** bo'limiga o'ting.

![APIs va Services](/images/play-store/18-apis-and-services.png)

### 19-qadam: API kutubxonasini oching

API kutubxonasining bosh sahifasi ochiladi. Qidiruv maydonini bosing.

![API kutubxonasi](/images/play-store/19-api-library.png)

### 20-qadam: Google Play Android Developer API ni qidiring

Qidiruv maydoniga `Google Play Android Developer API` deb yozing.

![API qidirish](/images/play-store/20-search-play-api.png)

### 21-qadam: API ni tanlang

Qidiruv natijalaridan **Google Play Android Developer API** ni bosing.

![API ni tanlang](/images/play-store/21-select-play-api.png)

### 22-qadam: API ni yoqing

**Enable** tugmasini bosing.

![API ni yoqing](/images/play-store/22-enable-play-api.png)

---

## 6. Google Play Console ga xizmat hisobini qo'shish

### 23-qadam: Google Play Console ni oching

[play.google.com/console](https://play.google.com/console) ga o'ting va tizimga kiring.

![Play Console ni oching](/images/play-store/23-open-play-console.png)

### 24-qadam: Users and Permissions bo'limiga o'ting

Chap yon paneldagi **Users and permissions** tugmasini bosing.

![Foydalanuvchilar va ruxsatlar](/images/play-store/24-users-and-permissions.png)

### 25-qadam: Invite New Users tugmasini bosing

**Invite new users** tugmasini bosing.

![Yangi foydalanuvchilarni taklif qilish](/images/play-store/25-invite-new-users.png)

### 26-qadam: Xizmat hisobi elektron pochta manzilini joylashtiring

12-qadamda nusxalangan xizmat hisobi elektron pochta manzilini joylashtiring.

![Emailni joylashtiring](/images/play-store/26-paste-service-account-email.png)

### 27-qadam: Ruxsatlarni sozlang

**Set access expiry date** belgisini qo'ymang. Sana belgilansa, ulanish o'sha kuni ishlamay qoladi.

**Permissions** bo'limida **App permissions** yorlig'ini oching, **Add app** tugmasini bosing va ulamoqchi bo'lgan ilovangizni tanlang. **Reply to reviews** ruxsatini belgilang va **Apply** tugmasini bosing. Boshqa ruxsat kerak emas.

Xizmat hisobini qo'shish uchun **Invite user** tugmasini bosing.

### 28-qadam: Ruxsat kuchga kirishini kuting

Yangi ruxsat Google'da kuchga kirishi 24 soatgacha cho'zilishi mumkin. Agar taklif qilganingizdan so'ng darhol Gapex xizmat hisobi ilova sharhlarini o'qiy olmasligini aytsa, keyinroq qayta urinib ko'ring.

---

## 7. Gapex'ga ulash

[app.gapex.ai](https://app.gapex.ai) sahifasiga o'ting va hisobingizga kiring. Chap paneldagi **Accounts** bo'limiga o'ting, **+ Connect account** tugmasini bosing va **Google Play** ni tanlang. Quyidagi ma'lumotlarni kiriting:

![Gapex'dagi Google Play ulash formasi](/images/play-store/28-connect-gapex.png)

| Maydon | Tavsif | Qayerdan olish |
|--------|--------|----------------|
| **Account name** | Ilova Gapex'da qanday nom bilan ko'rinishi | O'zingiz xohlagan nom |
| **Package name** | Ilova identifikatori, masalan `com.company.app` | Ilovangizning Google Play havolasidagi `id=` qismi: `play.google.com/store/apps/details?id=com.company.app` |
| **Service account key (.json)** | Xizmat hisobining kalit fayli | 17-qadam: yuklab olingan `.json` fayl. **Choose a .json file** ni bosib, uni o'zgartirmasdan yuklang |

Ma'lumotlarni kiritgandan so'ng **Connect** tugmasini bosing. Gapex hech narsani saqlashdan oldin kalit va paket nomini Google orqali tekshiradi. Biror narsa noto'g'ri bo'lsa, qaysi maydonni tuzatish kerakligini aytadi.

---

## Keyin nima bo'ladi

Ulangandan so'ng, Gapex avtomatik ravishda quyidagi jarayonlarni boshlaydi:

1. **Sharh sinxronlash** — Play Store sharhlari Gapex dashboardida paydo bo'ladi.
2. **Sharh monitoring** — Tizim yangi sharhlarni taxminan soatiga bir marta tekshiradi.
3. **AI taklif tizimi** — Gapex sharh kontekstiga asoslangan javob takliflarini yaratadi.

---

## Muammolarni hal qilish

### "Bu xizmat hisobi kalit fayli emas"
**Muammo:** Yuklangan fayl OAuth client fayli, API kalit yoki boshqa fayl.
**Yechim:** Google Cloud → IAM & Admin → Service Accounts bo'limida xizmat hisobini oching, so'ng **Keys** → **Add key** → **Create new key** → **JSON** ni tanlang (13–17-qadamlar). Yuklab olingan faylni o'zgartirmasdan yuklang.

### "Google bu kalitni qabul qilmadi"
**Muammo:** Kalit o'chirilgan yoki o'chirib qo'yilgan, yoki uning xizmat hisobi endi mavjud emas.
**Yechim:** Xizmat hisobi uchun yangi JSON kalit yarating (13–17-qadamlar) va o'sha faylni yuklang.

### "Google Play Android Developer API o'chiq"
**Muammo:** Kalit tegishli bo'lgan Google Cloud loyihasida API yoqilmagan.
**Yechim:** Uni yoqing (18–22-qadamlar), bir necha daqiqa kuting va qayta urinib ko'ring.

### "Bu xizmat hisobi ilova sharhlarini o'qiy olmaydi"
**Muammo:** Xizmat hisobi Play Console'ga taklif qilinmagan, unda shu ilova uchun **Reply to reviews** ruxsati yo'q, yoki ruxsat hali kuchga kirmagan.
**Yechim:** 23–27-qadamlarni tekshiring. Agar hozirgina taklif qilgan bo'lsangiz, 24 soatgacha kuting. Paket nomi boshqa Play Console akkauntiga tegishli bo'lsa ham shu xato chiqadi.

### "Google bu paket nomi bilan ilova topmadi"
**Muammo:** Paket nomi noto'g'ri yoki ilova boshqa Play Console akkauntida.
**Yechim:** Paket nomini ilovangizning Google Play havolasidagi `id=` qismidan nusxalang. Ilova xizmat hisobi taklif qilingan Play Console akkauntida bo'lishi kerak.

### "Google hozir javob bermayapti"
**Muammo:** Google vaqtincha ishlamayapti yoki so'rovlarni cheklayapti.
**Yechim:** Bir necha daqiqadan keyin qayta urinib ko'ring. Hech narsa saqlanmadi.

---

## Cheklovlar

- **API kvotasi**: Google Play Developer API da sharhlarga javob berish uchun kunlik kvota chegaralari mavjud.
- **Sharhlarga kirish**: API orqali faqat so'nggi 7 kun ichida yozilgan yoki tahrirlangan sharhlar olinadi.
- **Faqat matnli sharhlar**: Google API faqat matni bor sharhlarni qaytaradi. Izohsiz baholar ko'rinmaydi.
- **Xizmat hisobi doirasi**: Xizmat hisobi faqat Google Play Console ruxsatlarida aniq ko'rsatilgan ilovalarga kirish huquqiga ega.
- **Javob uzunligi**: Google Play sharhlariga beriladigan javoblarning maksimal uzunligi 350 belgidan iborat.
