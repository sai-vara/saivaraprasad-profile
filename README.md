# Saivaraprasad Chiluveru — Portfolio Website

A production-grade, fully responsive portfolio website built with **React.js + Tailwind CSS v4**, showcasing the work of Saivaraprasad Chiluveru — Java Full Stack Developer.

## 🚀 Tech Stack

- **Framework**: React.js 19 (Vite)
- **Styling**: Tailwind CSS v4 (via `@tailwindcss/vite`)
- **Icons**: `react-icons`
- **Smooth Scroll**: `react-scroll`
- **Contact Form**: `@emailjs/browser`

---

## 📁 Project Structure

```
my-profile/
├── index.html
├── vite.config.js
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── index.css          ← Global styles + Tailwind v4 theme
│   └── components/
│       ├── Navbar.jsx
│       ├── Hero.jsx
│       ├── About.jsx
│       ├── Skills.jsx
│       ├── Projects.jsx
│       ├── Education.jsx
│       ├── Contact.jsx
│       └── Footer.jsx
```

---

## ⚙️ Setup & Run Locally

```bash
# 1. Navigate to the project folder
cd "my profile"

# 2. Install dependencies (already done if you followed setup)
npm install

# 3. Start development server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 📧 EmailJS Setup (for Contact Form)

1. Create a free account at [emailjs.com](https://www.emailjs.com/)
2. Create an **Email Service** and note the **Service ID**
3. Create an **Email Template** and note the **Template ID**
4. Copy your **Public Key** from the Dashboard
5. Open `src/components/Contact.jsx` and replace:
   - `'YOUR_SERVICE_ID'` → your EmailJS service ID
   - `'YOUR_TEMPLATE_ID'` → your EmailJS template ID
   - `'YOUR_PUBLIC_KEY'` → your EmailJS public key

---

## 🌐 Deploy to Vercel

### Option A — Vercel CLI

```bash
npm install -g vercel
vercel         # follow prompts
```

### Option B — Vercel Dashboard

1. Push this folder to a GitHub repository
2. Go to [vercel.com](https://vercel.com) → **New Project**
3. Import your GitHub repo
4. Framework Preset: **Vite**
5. Build Command: `npm run build`
6. Output Directory: `dist`
7. Click **Deploy** 🎉

---

## 📄 Resume

Place your resume PDF at:

```
public/resume.pdf
```

The **Download Resume** button in the Hero section will automatically serve it.

---

## 🎨 Design Highlights

| Feature | Detail |
|---------|--------|
| Theme | Dark mode (default) + Light mode toggle |
| Colors | Navy `#0F172A` + Blue `#3B82F6` + Cyan `#06B6D4` |
| Font | Inter (Google Fonts) |
| Animations | Typing effect, float, scroll reveal, glassmorphism |
| Mobile | Fully responsive + hamburger navigation |
| A11y | ARIA labels, semantic HTML throughout |

---

## 👤 Contact

**Saivaraprasad Chiluveru**  
📍 Dilsukhnagar, Hyderabad, Telangana, India  
🔗 [linkedin.com/in/saivaraprasad2002](https://linkedin.com/in/saivaraprasad2002)  
🐙 [github.com/sai-vara](https://github.com/sai-vara)
