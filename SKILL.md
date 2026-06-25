---
name: cpanel-nodejs-deployment-with-email
description: Detailed instructions and templates for deploying full-stack Node.js (Express + React) apps to cPanel shared hosting, configuring cPanel custom email accounts, and implementing automated SMTP email sending via Nodemailer.
---

# Deploying Full-Stack Node.js Apps on cPanel (with SMTP Email Integration)

This guide provides step-by-step instructions for deploying full-stack Express/React applications on cPanel shared hosting (via Phusion Passenger) and setting up secure, automated SMTP email sending with custom HTML templates.

---

## 1. Context & Key cPanel Constraints

Shared cPanel environments run behind **Phusion Passenger**, which introduces strict architectural limitations:

1. **No ES Module support (`type: module`)**: Passenger relies on the `NODE_PATH` environment variable to locate virtual dependencies. ES Modules ignore `NODE_PATH`, resulting in immediate `ERR_MODULE_NOT_FOUND` startup failures.
2. **GLIBC Kernel Mismatches**: C++ compiled binary packages (e.g., `sqlite3`, `better-sqlite3`, native cryptographic utilities) require modern kernels (GLIBC 2.38+). Shared hosts run older OS kernels (CentOS/CloudLinux), triggering `GLIBC not found` crashes.
3. **Port Interception**: Passenger automatically captures `app.listen(PORT)` calls and routes requests through its internal reverse proxy. You must not hardcode a specific port for production.
4. **Local Mail Limitations**: Sending emails directly via standard PHP/sendmail on cPanel often gets flagged as spam or fails completely due to security policies. Authenticated SMTP is required.

---

## 2. Preparing the Backend for cPanel

To ensure your Express backend runs smoothly, convert it to CommonJS and avoid native C++ dependencies.

### Step 2.1: Convert ESM imports to CommonJS
Do NOT change `"type": "module"` in the root `package.json` (Vite and frontend tools need it). Instead, rename your server files:
* Rename server entrypoints and helpers from `.js` to `.cjs` (e.g., `app.js` -> `app.cjs`, `db.js` -> `db.cjs`).
* Rewrite all `import` and `export` statements to CommonJS format.

*Example:*
```javascript
// BEFORE (app.js)
import express from 'express';
import dotenv from 'dotenv';
export default app;

// AFTER (app.cjs)
const express = require('express');
const dotenv = require('dotenv');
module.exports = app;
```

### Step 2.2: Implement a Pure-JavaScript Fallback Database
If the app uses SQLite, replace native drivers with a Pure-JS JSON fallback database, or connect to an external hosted database (e.g., MongoDB Atlas, Supabase) via their official JS client libraries.

*Example Pure-JS file-based database (`db.cjs`):*
```javascript
const fs = require('fs');
const path = require('path');
const dbPath = path.resolve(__dirname, 'database.json');

const readData = () => {
    if (!fs.existsSync(dbPath)) return { submissions: [], users: [] };
    return JSON.parse(fs.readFileSync(dbPath, 'utf8'));
};

const writeData = (data) => {
    fs.writeFileSync(dbPath, JSON.stringify(data, null, 2), 'utf8');
};

module.exports = { readData, writeData };
```

---

## 3. Configuring Custom Emails & SMTP in cPanel

To configure custom automated emails using your domain (e.g., `info@yourdomain.com`), follow these steps in cPanel:

### Step 3.1: Create the Email Account
1. Log in to cPanel and search for **Email Accounts**.
2. Click **+ Create**.
3. Select your domain, enter the username (e.g., `info`), and set a secure password.
4. Keep the storage limit or set it to your preference, then click **Create**.

### Step 3.2: Retrieve SMTP Connection Settings
1. Next to your newly created email, click **Connect Devices**.
2. Under **Mail Client Manual Settings**, copy the **Secure SSL/TLS Settings (Recommended)**:
   * **Outgoing Server / SMTP Server**: `mail.yourdomain.com`
   * **SMTP Port**: `465` (secure connection via SSL)
   * **Username**: `info@yourdomain.com`
   * **Password**: The password you set during creation.

### Step 3.3: Set Up Nodemailer in the Backend
Install `nodemailer`:
```bash
npm install nodemailer
```

