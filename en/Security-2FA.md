[English](Home.md) | [中文](../zh-CN/安全-双因素认证.md) | [Back to Directory](Home.md)

---

# Two-Factor Authentication (2FA)

Two-Factor Authentication (2FA) provides an additional layer of security for your Gocron account by requiring a second form of verification beyond your password.

## Overview

Gocron supports Time-based One-Time Password (TOTP) authentication, which is compatible with popular authenticator apps such as:
- Google Authenticator
- Microsoft Authenticator
- Authy
- 1Password
- Bitwarden

## Features

- **Enhanced Security**: Protects your account even if your password is compromised
- **TOTP Standard**: Uses industry-standard Time-based One-Time Password algorithm
- **QR Code Setup**: Easy setup with QR code scanning
- **Manual Key Entry**: Alternative setup method for manual key entry
- **Multilingual Support**: Full internationalization support (Chinese/English)

## Enabling 2FA

### Prerequisites
- A smartphone or device with an authenticator app installed
- Access to your Gocron account

### Step-by-Step Guide

1. **Access 2FA Settings**
   - Log in to your Gocron account
   - Navigate to User Settings → Two-Factor Authentication

2. **Enable 2FA**
   - Click the "Enable 2FA" button
   - A setup dialog will appear with a QR code and secret key

3. **Configure Your Authenticator App**
   - **Option 1**: Scan the QR code with your authenticator app
   - **Option 2**: Manually enter the secret key into your authenticator app

4. **Verify Setup**
   - Enter the 6-digit verification code from your authenticator app
   - Click "Confirm" to complete the setup

5. **Confirmation**
   - You will see a success message confirming 2FA is enabled
   - Your account is now protected with two-factor authentication

## Using 2FA for Login

Once 2FA is enabled:

1. Enter your username and password as usual
2. You will be prompted for a 2FA verification code
3. Open your authenticator app and enter the 6-digit code
4. Complete the login process

## Disabling 2FA

### Important Warning
Disabling 2FA reduces your account security. Only disable if absolutely necessary.

### Steps to Disable

1. **Access 2FA Settings**
   - Navigate to User Settings → Two-Factor Authentication

2. **Initiate Disable Process**
   - Click the "Disable 2FA" button
   - A confirmation dialog will appear

3. **Verify Identity**
   - Enter the current 6-digit code from your authenticator app
   - Click "Confirm Disable"

4. **Confirmation**
   - 2FA will be disabled and you'll see a confirmation message

## API Endpoints

For developers integrating with Gocron's 2FA system:

### Get 2FA Status
```http
GET /user/2fa/status
```

### Setup 2FA
```http
POST /user/2fa/setup
```
Returns QR code and secret key for setup.

### Enable 2FA
```http
POST /user/2fa/enable
Content-Type: application/json

{
  "secret": "your-secret-key",
  "code": "123456"
}
```

### Disable 2FA
```http
POST /user/2fa/disable
Content-Type: application/json

{
  "code": "123456"
}
```

## Security Best Practices

### For Users
- **Backup Codes**: Save your secret key in a secure location as backup
- **Secure Device**: Keep your authenticator device secure and locked
- **Regular Updates**: Keep your authenticator app updated
- **Multiple Devices**: Consider setting up the same account on multiple devices

### For Administrators
- **Mandatory 2FA**: Consider requiring 2FA for all administrator accounts
- **Regular Audits**: Periodically review which users have 2FA enabled
- **Security Training**: Educate users about 2FA benefits and proper usage

### Error Messages

| Error | Meaning | Solution |
|-------|---------|----------|
| "Verification code is incorrect" | The 6-digit code is wrong | Check time sync and enter current code |
| "2FA not enabled" | Trying to disable when not enabled | Enable 2FA first |
| "User not found" | Account issue | Contact administrator |
| "Failed to generate 2FA key" | Server error | Try again or contact support |

## Technical Implementation

### Backend (Go)
- Uses `github.com/pquerna/otp/totp` library
- Supports TOTP with 30-second time windows
- Stores encrypted secret keys in database
- Full internationalization support

### Frontend (Vue.js)
- Modern Vue 3 Composition API implementation
- Responsive design with Element Plus UI
- Real-time QR code generation
- Clipboard integration for secret key copying

### Security Features
- Secret keys are securely generated and stored
- Time-based validation prevents replay attacks
- Proper error handling and user feedback
- CSRF protection on all endpoints

## Version History

- **v1.1+**: Full 2FA implementation with TOTP support
- **Latest**: Complete internationalization and modern Vue.js frontend

---

For additional security measures, see also: [TLS Mutual Authentication](Security-TLS.md)