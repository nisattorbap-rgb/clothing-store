# WearStyle — Node.js Clothing Store (সম্পূর্ণ ফ্রি)

Premium emerald/gold clothing e-commerce. Zero dependencies — শুধু Node.js।
কোনো পেইড হোস্টিং/ডোমেইন লাগবে না।

## ফিচার
- হিরো, পণ্যের গ্রিড, ক্যাটাগরি ফিল্টার, সার্চ, দাম অনুযায়ী সাজানো
- পণ্যের বিস্তারিত (সাইজ বেছে কার্টে যোগ), কার্ট, COD অর্ডার ফর্ম
- বাংলা + English UI, মোবাইল-রেসপন্সিভ
- পণ্যের ডেটা `data/products.json`-এ — এডিট করলেই সাইট বদলাবে (admin-lite)

## লোকালে চালানো
```bash
node server.js   # http://localhost:3000
```

## ফ্রি হোস্টিং — দুইটা পথ

### পথ ১: GitHub Pages (শুধু ওয়েবসাইট, ফ্রি চিরদিন)
1. GitHub-এ নতুন repository বানান (যেমন `wearstyle`), এই ফোল্ডারের সব ফাইল push করুন।
2. Repo → Settings → Pages → Source: `main` branch, folder: `/docs` → Save।
3. কয়েক মিনিটে সাইট লাইভ: `https://<আপনার-username>.github.io/wearstyle/`
- নোট: Pages-এ সার্ভার লাগে না — পণ্য ও অর্ডার সরাসরি Supabase থেকে/তে যায় (`docs/config.js`)। Supabase বন্ধ থাকলে `docs/products.json` স্ন্যাপশট দেখাবে।

### পথ ২: Render (Node সার্ভারসহ, ফ্রি প্ল্যান) — অর্ডারসহ পুরো ফিচার
1. render.com-এ GitHub দিয়ে সাইন আপ (ফ্রি)।
2. New → Web Service → এই repo বেছে নিন।
3. Build command: (খালি) · Start command: `node server.js` · Instance: Free।
4. Deploy — লিংক পাবেন `https://wearstyle.onrender.com` ধরনের।
- নোট: ফ্রি প্ল্যানে সাইট ঘুমিয়ে থাকে, প্রথম খুলতে ~৩০ সেকেন্ড লাগতে পারে। অর্ডার `data/orders.json`-এ জমে (ফ্রি প্ল্যানে redeploy-এ মুছে যেতে পারে — স্থায়ী ডাটাবেস পরে যোগ করা যাবে)।

## API
- `GET /api/products` — সব পণ্য
- `POST /api/orders` — `{name, phone, address, items, total}` → `{ok, id}`
- `GET /api/health`

## পণ্যের ছবি
এখন CSS গ্রেডিয়েন্ট + ইমোজি প্লেসহোল্ডার (কোনো বাইরের লিংক নেই, কখনো ভাঙবে না)।
আসল ছবি বসাতে `public/`-এ ছবি রেখে কার্ডে `<img>` যোগ করা যাবে।

## Supabase (ফ্রি ব্যাকএন্ড) — লাইভ সংযুক্ত ✅
লাইভ প্রজেক্ট: https://snagknmngmcymctofkow.supabase.co (১৩টা পণ্য)।
`docs/config.js` ও `public/config.js`-এ Project URL + publishable key বসানো আছে
(publishable key ব্রাউজারে নিরাপদ শুধু RLS চালু থাকায়; **secret/service key কখনো নয়**)।
- পণ্য: সাইট Supabase `products` টেবিল থেকে পড়ে; অফলাইন/ব্যর্থ হলে `products.json` স্ন্যাপশট।
- অর্ডার: `orders` + `order_items` টেবিলে জমা হয় (COD, ডেলিভারি ৳৮০)।
  অর্ডার নম্বর (ORD-...) `orders.notes`-এর শুরুতে থাকে।
- অর্ডার দেখা: Supabase Dashboard → Table Editor → `orders` / `order_items`।
- নতুন প্রজেক্টে আবার বানাতে: SQL Editor-এ `supabase/schema.sql` চালান
  (লাইভ স্কিমা + ১৩ পণ্যের সিডসহ)।
- নোট: ফ্রি প্ল্যানে ~৭ দিন ব্যবহার না হলে project ঘুমিয়ে যায়, Dashboard থেকে আবার চালু করা যায়।

## GitHub Pages প্রকাশ (বাকি ধাপ)
1. github.com-এ Sabbir128 অ্যাকাউন্টে লগইন করে নতুন public repository বানান (যেমন `clothing-store`)।
2. এই ফোল্ডার থেকে push করুন:
   ```bash
   git add -A && git commit -m "WearStyle clothing store"
   git branch -M main
   git remote add origin https://github.com/Sabbir128/clothing-store.git
   git push -u origin main
   ```
3. Repo → Settings → Pages → Source: Deploy from a branch → `main` / `/docs` → Save।
4. কয়েক মিনিটে লাইভ: `https://sabbir128.github.io/clothing-store/`
