## UniRoute (Static Website)

### تشغيل الموقع محليًا (مهم لتسجيل Google)
Google Sign-In لا يعمل من `file://`، لازم تشغّل الموقع على `http://localhost`.

1) تثبيت الاعتماديات:

```bash
npm install
```

2) تشغيل السيرفر:

```bash
npm run dev
```

بعدها افتح `http://localhost:5173/auth.html`

### تفعيل تسجيل الدخول عبر Google (حقيقي)
1) افتح Google Cloud Console واعمل OAuth Client ID (Web).
2) أضف Authorized JavaScript origins:
- `http://localhost:5173`
3) انسخ الـ Client ID وضعه في الملف:
- `config/auth.providers.js`

```js
window.URouteAuthProviders = {
  googleClientId: "PUT_YOUR_CLIENT_ID_HERE"
};
```

### ملاحظة Apple / iCloud
Sign in with Apple يحتاج Apple Developer setup + Redirect URI، لسه مش مربوط في المشروع.

