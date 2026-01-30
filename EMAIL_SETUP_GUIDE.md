# Gmail App Password Setup Guide

## Quick Setup (5 minutes)

### Step 1: Enable 2-Step Verification
1. Go to https://myaccount.google.com/security
2. Click on **"2-Step Verification"**
3. Follow the prompts to enable it (if not already enabled)

### Step 2: Create App Password
1. Go to https://myaccount.google.com/apppasswords
2. Sign in if prompted
3. In the "Select app" dropdown, choose **"Mail"**
4. In the "Select device" dropdown, choose **"Other (Custom name)"**
5. Type: **"Patient Monitoring System"**
6. Click **"Generate"**

### Step 3: Copy the Password
- You'll see a 16-character password like: `abcd efgh ijkl mnop`
- **Copy this password** (you can copy it with or without spaces)

### Step 4: Update config.py
1. Open: `backend/config.py`
2. Find the line: `SMTP_PASSWORD = ''`
3. Paste your app password between the quotes:
   ```python
   SMTP_PASSWORD = 'abcdefghijklmnop'  # Remove spaces when pasting
   ```
4. Save the file

### Step 5: Restart the Backend
```bash
cd backend
python app.py
```

## ✅ Email Alerts Are Now Enabled!

### What Emails Will You Receive?

You'll get email notifications for:
- **Critical Alerts**: Falls
- **Warning Alerts**: Immobility (3, 5, 10 minutes), Unsafe posture

### Email Format
```
Subject: [CRITICAL] Patient Alert: fall

Patient Monitoring System Alert

Type: fall
Severity: critical
Time: 2026-01-30T15:27:01+05:30

Message: Fall detected with 95.0% confidence

Please check the dashboard for more details.
```

## Troubleshooting

### "Authentication failed" error
- Make sure you're using an **App Password**, not your regular Gmail password
- Verify 2-Step Verification is enabled
- Check that the password has no spaces

### Not receiving emails
- Check your spam/junk folder
- Verify `ALERT_EMAIL_RECIPIENTS` contains your email
- Check backend console for error messages

### Want to add more recipients?
Edit `config.py`:
```python
ALERT_EMAIL_RECIPIENTS = [
    'mohantyshubhranshu2005@gmail.com',
    'another.email@example.com',
    'third.email@example.com'
]
```

## Security Notes
- ⚠️ Never share your App Password
- ⚠️ Don't commit `config.py` with the password to Git
- ✅ App Passwords are safer than using your main password
- ✅ You can revoke App Passwords anytime from your Google Account

## Testing Email Alerts

1. Start the backend server
2. Start the frontend
3. Click the "Test Alerts" buttons in the dashboard
4. Check your email inbox for alert notifications

---

**Current Configuration:**
- Email: mohantyshubhranshu2005@gmail.com
- Recipients: mohantyshubhranshu2005@gmail.com
- Status: ✅ Enabled (waiting for App Password)
