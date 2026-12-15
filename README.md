# Python-Automated-Email-Sender
A Python script that automates personalized emails and PDF attachments using Gmail SMTP.

# Automated Email Sender

I built this Python script to request project updates from multiple people without writing each email by hand. Each person gets a separate message with their name, project, known issue, and PDF report.

# Example

The first entry in `contacts.py` produces this email.

| Field | Example |
| --- | --- |
| To | john.doe@example.com |
| Subject | Project A Status Update |
| Attachment | file-sample.pdf |

> Hello John Doe,
>
> Could you send me a status update on Project A?
>
> We are on track to meet our deadlines. Please let me know how you are addressing the known issue (Issue 1) and whether it could affect the schedule.
>
> Please also share your feedback on the attached report.

# How it works

1. The `email` script loads the sender's Gmail address and app password from `.env` using `python-dotenv`.
2. A `for` loop checks that every contact's PDF exists. If a report is missing, the script stops before sending any emails.
3. Python's `smtplib` opens an encrypted connection to Gmail on port 465 and signs in once.
4. A second loop creates a new `EmailMessage` for each contact. It fills in the subject and body, attaches the matching PDF, and sends the message.

# Run it on Windows

Open PowerShell in the project folder. You'll need Python 3 and a Gmail account that supports [Google app passwords](https://myaccount.google.com/apppasswords).

# 1. Install the dependency

```powershell
python -m pip install python-dotenv
```

# 2. Set up the sender

If you don't already have a `.env` file, copy the sample.

```powershell
Copy-Item .env.example .env
```

Open `.env` and replace both placeholders. Use a Gmail app password for `appsw`. Keep your regular Google password out of this file.

```dotenv
from_email=sender@example.com
appsw=your_app_password
```

Keep `.env` private. The included `.gitignore` excludes it from Git. If you upload files manually, share only `.env.example` as the settings template.

# 3. Choose the recipients and reports

In `contacts.py`, each dictionary in the `business_contacts` list describes one email. For a first test, keep just one entry and replace the sample address with your own.

```python
business_contacts = [
    {
        "name": "John Doe",
        "email": "john.doe@example.com",
        "project": "Project A",
        "report": "file-sample.pdf",
        "known_issue": "Issue 1"
    }
]
```

Put the PDF in the same folder as the script. Match the filename exactly, including hyphens and the `.pdf` extension. Review the report before sending it. Keep real contact details and private reports out of the public repository.

# 4. Send the emails

> **This command sends real email immediately.** Check each address and its matching report before running it.

```powershell
python email
```

The script is named `email` without a `.py` extension. It prints a success message for each email Gmail accepts.

