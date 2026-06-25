# cPanel Node.js Deployment with Custom SMTP Email

This directory defines a reusable agent/developer skill for configuring custom cPanel SMTP email sending and deploying full-stack Node.js (Express + React/Vite) applications in shared hosting setups.

## 📁 Directory Structure
* [SKILL.md](file:///c:/Users/User1/Downloads/skills/cPanel%20custom%20Email/SKILL.md) — The executable/reference guidelines for AI agents and developers.
* [README.md](file:///c:/Users/User1/Downloads/skills/cPanel%20custom%20Email/README.md) — This user guide.

---

## 🚀 How to Install and Use Globally

If you want this skill to be automatically recognized and executed by your AI agents (e.g., Gemini, Cline, Copilot, etc.) across different projects:

1. Locate your AI agent's global configuration or plugin folder. For instance:
   * **Gemini App Data Plugins**: `C:\Users\User1\.gemini\config\plugins\`
2. Create or navigate to a custom plugin subfolder:
   * `C:\Users\User1\.gemini\config\plugins\<your-plugin-name>\skills\`
3. Copy the entire `cPanel custom Email` folder into that directory.
4. The AI agent will auto-detect the skill named `cpanel-nodejs-deployment-with-email` from the frontmatter of `SKILL.md` and load it dynamically during your prompts.

---

## ⚙️ Requirements & Quickstart

To run the configuration outlined in this skill:
1. **Nodemailer**: Make sure to run `npm install nodemailer` inside your Express backend directory.
2. **Mail Server Credentials**: Establish a custom mailbox (e.g., `info@yourdomain.com`) in your cPanel **Email Accounts** console. Note your SMTP Host (usually `mail.yourdomain.com`) and Port `465` (SSL).
3. **Environment Secrets**: Set your email's password inside a production `.env` file under the key `EMAIL_PASS`.

---

## 🔒 Security Best Practices
* **Don't hardcode credentials**: Never write your cPanel email password directly inside backend code. Keep it in your server-side environment variables (`.env`) which should be added to `.gitignore`.
* **Separate UI Build**: Run `npm run build` locally and upload the resulting production directory (`dist`) to prevent running CPU-heavy frontend builds on shared hosting instances.
