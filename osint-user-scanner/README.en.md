# 🔍 OSINT Lab: User Scanner on Kali Linux

🌐 **[Versión en español](README.md)**

Hands-on **OSINT (Open Source Intelligence)** lab using the [user-scanner](https://github.com/kaifcodec/user-scanner) tool to measure the digital footprint of a username and an email address across thousands of platforms.

> ⚠️ **Ethical notice:** this lab was performed only on **my own accounts**, for educational and defensive security purposes. All personal information (username, email, name, ID and profile picture) has been **redacted** in screenshots and reports. The generic names `usuario_objetivo` (target username) and `correo_objetivo@gmail.com` (target email) are used throughout the text.

---

## 📑 Table of contents

1. [Objective](#-objective)
2. [What is user-scanner?](#-what-is-user-scanner)
3. [Lab environment](#-lab-environment)
4. [Step 1: Check Python and connectivity](#step-1-check-python-and-connectivity)
5. [Step 2: Create the virtual environment](#step-2-create-the-virtual-environment)
6. [Step 3: Install user-scanner](#step-3-install-user-scanner)
7. [Step 4: Get to know the tool](#step-4-get-to-know-the-tool)
8. [Step 5: Username scan](#step-5-username-scan)
9. [Step 6: Email scan](#step-6-email-scan)
10. [Step 6b: Validating results](#step-6b-validating-results-control-test)
11. [Step 7: Filtered scans](#step-7-filtered-scans)
12. [Step 8: Exporting reports](#step-8-exporting-reports)
13. [Results and analysis](#-results-and-analysis)
14. [Issues encountered](#-issues-encountered)
15. [Security recommendations](#️-security-recommendations)
16. [Conclusions](#-conclusions)
17. [References](#-references)

---

## 🎯 Objective

- Install and configure an OSINT tool in an isolated environment.
- Identify which platforms a username and an email address are registered on.
- Validate results and detect false positives.
- Export findings in different formats.
- Understand how exposed a digital identity is and how to reduce that exposure.

## 🧰 What is user-scanner?

`user-scanner` is an open-source tool (MIT license) written in Python that checks whether a **username** or an **email address** is registered on thousands of platforms: social networks, developer sites, forums, shopping, learning, and more. It also extracts public profile metadata (name, followers, profile picture) and exports reports as PDF, JSON or CSV.

## 💻 Lab environment

| Item | Value |
|---|---|
| Host OS | Windows |
| Lab OS | Kali Linux (virtual machine) |
| Python version | 3.14.10 |
| pip version | 26.3 |
| user-scanner version | 1.5.2.6 |
| Lab date | 2026-12-04 |

---

## Step 1: Check Python and connectivity

Kali ships with Python preinstalled. I checked the version and confirmed the virtual machine had internet access:

```bash
python3 --version
ping -c 3 google.com
```

**Result:** Python 3.14.10 and 0% packet loss.

![Python version and ping](screenshots/01-python-version.png)

## Step 2: Create the virtual environment

Kali blocks installing Python packages with pip directly into the system (`externally-managed-environment` error). That's why the lab runs inside a **virtual environment**, which isolates its dependencies.

```bash
mkdir user-scanner-lab
cd user-scanner-lab
mkdir screenshots reports
python3 -m venv .venv
source .venv/bin/activate
```

When the environment is active, the prompt starts with `(.venv)`.

![Virtual environment](screenshots/02-venv.png)

## Step 3: Install user-scanner

```bash
python -m pip install --upgrade pip
pip install user-scanner
pip show user-scanner
```

Version **1.5.2.6** was installed along with its dependencies (`httpx`, `curl_cffi`, `rich`, `colorama` and `socksio`).

![Installation](screenshots/03-instalacion.png)

## Step 4: Get to know the tool

```bash
user-scanner --help
user-scanner -lu | head -30
```

![Tool help](screenshots/04-help.png)

The tool includes **2,550 username modules across 17 categories** (Community, Creative, Social, Dev, etc.).

![Module list](screenshots/04b-lista-modulos.png)

Two important options from the help output:

| Option | What it does | Lab decision |
|---|---|---|
| `--allow-loud` | Includes sites that may **send real password-reset emails** to the account owner | ❌ Not used: it would alert the target |
| `--no-nsfw` | Excludes adult sites | ✅ Used in the username scan |

## Step 5: Username scan

```bash
user-scanner -u usuario_objetivo --no-nsfw
```

![Scan start](screenshots/05-scan-usuario-inicio.png)

![Username scan result](screenshots/05-scan-usuario.png)

**Result:** 1 account found (Instagram) and 84 sites unreachable due to regional blocks or rate limits.

**Key finding:** even though the Instagram account is **private**, the tool retrieved the **full name**, follower, following and post counts, the **internal ID** and the **profile picture URL**. A private account doesn't hide everything.

## Step 6: Email scan

```bash
user-scanner -e correo_objetivo@gmail.com
```

![Email scan](screenshots/06-scan-correo.png)

**Result:** 15 matches, 51 sites skipped and 15–16 unreachable.

- **51 "Skipped" sites:** the tool skipped them on purpose because they could send a password-reset email. This **silent** mode is on by default so the email owner isn't alerted.
- **Rappi:** the tool notes that `--allow-loud` could reveal the owner's **partially masked phone number**. This wasn't tested, but it shows how much a "forgot password" form can leak.
- **Dropbox:** shows that the account **doesn't use a passkey** (`has_passkey: False`).
- **Quora:** confirms the email is verified (`email_confirmed: True`).

## Step 6b: Validating results (control test)

The **Womanlog** module (a women's health app) showed "Registered" for both a mistyped email and the correct one, which was suspicious. To verify it, I scanned that module with a **made-up** email:

```bash
user-scanner -e correo.inventado.xyz123456@gmail.com -m womanlog
```

![Control test](screenshots/06b-prueba-control.png)

**Result:** the made-up email also shows as "Registered".

**Conclusion:** the Womanlog module returns **false positives**. The result was discarded, and the real total is **14 accounts**.

> **Lesson:** an OSINT tool's results are not proof on their own. Every finding must be verified before drawing conclusions.

## Step 7: Filtered scans

**By category**, with `-v` to show each profile's URL:

```bash
user-scanner -u usuario_objetivo -c social -v
```

![Category scan](screenshots/07-scan-filtrado.png)

It was much faster, and only 9 sites were unreachable (versus 84 in the full scan).

**By specific modules:**

```bash
user-scanner -u usuario_objetivo -m github,instagram,tiktok
```

![Module scan](screenshots/07b-scan-modulos.png)

This scan shows all three possible states:

| Symbol | State | Meaning | Example |
|---|---|---|---|
| `[✔]` | Found | The account exists | Instagram |
| `[✘]` | Not Found | The account doesn't exist | GitHub |
| `[!]` | Error | **Inconclusive**: can't be determined | TikTok |

On TikTok, a non-existent account and a **private** one look the same from the outside, so the tool can't decide.

## Step 8: Exporting reports

```bash
user-scanner -u usuario_objetivo -c social -f json -o reports/usuario.json
user-scanner -e correo_objetivo@gmail.com -f csv -o reports/correo.csv
user-scanner -e correo_objetivo@gmail.com -f pdf -o reports/correo.pdf
```

The PDF export failed the first time because of missing dependencies (see [Issues encountered](#-issues-encountered)). After installing them, all three formats were generated:

![Generated reports](screenshots/08-reporte.png)

PDF report preview, with the email redacted:

![PDF report](screenshots/08b-reporte-pdf.png)

📁 The [`examples/`](examples/) folder contains **redacted** versions of all three reports, so you can see their structure:
- [`usuario-ejemplo.json`](examples/usuario-ejemplo.json)
- [`correo-ejemplo.csv`](examples/correo-ejemplo.csv)
- [`correo-ejemplo.pdf`](examples/correo-ejemplo.pdf)

---

## 📊 Results and analysis

| Search | Matches | False positives | Real accounts | Unreachable sites |
|---|---|---|---|---|
| Username | 1 | 0 | **1** (Instagram) | 84 |
| Email | 15 | 1 (Womanlog) | **14** | 15–16 |

**Real accounts linked to the email:**

| Category | Platforms |
|---|---|
| Social / Community | Instagram, Quora, Disqus |
| Learning / Development | Coursera, Codecademy, WordPress |
| Entertainment | Spotify, ESPN, Flipboard |
| Productivity | Dropbox, Any.do |
| Other | Skyscanner, MyFitnessPal, Rappi |

**Main findings:**

1. **The email exposes far more than the username.** The username appears on a single platform, while the email is registered on 14.
2. **Private accounts leak metadata.** Instagram exposes full name, ID, stats and profile picture even when the profile is private.
3. **Password recovery forms leak data.** Rappi could reveal part of the phone number.
4. **The tool has false positives** (Womanlog) and **inconclusive results** (TikTok).
5. **Results vary between scans.** Rappi appeared in one scan and not the next, due to site blocks and rate limits.

## 🐛 Issues encountered

| Issue | Solution |
|---|---|
| I mistyped the target email (an extra "O" at the end), so the results belonged to a different address | Re-run the scan after double-checking the target. **Lesson:** validate the input before drawing conclusions |
| Many unreachable sites (84 in the full scan) due to regional blocks or rate limits (403/timeout) | A normal limitation. It can be mitigated by filtering by category or using proxies (`-P`) |
| PDF export failed: `ReportLab is required for PDF generation` | Install the optional dependencies with `pip install "user-scanner[pdf]"`. In zsh (Kali's shell) the quotes are required because of the brackets |
| The Womanlog module flags any email as registered | Confirmed with a control test and the result was discarded |

## 🛡️ Security recommendations

What I learned about protecting my own digital footprint:

- **Review and close accounts I no longer use**, since every account is one more data point about me.
- **Use email aliases** or separate addresses for sign-ups, making it harder to link all my accounts together.
- **Check what my profile shows even when private:** full name and profile picture are visible to anyone.
- **Enable passkeys or 2FA** on important services such as Dropbox.
- **Use different usernames** on sensitive platforms.

## ✅ Conclusions

<!--
Write here in your own words, 4–6 lines. Some guiding questions:
- How exposed was your identity? Did anything surprise you?
- Why did the email reveal more than the username?
- What did you learn about the reliability of OSINT tools?
- What is this tool useful for in cybersecurity? (pentest reconnaissance, threat intelligence, auditing your own exposure)
- What will you change in your accounts after this lab?
-->

## 📚 References

- Official repository: https://github.com/kaifcodec/user-scanner
- PyPI: https://pypi.org/project/user-scanner/
- Python virtual environments: https://docs.python.org/3/library/venv.html

---

👤 **Author:** <!-- Your name --> · [GitHub](https://github.com/jacevedoaraya)
