# Antonia Charalampaki · Portfolio

Personal portfolio with a résumé chatbot. Plain HTML, CSS and JavaScript, plus one serverless function for the chatbot.

```
index.html        the whole site (content, styles, animations, chatbot UI)
api/chat.js       POST /api/chat: sends the question to Claude, keeps the API key on the server
api/_prompt.js    the chatbot's knowledge base and rules (edit when your CV changes)
```

---

## Δημοσίευση βήμα βήμα (Ελληνικά)

### 1. Ανέβασμα στο GitHub
1. Στο GitHub πάτα **New repository**, όνομα π.χ. `portfolio`, **Public**, χωρίς README.
2. Πάτα **uploading an existing file** και σύρε μέσα **όλα** τα αρχεία του φακέλου (μαζί με τον φάκελο `api`).
3. **Commit changes**.

Ή από τερματικό:
```bash
git init
git add .
git commit -m "Portfolio v1"
git branch -M main
git remote add origin https://github.com/antonia-charalampaki/portfolio.git
git push -u origin main
```

### 2. Δημοσίευση στο Vercel (δωρεάν)
1. Μπες στο https://vercel.com με τον λογαριασμό σου στο GitHub.
2. **Add New → Project**, διάλεξε το repo `portfolio` και πάτα **Deploy** (δεν χρειάζονται ρυθμίσεις).
3. Σε ένα λεπτό το site θα είναι online σε μια διεύθυνση όπως `portfolio-xxxx.vercel.app`.
   Από **Settings → Domains** μπορείς να την αλλάξεις σε κάτι όπως `antonia-charalampaki.vercel.app`.

### 3. Ενεργοποίηση του AI chatbot
Χωρίς κλειδί, το chatbot απαντά με έτοιμες απαντήσεις στις συνηθισμένες ερωτήσεις. Για πλήρεις AI απαντήσεις:
1. Φτιάξε λογαριασμό στο https://console.anthropic.com, πρόσθεσε λίγη πίστωση (π.χ. 5$) και φτιάξε ένα **API key**.
2. **Βάλε όριο δαπάνης** (Settings → Limits), ώστε να μην υπάρξει ποτέ απρόσμενη χρέωση.
3. Στο Vercel: **Settings → Environment Variables** → πρόσθεσε `ANTHROPIC_API_KEY` με το κλειδί σου.
4. **Deployments → Redeploy**.

Το κλειδί δεν φαίνεται ποτέ στον browser. Το `api/chat.js` περιορίζει μήκος μηνυμάτων και αριθμό ερωτήσεων ανά επισκέπτη.
Προαιρετικά, με `ANTHROPIC_MODEL` αλλάζεις μοντέλο (προεπιλογή: `claude-haiku-4-5`, γρήγορο και φθηνό).

### 4. Δικό σου domain (προαιρετικό)
Αγόρασε ένα domain (π.χ. `antoniacharalampaki.dev`) και πρόσθεσέ το στο Vercel από **Settings → Domains**. Το Vercel σου δείχνει ακριβώς ποιες DNS εγγραφές να βάλεις.

### Ενημέρωση περιεχομένου
- Κείμενα, εμπειρία, projects, δεξιότητες: στο `index.html`, στην ενότητα `CONTENT` του script (`T`, `JOBS`, `PROJECTS`, `SKILLS`, ...).
- Τι ξέρει το chatbot: στο `api/_prompt.js` (και στο `KB` μέσα στο `index.html` για τις εκδόσεις χωρίς server).
- Κάθε αλλαγή που ανεβαίνει στο GitHub δημοσιεύεται αυτόματα από το Vercel.

### Δοκιμή τοπικά
```bash
npm i -g vercel
vercel dev
```
Άνοιξε το http://localhost:3000.