Define the connection transporter in [server/app.cjs](file:///c:/Users/User1/Downloads/Paid%20project/Film%20Week/server/app.cjs):
```javascript
const nodemailer = require('nodemailer');

const emailPass = process.env.EMAIL_PASS;
let transporter = null;

if (emailPass) {
    transporter = nodemailer.createTransport({
        host: "mail.yourdomain.com", // Outgoing Server
        port: 465,                  // Secure Port
        secure: true,               // Use SSL/TLS
        auth: {
            user: "info@yourdomain.com",
            pass: emailPass         // Stored in environment variables
        }
    });
}
```

---

## 4. Designing and Sending HTML Emails

Custom templates must use inline CSS styles for cross-client mail compatibility. Avoid modern CSS layout techniques like CSS Grid or Flexbox, as email clients (such as Outlook and Gmail) may strip them.

### Step 4.1: Responsive Template Rules
* Use standard `<table>` elements for layouts.
* Set the maximum table width to `600px`.
* Place all CSS styling inline using the `style="..."` attribute.
* Use system-fallback web-safe fonts (e.g., `font-family: sans-serif`, `serif`, `Georgia`, `monospace`).

### Step 4.2: Implementation Sample (Express Route)
The code below handles a contact submission, stores it in the local database, and sends notifications using `Promise.all`:

```javascript
app.post("/api/submissions", async (req, res) => {
    const { name, email, subject, message } = req.body;

    try {
        // Save to Database (Pure JS Database)
        const db = readData();
        const newSubmission = { id: Date.now(), name, email, subject, message, date: new Date() };
        db.submissions.push(newSubmission);
        writeData(db);

        // Send Automated Emails
        if (transporter) {
            const adminMail = {
                from: `"System Alert" <info@yourdomain.com>`,
                to: "info@yourdomain.com",
                subject: `[New Inquiry] ${subject || "Contact Form"}`,
                html: `
                    <div style="font-family: sans-serif; max-width: 600px; margin: 0 auto; padding: 20px; border: 1px solid #ddd; border-radius: 8px;">
                        <h2 style="color: #333;">New Submission Received</h2>
                        <p><strong>Name:</strong> ${name}</p>
                        <p><strong>Email:</strong> ${email}</p>
                        <div style="background-color: #f9f9f9; padding: 15px; border-left: 4px solid #000; font-style: italic;">
                            "${message}"
                        </div>
                    </div>
                `
            };

            const userMail = {
                from: `"Support Team" <info@yourdomain.com>`,
                to: email,
                subject: `We have received your message!`,
                html: `
                    <div style="font-family: sans-serif; max-width: 600px; margin: 0 auto; padding: 25px; border: 1px solid #eee; border-radius: 8px;">
                        <h2 style="color: #0284c7;">Hi ${name},</h2>
                        <p>Thank you for contacting us. We have received your inquiry regarding <strong>"${subject}"</strong> and our team will get back to you shortly.</p>
                        <hr style="border: 0; border-top: 1px solid #eee; margin: 20px 0;">
                        <div style="text-align: center;">
                            <a href="https://yourdomain.com" style="background-color: #0284c7; color: #ffffff; padding: 12px 24px; text-decoration: none; font-weight: bold; border-radius: 4px; display: inline-block;">Visit Website</a>
                        </div>
                    </div>
                `
            };

            // Non-blocking parallel email execution
            Promise.all([
                transporter.sendMail(adminMail),
                transporter.sendMail(userMail)
            ]).catch(err => console.error("[Email Error]", err.message));
        }

        res.json({ success: true, message: "Submission successful" });
    } catch (err) {
        res.status(500).json({ error: "Failed to process submission" });
    }
});
```

---

## 5. Deployment Step-by-Step Walkthrough

Follow these steps to deploy the application successfully:

### Step 5.1: Build the UI Frontend
Locally, compile the production React/Vite codebase into a static distribution:
```bash
npm run build
```
Ensure that the `dist/` or `build/` directory is created.

### Step 5.2: Package Assets
Prepare a `.zip` archive containing the following:
* `server/` directory (renamed to CommonJS `.cjs` files).
* `dist/` (static build directory).
* `package.json` & `package-lock.json`.
* `.env` file containing your production settings (e.g., `EMAIL_PASS`, `JWT_SECRET`). Make sure `JWT_SECRET` is set to a secure string.

### Step 5.3: Upload and Extract to cPanel
1. Navigate to cPanel **File Manager**.
2. Go to the root directory (outside of `public_html` for backend protection, e.g., `/home/username/nodeapp`).
3. Upload the `.zip` archive and extract it.

### Step 5.4: Register Node.js App in cPanel
1. Open the cPanel **"Setup Node.js App"** dashboard.
2. Click **Create Application**.
3. Fill in the parameters:
   * **Node.js Version**: Select the version matching your development environment (e.g., 18.x or 20.x).
   * **Application Mode**: `Production`.
   * **Application root**: Path to your extracted directory (e.g., `nodeapp`).
   * **Application URL**: Select the subdomain or domain pointing to this application.
   * **Application startup file**: Point to your backend entrypoint file (e.g., `server/app.cjs`). Ensure the `.cjs` extension is used.
4. Click **Create**.
5. Once created, click **Run NPM Install** within the interface. Passenger will download the dependencies in the virtual environment.
6. Click **Restart Application**.

---

## 6. Troubleshooting Deployment Failures

If you hit a `503 Service Unavailable` or `504 Gateway Timeout` error, consult the following logs:

* **Stderr Log**: Look for `stderr.log` in the application root folder (e.g., `/home/username/nodeapp/stderr.log`). This log contains Passenger boot issues, dependency loading, and syntax errors.
* **Module Errors**: If you see `Cannot find module 'express'`, make sure your entrypoint file is named `.cjs` and you ran **Run NPM Install** from the Node.js Setup page.
* **Network / SMTP Timeout**: If email sending blocks the server, verify the SMTP server hostname and that port `465` is open. Wrap email sending in a background task (`Promise.all` with a `.catch`) so email failures do not crash the HTTP request.
