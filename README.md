# JEDEX Express — Product Site

Bilingual (English / Arabic) product page for **JEDEX Express**, a two-sided delivery
platform for the Arabian Gulf built with Flutter.

**Live site:** https://mhammedkh20.github.io/jedex-express/
**Download the APK:** https://mhammedkh20.github.io/jedex-express/get/

---

## What's here

| Path | Purpose |
|---|---|
| `index.html` | The whole page — markup, styles and scripts in one self-contained file |
| `screenshots/` | 32 unretouched captures from the running app |
| `get/` | Short redirect target for the QR code → jumps to the APK release asset |
| `assets/fonts/` | Poppins + Noto Sans Arabic — the same typefaces the app ships |
| `assets/images/` | App icon, vehicle renders, GCC flags, payment marks |

## Brand

Taken directly from `lib/core/utils/app_colors.dart`:

- Navy `#0E2944` — primary
- Red `#ED4445` — accent
- Grey `#717171`, surfaces `#FAFAFA` / `#F3F3F3`

## The app

- **Two roles in one binary** — sender and captain, switchable from the profile
- **Six GCC markets** — Saudi Arabia, UAE, Kuwait, Qatar, Bahrain, Oman
- **Four vehicle classes** — Small Car, Dry Dina, Cold Dina, Big Trailer
- **3-hour pickup / 3-hour delivery SLA** with automatic settlement deductions
- **Barcode-verified pickup**, live route map, order-pinned chat with voice notes
- **Tax invoices** on both sides of every completed order
- Flutter · BLoC/Cubit · full Arabic + English with RTL mirroring

## Notes

The APK is published as a **GitHub Release asset**, not committed to the repo.
The QR code on the page points at `/get/`, which redirects to the current release —
so the printed code keeps working when a new build is published.
