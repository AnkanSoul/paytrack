# PayTrack – Project Payment Tracker
## Setup Guide (Free, No Server Required)

---

## 📁 Files in This Folder
```
paytrack-app/
├── index.html      ← Main app (sab kuch yahan hai)
├── manifest.json   ← PWA config
├── sw.js           ← Offline support
├── icon-192.png    ← App icon
├── icon-512.png    ← App icon (large)
└── README.md       ← Yeh file
```

---

## 🚀 Option 1: GitHub Pages (FREE – Best for Mobile)

**Step 1: GitHub Account banao**
- github.com pe jaao → Sign Up (free)

**Step 2: New Repository banao**
- "New" button dabao
- Name: `paytrack` (ya koi bhi naam)
- Public rakho
- "Create repository" dabao

**Step 3: Files upload karo**
- "uploading an existing file" link dabao
- Saari 5 files drag-and-drop karo (index.html, manifest.json, sw.js, icon-192.png, icon-512.png)
- "Commit changes" dabao

**Step 4: GitHub Pages enable karo**
- Repository Settings → Pages
- Source: "Deploy from a branch"
- Branch: `main` → `/root`
- Save dabao

**Step 5: URL milega**
```
https://YOUR-USERNAME.github.io/paytrack/
```
- Is URL ko phone mein Chrome se khoolo
- "Add to Home Screen" → Done! 🎉

---

## 📱 Option 2: Direct File (Offline Only)

1. Sirf `index.html` file apne phone mein download karo
2. File manager se khoolo
3. Works! (lekin install nahi hogi as app)

---

## 📱 Mobile Install Kaise Karo

### Android (Chrome):
1. App URL khoolo Chrome mein
2. ⋮ (3 dots menu) → "Add to Home screen"
3. "Add" → Done!

### iPhone (Safari):
1. App URL khoolo Safari mein  
2. Share button (📤) → "Add to Home Screen"
3. "Add" → Done!

---

## 💾 Data Kahan Save Hota Hai?

- **Phone ke localStorage mein** (browser storage)
- Internet ki zaroorat nahi
- Data tab tak rehta hai jab tak browser data clear na karo
- **Export/Backup** feature se JSON file download karo safety ke liye

---

## ✨ Features

- ✅ Add / Edit / Delete projects
- 🔍 Search projects
- 📊 Dashboard with charts
- 📤 Export to CSV (Excel mein khulta hai)
- 💾 Backup/Restore (JSON)
- 📱 Install as mobile app
- 🌙 Dark theme
- 📶 Works offline

---

## 🆘 Help

Koi problem ho toh:
1. Chrome browser use karo (recommended)
2. index.html same folder mein raho baaki files ke saath
3. GitHub Pages URL HTTPS hona chahiye (HTTP pe PWA nahi chalti)
