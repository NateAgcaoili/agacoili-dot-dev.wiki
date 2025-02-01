# Initial Setup - agcaoili.dev

This guide documents the setup process for deploying **agcaoili.dev** using **GitHub, Vite, Vercel, and GoDaddy**.

---

## 1. Purchase Domain from GoDaddy
- Bought the domain **[agcaoili.dev](https://www.agcaoili.dev/)** from [GoDaddy](https://www.godaddy.com/), a domain registrar.
- This domain will be used for hosting the personal website.

---

## 2. Create GitHub Repository
- Created a new GitHub repository named **[`agcaoili-dot-dev`](https://github.com/NateAgcaoili/agacoili-dot-dev)**.
- Initialized the repo and set up Git tracking:

  ```sh
  git init
  git remote add origin https://github.com/yourusername/agcaoili-dot-dev.git
  ```

---

## 3. Generate React + TypeScript Boilerplate with Vite
- Used **[Vite](https://vitejs.dev/)**, a fast build tool for modern web projects.
- Ran the following command to set up a **React + TypeScript** project:

  ```sh
  npm create vite@latest . -- --template react-ts
  ```

- Installed dependencies:

  ```sh
  npm install
  ```

- Committed the changes and pushed to GitHub:

  ```sh
  git add .
  git commit -m "Initial Vite project setup"
  git push origin main
  ```

---

## 4. Deploy to Vercel
- Signed in to **[Vercel](https://vercel.com/)** using GitHub.
- Connected the **`agcaoili-dot-dev`** repository.
- Vercel **automatically detected** the project as a **Vite framework** and configured the build settings.
- Deployed the site, making it publicly accessible.

---

## 5. Connect Custom Domain to Vercel
- Went to **Project Settings → Domains** in Vercel.
- Added **`agcaoili.dev`** as a custom domain.
- Vercel provided **two new nameserver links** to update in GoDaddy.

---

## 6. Update GoDaddy DNS Settings
- Logged into **[GoDaddy](https://www.godaddy.com/)**.
- Navigated to **My Domains** → **DNS Settings**.
- Under **Nameservers**, clicked **Change Nameservers**.
- Replaced the existing nameservers with **the ones provided by Vercel**.
- Saved changes.

---

## 7. Verify Configuration & Go Live
- Vercel confirmed the valid configuration.
- The **Vite boilerplate site** is now live at **[agcaoili.dev](https://agcaoili.dev)**.

---

## Next Steps
- Customize the React project.
- Add portfolio content.
- Optimize site performance and SEO.
- Configure email hosting with **agcaoili.dev**.
