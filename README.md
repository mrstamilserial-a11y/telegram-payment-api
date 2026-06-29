# Telegram Video Live Stream Web App (Premium Client & Admin Panel)

A high-fidelity, full-stack **Telegram Web App** for interactive premium video streaming. It incorporates a gorgeous dark glassmorphic client interface, automated and mock Telegram profile logins, a robust video streaming player with a strict 30-second preview limit, secure Cashfree Payment Gateway order creation & verification, and an Admin Panel workspace to upload and manage streams.

This project includes a **Local Developer & Production Backend**: Runs in a Cloud Run Node/Express container with persistent SQLite/JSON file databases (`db.json`) and **ImageKit integration** for direct, unlimited media storage with optimized video CDN delivery.

---

## 🚀 Key Features

### 1. Telegram Authentication Integration
- **Direct Mode**: Automatically extracts Telegram user metadata, circular avatars, and usernames from `window.Telegram?.WebApp`.
- **Developer Simulator Widget**: Includes an elegant in-app Telegram Profile Simulator in non-Telegram contexts. Instantly toggle between a regular user, premium subscriber, or system admin profile to test access boundaries easily.

### 2. Stream Showcase (Client View)
- Premium dark UI decorated with neon glows, glowing buttons, and animated bento elements.
- Staggered stream grids displaying high-definition featured feeds, live viewer statistics, custom status badges, and price metrics (INR).
- Responsive mobile layout optimized for direct in-app Telegram browser viewports.

### 3. Smart Video Media Player
- Simulates continuous real-time live-stream broadcasts.
- **30-Second Trial Limit**: Allows non-purchased users to watch the first 30 seconds of any premium stream.
- **Seeker Security**: Actively intercepts seek/forward commands to prevent bypassing trial limits.
- **Trial Lockout Panel**: Automatically pauses at exactly 30 seconds and renders an elegant glassmorphism premium unlock modal.

### 4. Cashfree Payment Gateway Integration
- Creates secure payment orders through the backend APIs.
- **Dual Flow Gateway**:
  - If Cashfree secrets are set in `.env`, the player loads the real **Cashfree Web SDK v3** and initiates a secure payment drawer.
  - If secrets are empty, it loads a beautiful **Sandbox cashfree Checkout Simulator** inside the app. You can test Credit Cards and UPI (including dynamic QR codes) to verify full database writebacks!
- Real-time confirmation resumes playback from the exact paused position.

### 5. Secure Admin Panel Workspace
- Guarded by a secure passcode login barrier (default: `admin123`).
- **Interactive Uploader**: Lets admins upload videos (MP4) and thumbnail images directly. Files are uploaded directly to **ImageKit** with a lightning-fast CDN fallback.
- **Metadata Editor**: Set titles, detailed stream descriptions, and INR access fees.
- **Publish Toggle & Deletion**: Instantly toggle stream availability or remove content.
- **Bento Analytics Dashboard**: Displays total registered users, published video feeds, system transaction earnings, and purchase count.

---

## 📁 Directory Structure

```
├── .env.example                # Shared environment templates
├── db.json                     # Local Express-backed JSON database
├── package.json                # Project dependencies and script runner
├── server.ts                   # Express server file uploader & Cashfree route proxy
├── tsconfig.json               # TypeScript configuration
├── vite.config.ts              # Vite asset bundler configuration
└── src/                        # Client-side React files
    ├── main.tsx                # Client app entrypoint
    ├── index.css               # Global styling, Google Fonts, & Tailwind theme
    ├── types.ts                # Shared TypeScript structures
    ├── App.tsx                 # Core layout router (Client vs Admin views)
    └── components/
        ├── Header.tsx          # Telegram profile syncer & simulator panel
        ├── VideoCard.tsx       # Live-badge stream display card
        ├── VideoPlayer.tsx     # Secure trial player, chat ticker, & Cashfree simulator
        └── AdminPanel.tsx      # Bento dashboard & stream metadata editor
```

---

## 🛠️ Relational Database Schema

The database structures contain four core relational tables:

### Users
- `id` (Text, Primary Key): Synced Telegram user ID.
- `first_name` (Text): User's primary name.
- `last_name` (Text): User's family name.
- `username` (Text): Unique Telegram handle.
- `photo_url` (Text): Link to profile avatar.
- `role` (Text): Access privileges (`'user'` or `'admin'`).
- `created_at` (Text): Registration timestamp.

### Videos
- `id` (Text, Primary Key): Unique stream ID.
- `title` (Text): Broadcast title.
- `description` (Text): Broadcaster's description.
- `price` (Real): INR price value.
- `video_url` (Text): Stream source (ImageKit CDN or external MP4).
- `thumbnail_url` (Text): Image banner.
- `is_published` (Integer): Draft indicator (0/1).
- `created_at` (Text): Listing timestamp.

### Purchases
- `id` (Text, Primary Key): Purchase record ID.
- `user_id` (Text, FK): Associated purchaser.
- `video_id` (Text, FK): Associated unlocked video stream.
- `purchase_date` (Text): Successful invoice timestamp.

### Payments
- `id` (Text, Primary Key): Log transaction ID.
- `user_id` (Text, FK): Buyer ID.
- `video_id` (Text, FK): Target stream ID.
- `order_id` (Text, Unique): Cashfree tracking ID.
- `amount` (Real): Billed amount.
- `currency` (Text): Billed currency (INR).
- `status` (Text): Gateway state (`'PENDING'`, `'PAID'`, or `'FAILED'`).
- `created_at` (Text): Initialization timestamp.

---

## 💻 Local Quickstart

To run the full-stack system locally in your development container:

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Configure Environment Variables** (Optional, falls back to simulation mode if omitted)
   Create a `.env` file at the root:
   ```env
   CASHFREE_APP_ID="your_real_app_id"
   CASHFREE_SECRET_KEY="your_real_secret_key"
   CASHFREE_SANDBOX="true"
   IMAGEKIT_PUBLIC_KEY="your_imagekit_public_key"
   IMAGEKIT_PRIVATE_KEY="your_imagekit_private_key"
   IMAGEKIT_URL_ENDPOINT="https://ik.imagekit.io/your_imagekit_id"
   ```

3. **Start Development Server**
   ```bash
   npm run dev
   ```

4. **Access UI**
   Open [http://localhost:3000](http://localhost:3000) in your browser.
