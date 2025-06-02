# How to Get Your TOTP Secret from GitHub for ESP32/Python Authenticator

This guide explains how to extract your TOTP (Time-based One-Time Password) secret from GitHub's 2FA setup page, so you can use it with your ESP32 hardware authenticator or Python script.

## Steps

### 1. Go to GitHub 2FA Settings
- Visit [https://github.com/settings/security](https://github.com/settings/security)
- Click **Enable two-factor authentication** if you haven't already.

### 2. Choose "Set up using an app"
- When prompted, select **Set up using an app**.
- GitHub will show a QR code and a link to "enter this text code instead".

### 3. Get the Secret (Manual Entry)
- Click the link or button that says something like "enter this text code instead" or "Can't scan the QR code?".
- GitHub will display a string of letters and numbers (usually 16 or more characters). This is your **Base32 secret**.
- Example: `UPTRKU4GPSS2WO5O`

### 4. Save the Secret
- Copy this secret and keep it safe. You will use it in your ESP32 or Python code as the value for `secret32`.

### 5. Use the Secret in Your Code
- In your code, set:
  ```python
  secret32 = 'YOUR_GITHUB_SECRET_HERE'
  ```
  or in C++:
  ```cpp
  const char* secret32 = "YOUR_GITHUB_SECRET_HERE";
  ```

### 6. Complete GitHub 2FA Setup
- When GitHub asks for a 6-digit code, run your ESP32 or Python script to generate the code using your secret.
- Enter the generated code into GitHub to finish enabling 2FA.

## Tips
- You can use the same secret in any TOTP-compatible app or device.
- Keep your secret private! Anyone with this secret can generate valid 2FA codes for your account.

---

This method lets you use your own hardware or script for GitHub 2FA, without needing a phone authenticator app.
