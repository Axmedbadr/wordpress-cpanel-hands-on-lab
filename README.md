# WordPress on cPanel — Hands-on Lab

![Banner](assets/banner.jpg)

A step-by-step, hands-on lab that teaches students how to deploy a **WordPress** website on shared hosting using **cPanel** and **WP Toolkit** — from creating the MySQL database and user to logging in to the live site.

Built and taught at **Africa Tech Lab** · Lab language: **Somali (Af-Soomaali)** · Video: 6:43 with Somali voice-over and on-screen captions

## ▶️ Watch the lesson

[![Sida WordPress loogu Rakibo cPanel-ka — Af-Soomaali](assets/thumbnail.jpg)](https://www.youtube.com/watch?v=ELaZxckZCt8)

**YouTube:** https://www.youtube.com/watch?v=ELaZxckZCt8

![Lab preview](assets/preview.jpg)

---

## What students learn

| Skill | Tools |
|---|---|
| Create a MySQL database and a dedicated database user | cPanel → Manage My Databases |
| Generate strong passwords and grant the right privileges | Password Generator · ALL PRIVILEGES |
| Install WordPress against an existing database | WP Toolkit |
| Fix a common installation error (invalid database name) | Troubleshooting |
| Log in to the dashboard and manage content | WordPress `wp-admin` |
| Diagnose hosting issues (`mysqli` extension, PHP version, SSL) | MultiPHP Manager · Select PHP Version · AutoSSL |

## Lab walkthrough

### 1. Open Manage My Databases
![cPanel – Manage My Databases](screenshots/01-cpanel-manage-databases.jpg)

### 2. Create a new database
![Create database](screenshots/02-create-database.jpg)
![Database created](screenshots/03-database-created.jpg)

### 3. Create a database user with a strong password
![Database user with strong password](screenshots/04-database-user-strong-password.jpg)

### 4. Add the user to the database (ALL PRIVILEGES)
![Privileges saved](screenshots/05-user-privileges-saved.jpg)

### 5. Install WordPress with WP Toolkit
![WP Toolkit install form](screenshots/06-wp-toolkit-install-form.jpg)

**Teaching moment:** a trailing space in the database name triggers a validation error. Students learn to read the message and fix it.

![Database name error](screenshots/07-database-name-error.jpg)

### 6. Installation
![Installing WordPress](screenshots/08-installing-wordpress.jpg)
![Installation complete](screenshots/09-installation-complete.jpg)

### 7. Log in to the WordPress dashboard
![WP Toolkit site](screenshots/10-wp-toolkit-site.jpg)
![WordPress dashboard](screenshots/11-wordpress-dashboard.jpg)

### 8. Manage content and view the live site
![Live website](screenshots/12-live-website.jpg)

---

## Lab materials

| File | Description |
|---|---|
| [`docs/LAB-Installing-WordPress-cPanel.pdf`](docs/LAB-Installing-WordPress-cPanel.pdf) | Student lab guide (Somali): 8 steps, checkpoints, troubleshooting, self-check quiz, challenge tasks |
| [`docs/LAB-installing-wordpress-cpanel.md`](docs/LAB-installing-wordpress-cpanel.md) | Editable Markdown source of the lab guide |
| [YouTube video](https://www.youtube.com/watch?v=ELaZxckZCt8) | The full lesson (6:43) with Somali voice-over and captions |

## How the lab was produced

1. Recorded the full installation on a real cPanel host.
2. Edited the recording: Somali title/outro cards, step-by-step lower-third captions and an error call-out.
3. Wrote a timed narration script in Somali, recorded the voice-over and synced each part to its step.
4. Wrote the student guide with checkpoints (✅ *Hubi*) and exported it to PDF.

## Security notes

- Never use `admin` as the WordPress username or a simple password such as `password@123`.
- Use cPanel's **Password Generator** and store passwords in a password manager.
- Rotate the database and WordPress passwords after a recorded demo.

---

### Af-Soomaali — Soo koobid

Lab-kan wuxuu ardayda baraa sida WordPress loogu shubo cPanel: samaynta database iyo user, siinta **ALL PRIVILEGES**, rakibidda WordPress iyadoo la isticmaalayo WP Toolkit, sixidda khaladaadka caadiga ah, iyo galitaanka dashboard-ka. Waxaa la socda muuqaal cod Af-Soomaali ah leh, iyo hage PDF ah oo tallaabo-tallaabo ah.

▶️ **Daawo casharka:** https://www.youtube.com/watch?v=ELaZxckZCt8

---

**Author:** [Axmedbadr](https://github.com/Axmedbadr) · Africa Tech Lab
