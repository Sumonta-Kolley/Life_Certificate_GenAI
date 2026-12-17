<div align="center">
 
# 🪪 Life Certificate Assistance
 
### A demo pension-assistance app: submit a life certificate, see exactly why it was rejected, and get plain-language help from Google Gemini.
 
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?logo=streamlit&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini%20AI-4285F4?logo=googlegemini&logoColor=white)
![Demo](https://img.shields.io/badge/Status-Educational%20Demo-F5C15D)
 
</div>
 
> ⚠️ **Demo only.** This is **not** an official government or bank portal. A "passed" result here is **not** pension approval. Never enter real PPO numbers, bank account numbers or personal documents.
 
---
 
## 📑 Table of Contents
 
- [✨ Features](#-features)
- [🧭 How It Works](#-how-it-works)
- [🧰 Tech Stack](#-tech-stack)
- [📂 Project Structure](#-project-structure)
- [🖥️ The Six Pages](#️-the-six-pages)
- [✅ The Verification Rules](#-the-verification-rules)
- [🗄️ The Database](#️-the-database)
- [🚀 Getting Started (Step by Step)](#-getting-started-step-by-step)
- [🧪 Try These Test Scenarios](#-try-these-test-scenarios)
- [⚙️ Customising the Project](#️-customising-the-project)
- [🧯 Troubleshooting](#-troubleshooting)
- [🔒 Privacy and Responsible Use](#-privacy-and-responsible-use)
- [📌 Known Limitations](#-known-limitations)
- [🗺️ Ideas for Improvement](#️-ideas-for-improvement)
- [📄 License](#-license)
 
---
 
## ✨ Features
 
| | Feature | Description |
|---|---|---|
| 🔎 | **Pensioner lookup** | Find a registered pensioner by PPO number and see a profile card. |
| 📝 | **Certificate submission** | Submit the PPO number, bank account number and IFSC code for checking. |
| ✅❌ | **Automatic verification** | The details are compared with the registered record, and every mismatch is listed in the rejection reason. |
| 🤖 | **AI rejection explainer** | Gemini turns a rejection reason into simple English with next steps. |
| 💬 | **AI pension guide** | Ask general questions about life certificates. The AI is told not to invent rules or claim it checked any records. |
| 📱 | **WhatsApp message preview** | A ready-to-send notification text is generated (it is shown, not sent). |
| 📧 | **Email notification** | Send the rejection notice by Gmail with one click. |
| 📊 | **Dashboard** | Totals for pensioners, submissions, approvals and rejections, with a chart. |
| 🗂️ | **History and records** | View every submission under a PPO number, and a list of pensioners with masked account numbers. |
| 🛡️ | **Built-in safety** | Clear demo disclaimers, AI safety instructions and parameterised database queries. |
 
---
 
## 🧭 How It Works
 
```mermaid
flowchart LR
    U["👤 User"] --> A["🖥️ app.py<br/>Streamlit interface"]
    A --> P["pensioner_service.py<br/>look up records"]
    A --> V["verification_service.py<br/>compare and save result"]
    A --> C["certificate_service.py<br/>history and reports"]
    A --> N["notification_service.py<br/>WhatsApp text"]
    A --> E["email_service.py<br/>Gmail SMTP"]
    A --> G["gemini_service.py<br/>AI explanations"]
    P --> D[("🗄️ SQLite<br/>database/pension.db")]
    V --> D
    C --> D
    G <--> GA["☁️ Google Gemini API"]
```
 
The project is split into small **service files**, each with one job, so the interface (`app.py`) stays easy to read.
 
---
 
## 🧰 Tech Stack
 
| Tool | Used for |
|---|---|
| **Python** | All application logic |
| **Streamlit** | Web interface |
| **SQLite** (`sqlite3`) | Storing pensioners and certificate submissions |
| **Pandas** | Tables and charts |
| **google-genai** | Google Gemini AI |
| **smtplib** (built into Python) | Sending email through Gmail |
| **python-dotenv** | Loading keys and passwords from `.env` |
 
---
 
## 📂 Project Structure
 
```text
pension-life-certificate-assistant/
├── app.py                    # 🖥️ Streamlit interface (6 pages)
├── database.py               # 🗄️ Connection and table creation
├── seed_data.py              # 🌱 Inserts dummy pensioner records
├── pensioner_service.py      # 👤 Look up pensioners
├── verification_service.py   # ✅ Compare details and save the result
├── certificate_service.py    # 📜 Submission history and reports
├── notification_service.py   # 📱 WhatsApp message text
├── email_service.py          # 📧 Send email through Gmail
├── gemini_service.py         # 🤖 Gemini explanations and guidance
├── requirements.txt          # 📋 Dependencies
├── .env                      # 🔑 Your keys (create this yourself, never upload it)
├── .gitignore                # 🚫 Keeps .env and the database out of GitHub
├── LICENSE                   # 📄 MIT License
├── README.md
└── database/
    └── pension.db            # 💾 Created automatically (don't upload)
```
 
> 📝 **File names matter.** The files import each other by name. If your copies have suffixes (such as `app_755bd1.py` or `database_dfbf73.py`), rename them to `app.py` and `database.py`.
 
---
 
## 🖥️ The Six Pages
 
Use the sidebar to move between them.
 
| Page | What it does |
|---|---|
| 📊 **Dashboard** | Shows pensioners, submissions, demo approvals and rejections, the 10 most recent submissions and an outcomes chart. |
| 📝 **Submit / Resubmit Certificate** | Find a pensioner by PPO number, then submit PPO, account number and IFSC. Shows the result, a WhatsApp preview and an email button when rejected. |
| 🤖 **AI Rejection Explanation** | Gemini explains the latest rejection: why it failed, what to check and how to resubmit. |
| 💬 **AI Pension Chatbot** | Ask general questions or tap a suggestion such as "What documents do I need?". |
| 📜 **Certificate History** | Look up every submission for a PPO number. |
| 🗂️ **Pensioner Records** | Lists registered pensioners, with account numbers masked (for example `XXXX9012`). |
 
---
 
## ✅ The Verification Rules
 
A submission is compared with the registered record. **All three** must match to pass.
 
| Check | How it is compared | Rejection message if wrong |
|---|---|---|
| **PPO number** | Ignores spaces and upper/lower case | PPO number does not match registered records. |
| **Bank account number** | Exact match after trimming spaces | Bank account number does not match. |
| **IFSC code** | Ignores spaces and upper/lower case | IFSC code does not match. |
 
- ❌ **REJECTED:** one or more checks failed. All reasons are combined into one message.
- ✅ **APPROVED (demo):** all checks passed. This only means the *demo* rules passed.
- Every submission, passed or rejected, is saved with a time stamp.
 
---
 
## 🗄️ The Database
 
SQLite creates the file `database/pension.db` for you on first launch.
 
```mermaid
erDiagram
    pensioners ||--o{ life_certificates : "submits"
    pensioners {
        int pensioner_id PK
        text name
        text ppo_number "unique"
        text date_of_birth
        text bank_name
        text account_number
        text ifsc
        text email
        text mobile
    }
    life_certificates {
        int certificate_id PK
        int pensioner_id FK
        text submitted_ppo
        text submitted_account
        text submitted_ifsc
        text status "APPROVED or REJECTED"
        text rejection_reason
        text submission_date
    }
```
 
- `ppo_number` is **unique**, so two pensioners can't share one.
- Foreign keys are turned on for every connection.
- All queries use `?` placeholders, which protects against SQL injection.
 
---
 
## 🚀 Getting Started (Step by Step)
 
### ✅ Prerequisites
 
- **Python 3.10 or newer**
- **pip**
- *(Optional, for the AI pages)* a **Gemini API key** from [Google AI Studio](https://aistudio.google.com/app/apikey)
- *(Optional, for emails)* a **Gmail account** with an **app password**
 
The core features work without either optional item.
 
---
 
### Step 1 · Get the project
 
```bash
git clone <your-repository-url>
cd pension-life-certificate-assistant
```
 
Or download the ZIP and extract it.
 
---
 
### Step 2 · Create a virtual environment
 
**Windows (PowerShell)**
 
```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```
 
**macOS / Linux**
 
```bash
python3 -m venv .venv
source .venv/bin/activate
```
 
✅ You should see `(.venv)` at the start of your prompt.
 
---
 
### Step 3 · Install dependencies
 
Create a file named `requirements.txt` with these lines:
 
```text
streamlit
pandas
python-dotenv
google-genai
```
 
Then install:
 
```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```
 
---
 
### Step 4 · Create the sample data 🌱
 
The app creates empty tables when it starts, but it does **not** add pensioners by itself. Run this once:
 
```bash
python seed_data.py
```
 
You should see `Dummy pensioner records inserted successfully.` It is safe to run again, because existing records are not duplicated.
 
> ⚠️ **Before you upload to GitHub,** open `seed_data.py` and replace the phone numbers and email addresses with clearly fake ones (for example `demo.pensioner1@example.com` and `9000000001`). See [Privacy and Responsible Use](#-privacy-and-responsible-use).
 
---
 
### Step 5 · Add your keys 🔑 (optional)
 
Create a file named **`.env`** in the project folder:
 
```env
GEMINI_API_KEY=your_gemini_key_here
GEMINI_MODEL=gemini-3.6-flash
SENDER_EMAIL=your_gmail_address@gmail.com
SENDER_APP_PASSWORD=your_gmail_app_password
```
 
| Variable | Needed for |
|---|---|
| `GEMINI_API_KEY` | The two AI pages |
| `GEMINI_MODEL` | Optional. Leave it out to use the built-in default. |
| `SENDER_EMAIL` and `SENDER_APP_PASSWORD` | The "Send email notification" button |
 
- No quotes and no spaces around `=`.
- The file name starts with a dot and has no other extension (not `.env.txt`).
- `SENDER_APP_PASSWORD` is a Gmail **app password**, not your normal Gmail password. In your Google account's security settings, turn on 2-Step Verification, then create an app password. Google may rename these menus, so check Google's help pages if needed.
 
> 🔒 **Never upload `.env` to GitHub.** It holds your API key and email password. Add it to `.gitignore` first (see Troubleshooting).
 
---
 
### Step 6 · Launch the app 🚀
 
```bash
streamlit run app.py
```
 
Open the URL Streamlit prints (usually **http://localhost:8501**).
 
> If `streamlit` isn't found, use `python -m streamlit run app.py`.
 
---
 
## 🧪 Try These Test Scenarios
 
Sample PPO numbers created by `seed_data.py`: `PPO202400123`, `PPO202400456`, `PPO202400789` and `PPO202400124`.
 
| Scenario | Steps | Expected result |
|---|---|---|
| ✅ **Passing submission** | Open **Submit / Resubmit**, search `PPO202400456`, and submit without changing anything. | "Local demo checks passed", with a success message. |
| ❌ **Wrong account number** | Search `PPO202400456`, change one digit in the account number, submit. | Rejected: "Bank account number does not match." |
| ❌ **Several mistakes** | Change both the account number and the IFSC. | Rejected, with both reasons in one message. |
| 🔤 **Case does not matter** | Type the IFSC in lowercase and submit. | Still passes, because IFSC is compared ignoring case. |
| 🤖 **Explain a rejection** | After a rejection, open **AI Rejection Explanation** and click **Explain this rejection**. | A simple explanation with next steps (needs the Gemini key). |
| 💬 **Ask the guide** | Open **AI Pension Chatbot** and tap a suggestion. | A general answer that tells you to confirm details with your bank or pension authority. |
| 📜 **Check history** | Open **Certificate History** and enter the PPO number. | A table of past submissions with ✅ and ❌ icons. |
 
> 💡 The submission form is **pre-filled with the registered values**, so you have to edit a field to create a mismatch.
 
---
 
## ⚙️ Customising the Project
 
| What to change | Where |
|---|---|
| **Verification rules** | `verify_certificate()` in `verification_service.py` |
| **Sample pensioners** | The `pensioners` list in `seed_data.py` |
| **AI behaviour and safety rules** | `system_instruction` and the prompts in `gemini_service.py` |
| **AI creativity and length** | `temperature=0.3` and `max_output_tokens=700` |
| **Gemini model** | `GEMINI_MODEL` in `.env` |
| **Email text** | `send_pension_email()` in `email_service.py` |
| **WhatsApp text** | `notification_service.py` |
| **Colours and fonts** | The `<style>` block at the top of `app.py` |
 
---
 
## 🧯 Troubleshooting
 
| Problem | Fix |
|---|---|
| "No matching demo record" for every PPO | The sample data hasn't been created. Run `python seed_data.py` (Step 4). |
| `ModuleNotFoundError: No module named 'database'` (or another project file) | A file still has a suffix in its name. Rename it to the exact name shown in Project Structure. |
| `GEMINI_API_KEY is missing in the .env file` | Create `.env` next to `app.py` with `GEMINI_API_KEY=...`, then restart the app. |
| "Gemini request failed" with `API key not valid` | Copy a fresh key from Google AI Studio and check for extra spaces or quotes. |
| "Gemini request failed" mentioning the model | The default model name may not be available to you. Set `GEMINI_MODEL` in `.env` to a current Gemini model. |
| Quota or rate-limit error | Wait a minute, or check your usage limits in Google AI Studio. |
| "Gmail settings are missing in .env." | Add `SENDER_EMAIL` and `SENDER_APP_PASSWORD` to `.env`. |
| "Email could not be sent" with an authentication error | Use a Gmail **app password** (not your normal password), with 2-Step Verification turned on. |
| Warnings about `use_container_width` | Newer Streamlit versions are replacing it. It's only a warning, and you can switch to `width="stretch"`. |
| The "Send email notification" button seems to do nothing | Check for a red message under the button. The most common cause is missing `.env` settings. |
| Want a fresh start | Stop the app, delete `database/pension.db`, then run `python seed_data.py` again. |
| `streamlit` not recognised | Use `python -m streamlit run app.py`. |
 
### Keep your secrets private (`.gitignore`)
 
Create a `.gitignore` file containing:
 
```text
.venv/
__pycache__/
*.pyc
.env
database/
```
 
---
 
## 🔒 Privacy and Responsible Use
 
- 🚫 **This is not an official system.** Don't use it to submit real life certificates or to make decisions about anyone's pension.
- 🎭 **Use only fake data.** Don't enter real PPO numbers, bank account numbers, Aadhaar numbers, passwords or OTPs.
- 📧 **The email button sends real emails.** Whatever address is in the pensioner record receives a message. Use addresses you own for testing, and never real people's addresses without their permission.
- 📤 **AI requests leave your computer.** The pensioner's name, the rejection reason and any question you type are sent to Google's Gemini service. The AI is also instructed never to ask for OTPs, passwords, Aadhaar numbers or full bank details.
- 🔑 **Protect your `.env` file.** It contains your API key and email app password. If either is ever exposed, delete the key or password and create a new one.
- 🗑️ **Before uploading,** remove `database/pension.db` and any real contact details from `seed_data.py`.
 
---
 
## 📌 Known Limitations
 
- 🔓 **No login.** Anyone who knows a PPO number can look up the record and submit a certificate. A real system needs proper authentication.
- 🧪 **Only simple checks.** Verification just compares three typed values. It doesn't check a real life certificate, biometrics, a bank, or any government service.
- 🔢 **Account numbers in history.** The Pensioner Records page masks account numbers, but Certificate History shows the account number that was submitted.
- 📱 **WhatsApp is a preview.** The message text is generated but never sent.
- 📧 **Gmail only.** Email uses Gmail's SMTP server and an app password.
- 🧱 **HTML built from data.** Some profile cards are built with record values inside HTML. That's fine for dummy data, but real data would need escaping.
- 🤖 **AI can be wrong.** Treat explanations as general guidance and confirm with the bank or pension authority.
- 🎓 This is a learning project, not a production application.
 
---
 
## 🗺️ Ideas for Improvement
 
- [ ] Add a login for pensioners and a separate admin view
- [ ] Mask account numbers in the history table too
- [ ] Add a form to register new pensioners
- [ ] Add reminders for pensioners whose certificate is due
- [ ] Send the WhatsApp message through an official messaging service
- [ ] Add CSV export for reports
- [ ] Add automated tests for `verify_certificate()`
- [ ] Support more languages (for example Hindi and Bengali) in AI explanations
- [ ] Deploy on Streamlit Community Cloud (keep keys in Streamlit secrets, and use fake data only)
 
---
 
## 📄 License
 
This project is licensed under the [MIT License](LICENSE).
 
---
 
<div align="center">
 
**Built for learning 🎓 · Powered by Streamlit 🎈, SQLite 🗄️ and Google Gemini ✨ · Clear answers, kindly explained 🪪**
 
⭐ If this project helped you, consider giving it a star!
 
</div>
 
