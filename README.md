<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=RaktaMitra&fontSize=80&fontColor=fff&animation=twinkling&fontAlignY=35&desc=Connecting%20Lives.%20Saving%20Lives.&descAlignY=55&descSize=20" />

<img src="https://readme-typing-svg.demolab.com?font=Poppins&weight=700&size=28&pause=1000&color=E53935&center=true&vCenter=true&width=800&lines=🩸+Smart+Blood+Donor+Network;⚡+Real-Time+Emergency+Response;🔐+Firebase+Powered+Android+App;❤️+Every+Second+Counts" alt="Typing Animation" />

<br/>



![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)




![Language](https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)




![Firebase](https://img.shields.io/badge/Backend-Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)




![Firestore](https://img.shields.io/badge/Database-Firestore-FF6F00?style=for-the-badge&logo=firebase&logoColor=white)




![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)




![Made With Love](https://img.shields.io/badge/Made%20With-❤️-red?style=for-the-badge)



<br/>

> ### 🩸 *"Every 2 seconds, someone in India needs blood."*
> ### *RaktaMitra makes sure they find it — instantly.*

<br/>

---

## 📲 Download & Test RaktaMitra

[

![Download APK](https://img.shields.io/badge/⬇️_Download-APK_Now-red?style=for-the-badge&logo=android&logoColor=white)

](https://drive.google.com/drive/folders/1vsf6zeM2skmZAElziidP-olgzoZMndll?usp=sharing)

> ⚠️ Enable **"Install from Unknown Sources"** on your Android phone before installing

### 🧪 Test Credentials for Demo

| 📱 Phone Number | 🔑 OTP Code |
|:---:|:---:|
| +91 98765 43210 | 123456 |
| +91 99999 99999 | 123456 |

> These are Firebase test numbers — no real SMS will be sent

</div>

---

## 🌟 What Makes RaktaMitra Different?

<div align="center">

| ❌ Old Way (WhatsApp) | ✅ RaktaMitra |
|:---:|:---:|
| Messages go to everyone | Only matching donors notified |
| No eligibility check | 90-day engine built-in |
| Phone numbers exposed | 100% privacy safe |
| Manual search | Real-time auto updates |
| Delayed response | Instant emergency access |

</div>

---

<div align="center">

## 📱 App Preview

```
┌─────────────────────────────────────────┐
│  🔐 OTP Login  →  🏠 Dashboard          │
│       ↓               ↓                 │
│  ✅ Verified    ┌─────────────┐         │
│                 │ 🔍 Search   │         │
│                 │ 📝 Register │         │
│                 │ 👤 Profile  │         │
│                 │ 📊 History  │         │
│                 └─────────────┘         │
└─────────────────────────────────────────┘
```

</div>

---

## ✨ Key Features

<div align="center">

### 🔐 Secure OTP Authentication
> Phone number login · No passwords · Session persistence · Firebase verified

### 🩸 Smart Donor Registration
> Blood group · City · Donation history · Availability toggle

### 🔍 Real-Time Blood Search
> Live Firestore updates · Eligibility filtered · Instant results

### 📊 90-Day Eligibility Engine
```kotlin
fun isEligible(): Boolean {
    if (lastDonationDate == 0L) return true
    val daysSince = (System.currentTimeMillis() - lastDonationDate)
    / (1000L * 60 * 60 * 24)
    return daysSince >= 90
}
```

### 👤 Donor Profile Management
> Live profile · Availability toggle · Donation logs · Eligibility countdown

### 📞 Privacy-Safe Calling
> Phone numbers never displayed · Android ACTION_DIAL intent · Zero exposure

</div>

---

## 🛠 Tech Stack

<div align="center">

| Layer | Technology | Purpose |
|:---:|:---:|:---:|
| 📱 Language | Kotlin | Modern Android Development |
| 🎨 UI | XML + ViewBinding | Type-safe layouts |
| 🔐 Auth | Firebase Phone OTP | Secure login |
| 🗄️ Database | Cloud Firestore | Real-time data sync |
| 📋 Lists | RecyclerView | Efficient donor cards |
| 📞 Calling | ACTION_DIAL Intent | Privacy-safe contact |

</div>

---

## 🗄 Database Structure

```
Firestore
└── donors/
    └── {uid}/
        ├── name           → "Sonu Noronha"
        ├── bloodGroup     → "O+"
        ├── city           → "Bengaluru"
        ├── phone          → "+919876543210"
        ├── lastDonationDate → 1710000000000
        ├── isAvailable    → true
        ├── donationHistory → ["15/03/2025"]
        └── uid            → mirrors document ID
```

---

## 🚀 Getting Started

### Step 1 — Clone Repository
```bash
git clone https://github.com/sonusonvi7/RaktaMitra.git
cd RaktaMitra
```

### Step 2 — Open in Android Studio
```
File → Open → Select Project Folder → Wait for Gradle Sync
```

### Step 3 — Firebase Setup
```
1. Go to console.firebase.google.com
2. Create new project
3. Add Android app → Package: com.raktavahini.com
4. Download google-services.json → place in app/
5. Enable Phone Authentication
6. Enable Cloud Firestore → Region: asia-south1
7. Add SHA-1 fingerprint in Project Settings
```

### Step 4 — Build & Run
```
Build → Rebuild Project → Run on Device
```

---

## 📂 Project Structure

```
app/
└── src/main/
    ├── java/com/raktavahini/app/
    │   ├── 🔐 LoginActivity.kt
    │   ├── 🏠 MainActivity.kt
    │   ├── 📝 RegisterDonorActivity.kt
    │   ├── 🔍 SearchBloodActivity.kt
    │   ├── 👤 DonorProfileActivity.kt
    │   ├── 📊 DonationLogActivity.kt
    │   ├── 🩸 Donor.kt
    │   ├── 🎴 DonorAdapter.kt
    │   └── 📋 DonationLogAdapter.kt
    └── res/
        ├── layout/        → All screen XMLs
        └── values/        → Colors, themes, strings
```

---

## 🔮 Future Roadmap

```
v2.0  📍 GPS Radius Filter       → Show donors within 10km
v2.0  🔔 Push Notifications      → Alert eligible donors nearby
v2.1  🚨 Urgency Tags            → Critical / Planned / Scheduled
v2.1  📲 WhatsApp Share          → Generate donor info card
v3.0  🌙 Dark Mode               → AMOLED-friendly theme
v3.0  🌐 Kannada Language        → Rural Karnataka support
v3.0  🏥 Hospital Integration    → Blood bank API tie-in
vFuture 🤖 AI Recommendations   → Predict donor availability
```

---

## 📈 Why RaktaMitra Stands Out

<div align="center">

✅ Real-Time Donor Search &nbsp;&nbsp; ✅ Firebase Cloud Integration
✅ Emergency-Focused Solution &nbsp;&nbsp; ✅ Privacy-Safe Communication
✅ Smart 90-Day Eligibility Engine &nbsp;&nbsp; ✅ Clean Material UI
✅ Professional Android Architecture &nbsp;&nbsp; ✅ Offline-Ready Design

</div>

---

## 👩‍💻 Developer

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Poppins&weight=600&size=20&pause=2000&color=E53935&center=true&vCenter=true&width=500&lines=Sonvi+Assis+Noronha;AI+%26+ML+Engineer;Android+Developer" />

🎓 **Artificial Intelligence & Machine Learning**
🏫 HKBK College of Engineering, Nagawara
📅 Batch: 2022 – 2026 &nbsp;|&nbsp; 🆔 USN: 1HK22AI053

[

![Email](https://img.shields.io/badge/Email-sonusonvi7@gmail.com-red?style=for-the-badge&logo=gmail&logoColor=white)

](mailto:sonusonvi7@gmail.com)
[

![GitHub](https://img.shields.io/badge/GitHub-sonusonvi7-black?style=for-the-badge&logo=github&logoColor=white)

](https://github.com/sonusonvi7)

> 🚀 *Developed as part of an Android Development Internship focused on*
> *real-time mobile applications using Kotlin + Firebase*

</div>

---

## 🤝 Contributing

1. 🍴 Fork the repository
2. 🌿 Create a branch: `git checkout -b feature/your-feature`
3. 💾 Commit: `git commit -m "Add your feature"`
4. 📤 Push: `git push origin feature/your-feature`
5. 🔁 Open a Pull Request

---

<div align="center">

### ⭐ If this project helped you, please star it!

[

![Star](https://img.shields.io/github/stars/sonusonvi7/RaktaMitra?style=for-the-badge&color=red)

](https://github.com/sonusonvi7/RaktaMitra)
[

![Fork](https://img.shields.io/github/forks/sonusonvi7/RaktaMitra?style=for-the-badge&color=orange)

](https://github.com/sonusonvi7/RaktaMitra)

<br/>

❤️ *"Donate Blood. Save Lives."*

**RaktaMitra — Smart Blood Donor Network**

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer" />

</div>