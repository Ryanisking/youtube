<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/0/09/YouTube_full-color_icon_%282017%29.svg" width="110" alt="YouTube logo">

# YouTube — HTML va CSS

### Sof HTML va CSS yordamida yaratilgan zamonaviy YouTube interfeysi

*Bitta fayl. Nol kutubxona. Nol JavaScript.*

<br>

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Ko'rish-ff0000?style=for-the-badge)](https://creative-twilight-4eb86b.netlify.app)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://www.netlify.com)

![No JavaScript](https://img.shields.io/badge/JavaScript-0%25-success?style=flat-square)
![Responsive](https://img.shields.io/badge/Responsive-ha-blue?style=flat-square)
![Dark Mode](https://img.shields.io/badge/Dark_Mode-qo'llab--quvvatlanadi-181717?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)
![Made in Uzbekistan](https://img.shields.io/badge/Made_in-Uzbekistan_🇺🇿-0099b5?style=flat-square)

<br>

**[🌐 Saytni ochish](https://creative-twilight-4eb86b.netlify.app)** &nbsp;•&nbsp; **[⬇️ O'rnatish](#-o'rnatish-va-ishga-tushirish)** &nbsp;•&nbsp; **[🗺 Yo'l xaritasi](#-yo'l-xaritasi)** &nbsp;•&nbsp; **[🤝 Hissa qo'shish](#-hissa-qo'shish)**

</div>

---

## 📑 Mundarija

- [✨ Loyiha haqida](#-loyiha-haqida)
- [🎯 Maqsad](#-maqsad)
- [🖼 Ko'rinish](#-ko'rinish)
- [🔥 Imkoniyatlar](#-imkoniyatlar)
- [🧱 Texnologiyalar](#-texnologiyalar)
- [📂 Loyiha tuzilishi](#-loyiha-tuzilishi)
- [🎨 Dizayn tizimi](#-dizayn-tizimi)
- [📱 Moslashuvchanlik](#-moslashuvchanlik)
- [🧠 Qanday ishlaydi?](#-qanday-ishlaydi)
- [⬇️ O'rnatish va ishga tushirish](#-o'rnatish-va-ishga-tushirish)
- [🚀 Netlify'ga joylash](#-netlifyga-joylash)
- [♿ Qulaylik (Accessibility)](#-qulaylik-accessibility)
- [🗺 Yo'l xaritasi](#-yo'l-xaritasi)
- [🤝 Hissa qo'shish](#-hissa-qo'shish)
- [❓ Ko'p so'raladigan savollar](#-ko'p-so'raladigan-savollar)
- [📜 Litsenziya](#-litsenziya)
- [📬 Aloqa](#-aloqa)

---

## ✨ Loyiha haqida

**YouTube — HTML va CSS** — dunyodagi eng mashhur video platformaning bosh sahifasini **faqat HTML va CSS** yordamida qayta yaratish bo'yicha o'quv loyiha. Unda haqiqiy YouTube'dagi asosiy elementlar mavjud: yuqori panel, qidiruv, yon menyu, toifa tugmalari va video kartochkalar to'ri.

Loyiha oddiy ko'rinishi bilan aldamasin. Ichida zamonaviy CSS'ning ko'plab qiziq texnikalari ishlatilgan: `grid`, `flexbox`, CSS o'zgaruvchilari, `aspect-ratio`, `position: sticky`, `prefers-color-scheme` va hatto **JavaScript'siz ochiladigan yon panel**.

> 💡 **Fikr:** yaxshi interfeys yaratish uchun og'ir freymvorklar shart emas. Ba'zan bitta toza `.html` fayl yetarli.

---

## 🎯 Maqsad

| 🎓 O'rganish | 🛠 Amaliyot | 🎨 Dizayn | 🌍 Ulashish |
|:---:|:---:|:---:|:---:|
| HTML va CSS'ni real loyihada o'rganish | Haqiqiy saytning maketini qayta yaratish | Zamonaviy UI tamoyillarini tushunish | Boshlovchilar uchun ochiq namuna |

---

## 🖼 Ko'rinish

> Skrinshotlarni `assets/` papkasiga joylab, quyidagi yo'llarni almashtiring.

<div align="center">

| ☀️ Yorug' rejim | 🌙 Qorong'i rejim |
|:---:|:---:|
| ![Light](assets/light.png) | ![Dark](assets/dark.png) |

| 💻 Kompyuter | 📱 Telefon |
|:---:|:---:|
| ![Desktop](assets/desktop.png) | ![Mobile](assets/mobile.png) |

</div>

**Sahifa maketi:**

```text
┌──────────────────────────────────────────────────────────────┐
│ ☰  ▶ YouTube UZ        [ Qidirish ............... 🔍 ]  ➕ 🔔 👤 │  ← Yuqori panel
├────────────┬─────────────────────────────────────────────────┤
│ 🏠 Bosh    │ [Hammasi] [Dasturlash] [Futbol] [Musiqa] ...    │  ← Toifalar
│ ⚡ Shorts  ├─────────────────────────────────────────────────┤
│ 📺 Obuna   │ ┌───────┐  ┌───────┐  ┌───────┐  ┌───────┐      │
│ ────────── │ │ video │  │ video │  │ video │  │ video │      │
│ 🕘 Tarix   │ └───────┘  └───────┘  └───────┘  └───────┘      │
│ 📋 Pleylist│  Sarlavha    Sarlavha   Sarlavha   Sarlavha      │  ← Video to'ri
│ 👍 Yoqqan  │  Kanal       Kanal      Kanal      Kanal         │
│ ────────── │ ┌───────┐  ┌───────┐  ┌───────┐  ┌───────┐      │
│ 🔥 Trend   │ │ video │  │ video │  │ video │  │ video │      │
│ ⚙️ Sozlama │ └───────┘  └───────┘  └───────┘  └───────┘      │
└────────────┴─────────────────────────────────────────────────┘
     ↑ Yon panel
```

---

## 🔥 Imkoniyatlar

### 🧭 Navigatsiya
- ✅ Qotirilgan (**fixed**) yuqori panel: logotip, qidiruv, bildirishnoma, profil
- ✅ Yon panel bo'limlari: **Bosh sahifa, Shorts, Obunalar, Siz, Kashf qilish**
- ✅ Burger tugmasi bilan ochiladigan va yopiladigan menyu — **JavaScript'siz**
- ✅ Faol sahifa ajratib ko'rsatiladi

### 🎬 Video to'ri
- ✅ `auto-fill` va `minmax` bilan **avtomatik moslashadigan** ustunlar
- ✅ 16:9 nisbatdagi muqovalar (`aspect-ratio`)
- ✅ Davomiylik yorlig'i va **«LIVE»** belgisi
- ✅ Ko'rishni davom ettirish uchun **qizil progress chizig'i**
- ✅ Kanal avatari, tasdiqlangan belgi (✓), ko'rishlar soni va vaqt
- ✅ Ikki qatorli sarlavha (`line-clamp`)
- ✅ Kursor olib borilganda muqova burchaklari tekislanadi

### 🏷 Toifalar paneli
- ✅ Gorizontal aylanadigan tugmalar
- ✅ Sahifa aylantirilganda tepada qotib turadi (`position: sticky`)
- ✅ Faol toifa qora rangda ajraladi

### 🎨 Ko'rinish
- ✅ Avtomatik **qorong'i va yorug' rejim**
- ✅ CSS o'zgaruvchilari orqali oson rang almashtirish
- ✅ Gradient muqovalar (12 xil rang sxemasi)
- ✅ Harakatni kamaytirish sozlamasiga hurmat (`prefers-reduced-motion`)

---

## 🧱 Texnologiyalar

<div align="center">

| Texnologiya | Vazifasi | Nima uchun? |
|:---|:---|:---|
| ![HTML5](https://img.shields.io/badge/-HTML5-E34F26?logo=html5&logoColor=white) | Sahifa tuzilmasi | Semantik teglar: `header`, `nav`, `main`, `section` |
| ![CSS3](https://img.shields.io/badge/-CSS3-1572B6?logo=css3&logoColor=white) | Butun dizayn | Grid, Flexbox, o'zgaruvchilar, media so'rovlar |
| ![Netlify](https://img.shields.io/badge/-Netlify-00C7B7?logo=netlify&logoColor=white) | Hosting | Bepul va tezkor joylash |
| ![Git](https://img.shields.io/badge/-Git-F05032?logo=git&logoColor=white) | Versiyalar nazorati | O'zgarishlar tarixini saqlash |

</div>

**Ishlatilmagan narsalar:** ❌ JavaScript &nbsp; ❌ Bootstrap &nbsp; ❌ Tailwind &nbsp; ❌ jQuery &nbsp; ❌ npm paketlar &nbsp; ❌ Build jarayoni

---

## 📂 Loyiha tuzilishi

```text
youtube-html-css/
│
├── 📄 index.html        ← Butun loyiha (HTML + CSS bitta faylda)
├── 📘 README.md         ← Hozir o'qiyotgan hujjat
├── 📜 LICENSE           ← MIT litsenziyasi
│
└── 🖼 assets/            ← Skrinshotlar (ixtiyoriy)
    ├── light.png
    ├── dark.png
    ├── desktop.png
    └── mobile.png
```

> 📌 Netlify asosiy sahifa sifatida `index.html` faylini qidiradi, shuning uchun fayl nomini o'zgartirmang.

---

## 🎨 Dizayn tizimi

### Ranglar

| Rang | Yorug' rejim | Qorong'i rejim | Qayerda ishlatiladi |
|:---|:---:|:---:|:---|
| 🔴 **Asosiy qizil** | `#ff0000` | `#ff0000` | Logotip, progress chizig'i |
| ⬜ **Fon** | `#ffffff` | `#0f0f0f` | Sahifa foni |
| 🔲 **Ikkilamchi fon** | `#f2f2f2` | `#272727` | Tugmalar, hover holati |
| 🔳 **Chiziqlar** | `#e5e5e5` | `#303030` | Ajratuvchi chiziqlar |
| ⚫ **Matn** | `#0f0f0f` | `#f1f1f1` | Asosiy matn |
| 🩶 **Xira matn** | `#606060` | `#aaaaaa` | Kanal nomi, statistika |

### Shrift
```css
font-family: Roboto, Arial, "Segoe UI", sans-serif;
```

| Element | O'lcham | Qalinlik |
|:---|:---:|:---:|
| Video sarlavhasi | `16px` | `500` |
| Kanal va statistika | `14px` | `400` |
| Logotip | `20px` | `700` |
| Pastki havolalar | `12px` | `400` |

### Burchak radiuslari

| Element | Radius |
|:---|:---:|
| Video muqova | `12px` |
| Toifa tugmasi | `8px` |
| Yon panel havolasi | `10px` |
| Qidiruv qatori | `40px` |
| Avatar | `50%` |

---

## 📱 Moslashuvchanlik

Sahifa uch xil ekranga moslashadi:

| 📏 Ekran kengligi | 📲 Qurilma | ⚙️ Nima o'zgaradi |
|:---|:---:|:---|
| **> 1100px** | 💻 Kompyuter | Yon panel doim ochiq, ko'p ustunli to'r |
| **700px – 1100px** | 📱 Planshet | Yon panel yashirinadi, burger tugmasi bilan ochiladi |
| **< 700px** | 📱 Telefon | Bitta ustun, to'liq kenglikdagi muqovalar, ixcham panel |

```css
@media (max-width: 1100px) { /* yon panel yashirinadi */ }
@media (max-width: 700px)  { /* bitta ustunli ko'rinish */ }
```

---

## 🧠 Qanday ishlaydi?

### 🪄 JavaScript'siz yon panel

Yon panelni ochish va yopish uchun yashirin **checkbox** ishlatilgan. Burger tugmasi aslida shu checkbox'ga bog'langan `<label>`:

```html
<input type="checkbox" id="menu-toggle">
<label for="menu-toggle">☰</label>
```

```css
#menu-toggle:checked ~ .sidebar { transform: translateX(-100%); }
#menu-toggle:checked ~ main     { margin-left: 0; }
```

### 🧲 Avtomatik to'r

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 40px 16px;
}
```
Ekran kengayganda ustunlar soni o'zi ko'payadi. Media so'rov yozish shart emas.

### 🌗 Qorong'i rejim

```css
@media (prefers-color-scheme: dark) {
  :root { --bg: #0f0f0f; --text: #f1f1f1; }
}
```
Foydalanuvchi qurilmasida qaysi rejim yoqilgan bo'lsa, sayt shunga mos ko'rinadi.

### ✂️ Ikki qatorli sarlavha

```css
.title {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

---

## ⬇️ O'rnatish va ishga tushirish

Hech qanday o'rnatish talab qilinmaydi.

### 1️⃣ Variant: to'g'ridan-to'g'ri

```bash
# Repozitoriyani yuklab oling
git clone https://github.com/FOYDALANUVCHI_NOMI/youtube-html-css.git

# Papkaga kiring
cd youtube-html-css
```

So'ng `index.html` faylini brauzerda **ikki marta bosib** oching. Tamom ✅

### 2️⃣ Variant: mahalliy server bilan

```bash
# Python bilan
python -m http.server 8000

# yoki Node.js bilan
npx serve
```

Brauzerda `http://localhost:8000` manzilini oching.

### 3️⃣ Variant: VS Code

1. **Live Server** kengaytmasini o'rnating
2. `index.html` ustida o'ng tugmani bosing
3. **Open with Live Server** ni tanlang

---

## 🚀 Netlify'ga joylash

Loyiha hozir shu manzilda ishlamoqda:

### 🌐 https://creative-twilight-4eb86b.netlify.app

O'zingiz joylamoqchi bo'lsangiz:

| Qadam | Amal |
|:---:|:---|
| **1** | [app.netlify.com](https://app.netlify.com) saytiga kiring |
| **2** | **Add new site → Deploy manually** ni tanlang |
| **3** | Loyiha papkasini sahifaga **tortib tashlang** |
| **4** | Bir necha soniyadan so'ng sayt tayyor ✨ |

**GitHub orqali avtomatik joylash:**
1. **Add new site → Import an existing project**
2. GitHub repozitoriyangizni tanlang
3. Build buyrug'i va papkani **bo'sh qoldiring**
4. **Deploy** tugmasini bosing. Endi har `git push` saytni yangilaydi 🔄

---

## ♿ Qulaylik (Accessibility)

- ✅ Semantik teglar: `header`, `nav`, `main`, `section`
- ✅ Tugmalarda `aria-label` yozilgan
- ✅ Klaviatura bilan ishlatganda ko'rinadigan **focus** ramkasi
- ✅ Matn va fon ranglari orasida yetarli kontrast
- ✅ `prefers-reduced-motion` sozlamasiga hurmat
- ✅ `lang="uz"` atributi

---

## 🗺 Yo'l xaritasi

**Tayyor:**
- [x] Yuqori panel va qidiruv qatori
- [x] Yon panel (JavaScript'siz ochiladi)
- [x] Toifa tugmalari
- [x] 12 ta video kartochka
- [x] Qorong'i va yorug' rejim
- [x] Telefon va planshetga moslashuv
- [x] Netlify'ga joylash

**Rejada:**
- [ ] 🎥 Video ijro sahifasi (player, izohlar, tavsiyalar)
- [ ] 🔎 JavaScript bilan jonli qidiruv
- [ ] 🏷 Toifalar bo'yicha filtrlash
- [ ] ⚡ Shorts bo'limi (vertikal videolar)
- [ ] 👤 Kanal sahifasi
- [ ] 🔔 Bildirishnomalar menyusi
- [ ] 🌐 Til almashtirish (O'zbekcha / Русский / English)
- [ ] ✨ Yuklanish paytida skelet animatsiyasi (skeleton loading)

---

## 🤝 Hissa qo'shish

Takliflar va yordam uchun rahmat! Mana qanday qo'shilish mumkin:

```bash
# 1. Repozitoriyani fork qiling
# 2. Yangi branch oching
git checkout -b feature/yangi-imkoniyat

# 3. O'zgarishlarni saqlang
git commit -m "feat: yangi imkoniyat qo'shildi"

# 4. Branch'ni yuboring
git push origin feature/yangi-imkoniyat

# 5. GitHub'da Pull Request oching
```

**Commit xabarlari uchun qoida:**

| Prefiks | Ma'nosi |
|:---|:---|
| `feat:` | Yangi imkoniyat |
| `fix:` | Xatoni tuzatish |
| `style:` | Dizayn o'zgarishi |
| `docs:` | Hujjatlarni yangilash |
| `refactor:` | Kodni tartibga solish |

Xato topsangiz, **Issues** bo'limida yozib qoldiring.

---

## ❓ Ko'p so'raladigan savollar

<details>
<summary><b>Nega JavaScript ishlatilmagan?</b></summary>
<br>
Loyihaning maqsadi — CSS imkoniyatlarini ko'rsatish. Yon panelning ochilishi kabi ko'p narsalarni JavaScript'siz ham qilish mumkin.
</details>

<details>
<summary><b>Qidiruv nega ishlamayapti?</b></summary>
<br>
Qidiruv qatori hozircha faqat tashqi ko'rinish. Jonli qidiruv uchun JavaScript kerak, u yo'l xaritasida rejalashtirilgan.
</details>

<details>
<summary><b>Videolar nega ijro etilmayapti?</b></summary>
<br>
Kartochkalardagi muqovalar CSS gradientlari, videolar esa namunaviy. Haqiqiy ijro uchun <code>&lt;video&gt;</code> yoki YouTube <code>&lt;iframe&gt;</code> qo'shish kerak.
</details>

<details>
<summary><b>Loyihani o'z maqsadlarim uchun ishlatsam bo'ladimi?</b></summary>
<br>
Ha. Litsenziya MIT, ya'ni erkin foydalanish, o'zgartirish va tarqatish mumkin.
</details>

<details>
<summary><b>Ranglarni qanday o'zgartiraman?</b></summary>
<br>
Fayl boshidagi <code>:root</code> blokida barcha ranglar CSS o'zgaruvchilari sifatida yozilgan. Faqat shu qiymatlarni almashtirsangiz yetarli.
</details>

---

## 📜 Litsenziya

Bu loyiha **MIT** litsenziyasi ostida tarqatiladi. Batafsil ma'lumot uchun `LICENSE` fayliga qarang.

> ⚠️ **Eslatma:** bu mustaqil o'quv loyiha bo'lib, YouTube yoki Google bilan hech qanday aloqasi yo'q. YouTube nomi va logotipi tegishli egalarining savdo belgilaridir.

---

## 📬 Aloqa

<div align="center">

**Loyiha yoqqan bo'lsa, ⭐ bosishni unutmang!**

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/FOYDALANUVCHI_NOMI)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/FOYDALANUVCHI_NOMI)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/FOYDALANUVCHI_NOMI)

<br>

🇺🇿 **O'zbekistonda ❤️ bilan yaratildi**

*Kod yozing, o'rganing va ulashing!*

</div>
