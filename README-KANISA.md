# Kanisa Smart — Source Package v5

This archive is the successor to `kanisa-smart-src-v4.zip`. It contains the full,
working source of the Kanisa Smart church management app **including the live
SwalaSMS gateway integration and the strengthened, clearly visible color
gradients across every dashboard and the navigation bars**.

## What is new since `kanisa-smart-src-v4.zip`

**Gradient boxes now read clearly + navigation bars join the color language:**
- Card gradient washes strengthened ~2.5x on the main dashboard and every
  sub-page (`CARD_SKINS` in `dashboard-view.tsx`, `TONE_SKIN` in
  `page-theme.tsx`) — each box now shows a clearly visible pastel sweep from
  its tinted corner into the card (amber / deep-green / teal / mint / emerald /
  violet / rose / fuchsia / orange / stone — no blues), with matching vivid
  hue glows in dark mode.
- **Navigation bars got the same treatment:**
  - Sidebar (`ks-sidebar-skin`): mint / amber / violet halos strengthened and
    a slightly deeper white → mint base, still with the slow drift animation.
  - NEW `ks-topbar-skin`: the sticky top navigation now carries a soft
    left → right brand-mint gradient with a whisper of amber (light) and a
    deep-green glow (dark) — applied to both the church shell and the
    Super-Admin shell headers, replacing the flat `bg-background` bar.
  - Super-Admin content area now also sits on the tinted `ks-app-bg` canvas
    (previously flat white).
- The main hero box ("Welcome back") on the dashboard is untouched — same
  colors as before, exactly as requested.

## What is new since `kanisa-smart-src-v3.zip` (v4 content)

**Diverse color theming across every page** (previously only the main
dashboard had it):
- New shared theming library `src/components/app/views/shared/page-theme.tsx`
  — `PageHero` (section welcome banner) + `StatCard` (KPI tile) +
  `statStyle()`/`toneStyle()` helpers.
- 8 hero tone variants added to `globals.css` (`ks-hero-green|amber|teal|rose|
  violet|fuchsia|orange|stone`) — one dominant hue per section, brand-adjacent
  family (no blues), full dark-mode support.
- All ~30 church + platform views converted: Bulk Messaging (fuchsia), Members
  (amber), Newcomers (violet), New Believers (teal), Giving (green), Pledges
  (orange), Events (rose), Attendance (teal), SMS Wallet/Sender IDs,
  Platform Overview & all Owner pages, etc.
- Every page's stat row cycles hues per tile — no more four identical white
  boxes; icon chips, gradient washes and brand pill CTAs match the dashboard.
- Fixed: Platform Overview "Gateway SMS" tile now shows the live Swala balance
  (was stuck on "Mock"); hydration warning from loading skeletons fixed.

## What is new since `kanisa-smart-src-v2.zip` (v3 content)

1. **SwalaSMS live gateway (real SMS)**
   - Full SwalaSMS Bearer API client — `src/lib/swala.ts`
     (single send `POST /v1/sms/messages`, bulk `POST /v2/sms/send-bulk`,
     balance `GET /v1/balance`, sender IDs, profile, topups, HMAC-SHA256
     webhook verification).
   - `src/lib/sms.ts` dispatch priority: **SwalaSMS → DB-stored gateway →
     legacy env gateway → mock**. Every outbound path goes live through Swala:
     bulk messages, login OTP, platform alerts.
   - Credentials in `.env` (already configured in this package):
     - `SMS_PROVIDER=swala`
     - `SWALA_SMS_API_KEY=swl_live_…` (live key)
     - `SMS_OTP_SENDER=KANISAsmart`
   - Approved Sender ID **KANISAsmart** (works in Tanzania out of the box).
     Sender IDs are now case-preserving (mixed case allowed) in both the
     platform settings and church application forms.

2. **Platform SMS dashboards (Owner)**
   - Gateway balance read live from Swala (`/api/platform/gateway-balance`).
   - Swala summary + overview endpoints, per-church SMS stats, credit
     purchase orders, sender-ID approvals — `/api/platform/swala/*`,
     `/api/platform/sms*`.
   - Delivery-report webhook endpoint ready: `/api/webhooks/swala`
     (set `SWALA_WEBHOOK_SECRET` + configure the webhook URL in the Swala
     portal to receive DELIVERED/FAILED statuses).

3. **Content polish**
   - Swahili + English string consistency pass (Newcomer wording, brand
     naming `KANISAsmart`, unified terminology).
   - EN/SW dictionaries aligned 1834/1834 keys.

## Run it

```bash
bun install
bun run db:push   # regenerate client if needed
bun run dev       # http://localhost:3000
```

The included `db/custom.db` has sample data; `.env` already contains the live
SwalaSMS key — sending costs real gateway credits (wallet balance is shown in
Admin → SMS settings / Gateway overview).

## Test credentials

| Role  | Email                  | Password   |
|-------|------------------------|------------|
| Owner | owner@kanisasmart.app  | Super123!  |
| Admin | admin@grace.co.tz      | Admin123!  |

(Grace Community Church, wallet 381 credits in the bundled DB)

Portal login: use a member phone from the church — the verification code is
displayed on screen while the gateway is in test mode; with the live gateway
configured the code arrives by real SMS.

## Stack

Next.js 16 (App Router) + TypeScript + Tailwind v4 + shadcn/ui +
Prisma (SQLite, `db/custom.db`) + react-query + framer-motion + lucide + sonner.
Bilingual i18n lives in `src/lib/i18n/dictionaries.ts` (`useI18n()`).
