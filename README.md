# ViệtTruck landing page

Static marketing site for **ViệtTruck**.

## Local preview

```powershell
npm run website
# http://localhost:4173
```

## Public URL

**https://fengmanchin890.github.io/viettruck-landing/**

Source of truth in this monorepo: `website/`.  
Live host: public repo [fengmanchin890/viettruck-landing](https://github.com/fengmanchin890/viettruck-landing).

### Publish updates

```powershell
npm run website:publish
# or: .\scripts\publish-landing.ps1
```

## Pages

| File | Purpose |
|------|---------|
| `index.html` | Landing |
| `privacy.html` | Chính sách bảo mật |
| `terms.html` | Điều khoản |
| `assets/hero.jpg` | Hero / OG image |
| `assets/qr.png` | QR → live site |
| `assets/favicon.png` | Favicon |

## Contact / download (edit `site-config.js`)

Single config: **`website/site-config.js`** (loaded by `index.html`).

- Zalo CSKH — users should message **Nhắn APK**
- Email / Play / APK direct / `landingUrl` / `appWebUrl`
- Web trial («Chủ hàng xem thử»): desktop only; hidden on mobile / driver path  
- QR tip: `?download=1` or `?role=driver` scrolls to download on phones  
- **Custom domain later:** change `landingUrl` / `appWebUrl` → `npm run website:publish` — see `docs/CUSTOM_DOMAIN.md`

## Analytics

Plausible snippet is commented in `index.html` — uncomment after creating a site at plausible.io.
