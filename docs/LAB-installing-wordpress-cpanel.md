# Hands-on Lab: Ku shub WordPress cPanel-ka (WP Toolkit)

> Hagahan wuxuu raacayaa muuqaalka casharka (≈6:30) — **daawo YouTube:** https://www.youtube.com/watch?v=ELaZxckZCt8
> Tiirka **⏱** wuxuu kuu sheegayaa meesha muuqaalka ee tallaabadaas laga arko (waqtiga muuqaalka asalka ah + 6 ilbiriqsi ee bilowga).

## Waxa aad ku dhammaynayso lab-kan
Website WordPress ah oo ku shaqaynaya domain-kaaga, kuna xiran database MySQL ah oo adiga gacantaada ku samaysay — kadibna aad gasho dashboard-ka (`/wp-admin`).

## Shuruudaha (Prerequisites)
- Akoon **cPanel** (username + password) iyo **domain** ku xiran hosting-ka
- Browser (Chrome / Firefox / Edge)
- Meel aad si ammaan ah ugu kaydiso passwords (password manager ama warqad aad haysato)

## Erayada muhiimka ah
| Eray | Macnaha |
|---|---|
| **Database** | Meesha WordPress ku kaydiyo posts, users, settings |
| **Database user** | Akoonka WordPress u isticmaalo inuu database-ka galo |
| **Privileges** | Waxa user-ku samayn karo (akhris, qoris, tirtir…) |
| **WP Toolkit** | Qalabka cPanel ee WordPress si toos ah u rakiba |
| **wp-admin** | Dashboard-ka maamulka WordPress |

---

## Tallaabada 1 — Fur Manage My Databases · ⏱ 0:06–0:40

1. Gal **cPanel**.
2. Sanduuqa **Search Tools** ku qor `manag` → guji **Manage My Databases**.
3. *(Ikhtiyaari)* Haddii aad haysato database user hore oo aan loo baahnayn: **Current Users** → **Delete** → **Delete User**.

> ⚠️ Ha tirtirin user ama database uu website kale isticmaalo — website-kaas wuu jabayaa.

✅ **Hubi:** Waxaad aragtaa qaybaha *Create New Database*, *Database Users*, *Add User To Database*.

---

## Tallaabada 2 — Samee database cusub · ⏱ 0:40–1:01

1. **Create New Database** → **New Database** ku qor magac, tus. `teamwadada`.
2. Guji **Create Database**.

✅ **Hubi:** Fariin cagaar ah: *Added the database "projectmornig_teamwadada"*.

💡 cPanel wuxuu magaca hore ugu darayaa prefix-ka akoonkaaga (`projectmornig_`). Magaca buuxa qor meel.

---

## Tallaabada 3 — Samee database user · ⏱ 1:01–1:52

1. Hoos u deg **Database Users → Add New User**.
2. **Username:** tus. `badri` (magaca buuxa: `projectmornig_badri`).
3. Guji **Password Generator** → **Use Password** → hubi **Strength: Very Strong (100/100)**.
4. Password-ka koobiyee oo meel ammaan ah ku kaydi.
5. Guji **Create User**.

✅ **Hubi:** *You have successfully created a database user named "projectmornig_badri"*.

---

## Tallaabada 4 — User-ka ku dar database-ka · ⏱ 1:52–2:26

1. **Add User To Database**:
    - **User:** `projectmornig_badri`
    - **Database:** `projectmornig_teamwadada`
2. Guji **Add**.
3. Bogga **Manage User Privileges** → calaamadee **ALL PRIVILEGES** → **Make Changes**.

✅ **Hubi:** *Success: You saved "projectmornig_badri"'s privileges on the database "projectmornig_teamwadada"*.

---

## Tallaabada 5 — WP Toolkit → Install WordPress · ⏱ 2:26–4:06

1. cPanel → **WP Toolkit** (ama **WordPress Management**) → **Install**.
2. **General:**
    - **Installation path:** `https://` + domain-kaaga; **Installation directory** madhan ka dhig.
    - **Website title:** magaca website-ka.
    - **Plugin/theme set:** `None` (fudud) · **Language:** English · **Version:** kan ugu dambeeya.
