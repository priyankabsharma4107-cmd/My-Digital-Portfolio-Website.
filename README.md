# 💜 Priyanka Sharma — Digital Portfolio
 
## ✨ Learning. Building. Teaching.
 
This is my personal portfolio website, a single place to explore my projects, hackathons, teaching and volunteering, achievements, skills and certificates. It shows what I build, what I learn, and how I help others learn.
 
🌐 **Live Website:** https://priyankabsharma4107-cmd.github.io/My-Digital-Portfolio-Website/
 
🔗 **GitHub Repository:** https://github.com/priyankabsharma4107-cmd/My-Digital-Portfolio-Website
 
💼 **LinkedIn:** https://www.linkedin.com/in/priyanka-sharma-3528b1415/
 
---
 
## 📌 Table of Contents
 
- [About the Project](#-about-the-project)
- [Project Vision](#-project-vision)
- [Key Features](#-key-features)
- [How It Works](#-how-it-works)
- [Technology Stack](#️-technology-stack)
- [System Architecture](#️-system-architecture)
- [Content Overview](#️-content-overview)
- [Featured Projects](#-featured-projects)
- [Design and Accessibility](#-design-and-accessibility)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Customise the Content](#️-customise-the-content)
- [Deployment](#️-deployment)
- [Project Objectives](#-project-objectives)
- [Future Improvements](#-future-improvements)
- [Developer](#-developer)
- [Acknowledgements](#-acknowledgements)
- [Support](#-support)
---
 
## 🌟 About the Project
 
A student's work is often spread across LinkedIn posts, GitHub repositories, certificates and photos. This portfolio brings everything together in one clean, fast website, so anyone can understand my journey in a few minutes.
 
The website covers my hackathon and college projects, my tutoring and volunteering with Khushiyo Ki Pathshala, my achievements and workshops, the skills I'm growing, and my certificates, all presented with a smooth, modern design.
 
It is built as a single `index.html` file using plain HTML, CSS and JavaScript. There is no framework and no build step, so it loads quickly and is easy to understand and edit.
 
## 🎯 Project Vision
 
To present my learning and work in a clear, honest and engaging way, and to connect with people who enjoy learning, building and teaching.
 
## 🚀 Key Features
 
- 🌗 **Dark and Light Theme:** Switch between themes with one tap.
- 🧠 **Animated Neural Network:** A hero animation that reacts to the cursor, inspired by my AI studies.
- 🎬 **Intro Screen:** A short welcome animation that plays only on the first visit of a session.
- 🗂️ **Data-Driven Cards:** Projects, achievements, skills, certificates and the journey are generated from simple lists in the code.
- 🏅 **Certificate Preview:** Tap a certificate to open it in a popup.
- 📸 **Photo Gallery:** Moments from my volunteering at Khushiyo Ki Pathshala.
- 📱 **Responsive Design:** Works across mobile, tablet and desktop, with a mobile menu.
- ♿ **Accessible:** Keyboard focus, labelled buttons, and support for reduced motion.
- 🔎 **SEO Ready:** Meta tags, Open Graph tags, structured data and a favicon.
## 🔄 How It Works
 
1. **Visit:** Open the portfolio website.
2. **Explore:** Scroll through About, Projects, Teaching, Achievements, Skills, Certificates, Journey and Education.
3. **Preview:** Tap a certificate to see it in a popup.
4. **Switch:** Change between dark and light theme anytime.
5. **Connect:** Use the Contact section to email me or reach me on LinkedIn and GitHub.
## 🛠️ Technology Stack
 
| Layer | Technologies |
| --- | --- |
| Structure | HTML5 |
| Styling | CSS3 (variables, grid, flexbox, animations) |
| Logic | Vanilla JavaScript |
| Animation | Canvas API, IntersectionObserver |
| Fonts | Google Fonts: Bricolage Grotesque, DM Sans, Bebas Neue |
| Hosting | GitHub Pages |
| Version Control | Git, GitHub |
 
## 🏗️ System Architecture
 
The portfolio is a static website. There is no backend or database, so everything runs in the visitor's browser.
 
```
             ┌──────────────────────┐
             │       Visitor        │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │   GitHub Pages       │
             │   serves index.html  │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │  Browser renders:    │
             │  HTML + CSS + JS     │
             └──────────┬───────────┘
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
   ┌────────────┐ ┌────────────┐ ┌────────────┐
   │ Data lists │ │  Canvas    │ │   Images   │
   │ (cards)    │ │ animation  │ │ and photos │
   └────────────┘ └────────────┘ └────────────┘
```
 
## 🗃️ Content Overview
 
The website has these sections. Most of them are generated from simple lists in the code.
 
| Section | What You'll Find |
| --- | --- |
| Hero | My name, tagline, photo with the neural network animation, and my LinkedIn reach |
| About | A short introduction to who I am |
| Projects | Hackathon and college projects with screenshots, tags and links |
| Teaching | Tutoring background and volunteering at Khushiyo Ki Pathshala, with photo moments |
| Achievements | Hackathons, recognitions, workshops and guest lectures |
| Skills | Programming, web development, databases, data and scientific Python, AI foundations, tools |
| Certificates | Certificate previews, with the full list on LinkedIn |
| Journey | A timeline of my learning from July to November 2026 |
| Education | BCA with Artificial Intelligence, and Higher Secondary in Computer Science |
| Contact | Ways to build together, learn together, or say hello |
 
## 💡 Featured Projects
 
### 🎟️ EVENTORA
A hyperlocal event discovery platform built for the VecnaVerse hackathon with Team Out Of Memory.
**Tech:** Flask, MySQL, JavaScript, Netlify
 
### 🚨 Emergency Supply Chain and Relief Distribution
A team project for Smart India Hackathon 2026 (Team BLACKOUT) on prioritising emergency needs and improving how relief resources are distributed.
 
### 📊 Student Activity Management System
A college project (CA 2): a dashboard where students track and manage their college activities.
**Tech:** HTML, CSS, JavaScript
 
## 🎨 Design and Accessibility
 
- **Colours:** A deep indigo base with violet, teal, amber and pink accents, stored as CSS variables so the whole look can be changed in one place.
- **Themes:** The light theme uses deeper tones to keep text easy to read.
- **Typography:** Bricolage Grotesque for headings and DM Sans for body text.
- **Motion:** Used sparingly. The intro, hero animation and reveals are turned off for visitors who prefer reduced motion.
- **Keyboard support:** Visible focus on every interactive element, and the mobile menu closes with the Esc key.
- **Images:** Photos and certificate previews have alt text. If an image is missing, its frame is hidden instead of showing a broken picture.
## 📂 Project Structure
 
```
My-Digital-Portfolio-Website/
│
├── index.html          # The whole website (HTML, CSS, JavaScript)
├── README.md           # Project documentation
│
├── achievements/       # Achievement images
└── certs/              # Certificate images
```
 
## 💻 Installation and Setup
 
### 1. Clone the Repository
 
```
git clone https://github.com/priyankabsharma4107-cmd/My-Digital-Portfolio-Website.git
```
 
### 2. Navigate to the Project
 
```
cd My-Digital-Portfolio-Website
```
 
### 3. Open the Website
 
- Open the folder in VS Code, right-click `index.html` and choose **Open with Live Server**.
- Or simply double-click `index.html` to open it in your browser.
No installation or build step is needed.
 
## ✏️ Customise the Content
 
Everything is easy to edit inside the `<script>` section of `index.html`.
 
| What to Change | Where |
| --- | --- |
| Projects | the `P` list |
| Achievements | the `E` list |
| Skills | the `S` list |
| Certificates | the `C` list (title, issuer, colour, image path, optional verify link) |
| Journey timeline | the `T` list |
| Colours | CSS variables at the top: `:root` for dark and `[data-theme=light]` for light |
 
To add a project, copy one line in the `P` list, change the text and links, and save. The new card appears automatically.
 
## ☁️ Deployment
 
The website is hosted on **GitHub Pages**.
 
1. Create a public repository (mine is named `My-Digital-Portfolio-Website`).
2. Push `index.html`, `README.md` and the image folders to the `main` branch.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
4. Wait a minute or two, then open `https://<username>.github.io/<repository-name>/`.
File and folder names are case-sensitive on GitHub, so keep them exactly as written in the code.
 
## 🎯 Project Objectives
 
- Present my projects, teaching and achievements in one place.
- Build a fast, clean and responsive personal website.
- Practise HTML, CSS and JavaScript in a real project.
- Learn about accessibility, SEO and good design.
- Gain hands-on experience with Git, GitHub and GitHub Pages.
## 🔮 Future Improvements
 
- Add more projects as I build them.
- Add verify links for certificates.
- Add a share-preview image for LinkedIn and WhatsApp.
- Keep updating achievements and the learning journey.
- Add more teaching and volunteering moments.
## 👩‍💻 Developer
 
**Priyanka Sharma**
 
Bachelor of Computer Applications with Artificial Intelligence
 
Pillai University, School of Computing
 
## 🙌 Acknowledgements
 
This project gave me a chance to apply web development concepts, design a complete website from scratch, and learn how to publish it for everyone to see.
 
Thanks to everyone who gave guidance, support and encouragement along the way.
 
## ⭐ Support
 
If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub!
 
🔗 **Repository:** https://github.com/priyankabsharma4107-cmd/My-Digital-Portfolio-Website
 
---
 
💜 **Priyanka Sharma — Learning. Building. Teaching.**
 
Built with curiosity, creativity, and code.
 