3. **WordPress Administrator:**
    - **Username:** ha isticmaalin `admin` — ka dhig mid kale (tus. `admin_b6ug06id`).
    - **Password:** **Generate** → koobiyee oo kaydi.
    - **Email:** email-kaaga dhabta ah.
4. Fur **Database** (falaarta ▸) oo geli xogtii Tallaabada 2–3:
    - **Database name:** `teamwadada`
    - **Database user name:** `badri`
    - **Database user password:** password-kii Tallaabada 3
5. Guji **Install**.

> ⚠️ **Khalad caadi ah (⏱ ≈3:48):** *"Database name can contain only alphanumeric, dot, dash, and underscore symbols."* → magaca waxaa ku jira **meel bannaan (space)**. Tirtir space-ka (`teamwadada`, ma aha `teamwadada `).

---

## Tallaabada 6 — Rakibidda · ⏱ 4:06–4:50

Sug inta ay dhammaanayaan:
Downloading and unpacking → Creating database → Configuring → Securing website → Applying update policies.

Marka **Installation Complete** soo baxo → **No, thanks** (plugins mar dambe ayaad ku dari kartaa).

✅ **Hubi:** WP Toolkit wuxuu muujinayaa domain-kaaga + website-ka (tus. *Wanderlust*).

---

## Tallaabada 7 — Gal WordPress Dashboard · ⏱ 4:50–5:50

1. WP Toolkit → guji **Log in** → waxaad gelaysaa **Dashboard**.
2. Tijaabi: kor midig → **Log Out**.
3. Fur `https://<domain-kaaga>/wp-admin` → geli **username** iyo **password** (Tallaabada 5) → **Log In**.

✅ **Hubi:** Waxaad aragtaa *Welcome to WordPress!*

---

## Tallaabada 8 — Posts + eeg website-ka · ⏱ 5:50–6:26

1. **Posts → All Posts** → calaamadee **Hello world!** → **Bulk actions → Move to Trash → Apply**.
2. Fur domain-kaaga browser-ka → website-kaaga ayaad arkaysaa.

✅ **Hubi:** *1 post moved to the Trash* iyo website-ka oo furmaya.

---

## Cilad-bixin (Troubleshooting)

| Dhibaatada | Xalka |
|---|---|
| *PHP … does not have the required PHP extensions: 'mysqli'* | cPanel → **MultiPHP Manager** → domain → **PHP 8.3 (ea-php83)** → Apply (ama **Select PHP Version → Extensions → mysqli**) |
| *Database name can contain only alphanumeric…* | Ka saar meelaha bannaan iyo calaamadaha gaarka ah |
| *Error establishing a database connection* | Hubi magaca database, user, password, iyo in user-ka **ALL PRIVILEGES** loo siiyay |
| *A trusted SSL Certificate was not found* | cPanel → **SSL/TLS Status → Run AutoSSL**, ama `http://` dooro hadda |
| Password-ka WordPress waa ilaaway | Login → **Lost your password?** (email ayaa loo dirayaa) ama WP Toolkit → **Log in** |

## Amniga 🔐
- Ha isticmaalin username `admin` iyo password fudud sida `password@123`.
- Passwords ha ku qorin meel dadku arki karaan (Notepad furan marka aad duubayso / shaashadda la wadaagayso).
- Marka lab-ka dhammaado, beddel passwords-ka haddii lala wadaagay dad kale.

## Imtixaan yar (Self-check)
1. Maxay WordPress ugu baahan tahay database **iyo** database user labadaba?
2. Maxaa dhacaya haddii user-ka aan la siin **ALL PRIVILEGES**?
3. Maxaad u isticmaalaysaa **Password Generator** halkii aad password fudud qori lahayd?
4. Xagee ka gali kartaa WordPress haddii WP Toolkit aanad heli karin?

## Hawl dheeraad ah (Challenge) ⭐
- Beddel theme-ka website-ka (**Appearance → Themes**).
- Samee post cusub oo ku saabsan team-kaaga, kuna dar sawir.
- Samee page **About Us** oo ku dar menu-ga.
