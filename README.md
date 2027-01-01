# ABABIL STUDIO — App Data & Config Repository

এই রিপোজিটরিটি **আবাবিল স্টুডিও (ABABIL STUDIO)** অ্যাপের মেটাডেটা, ক্যাটালগ (`data.json`) এবং সিঙ্ক কনফিগারেশন সংরক্ষণের জন্য ব্যবহৃত হয়[span_3](start_span)[span_3](end_span)।

## Repository Info
- **Repository:** `mostafijurr205-debug/ababil-app-data`[span_4](start_span)[span_4](end_span)
- **Branch:** `main`[span_5](start_span)[span_5](end_span)
- **Visibility:** Public (raw JSON sync-এর জন্য)[span_6](start_span)[span_6](end_span)
- **Raw Data URL:** `https://raw.githubusercontent.com/mostafijurr205-debug/ababil-app-data/main/data.json`[span_7](start_span)[span_7](end_span)

## Media Storage Policy
- বড় অডিও/ভিডিও ফাইল সরাসরি GitHub-এ রাখা হয় না[span_8](start_span)[span_8](end_span)।
- মিডিয়া ও কভার ফাইল Google Drive বা বাহ্যিক হোস্টে রেখে `data.json`-এ শুধু লিংক/ID সংরক্ষণ করা হয়[span_9](start_span)[span_9](end_span)।

## Schema (`data.json`)
- `studio`: স্টুডিওর নাম[span_10](start_span)[span_10](end_span)
- `version`: ডেটা ভার্সন[span_11](start_span)[span_11](end_span)
- `updated_at`: সর্বশেষ আপডেটের তারিখ[span_12](start_span)[span_12](end_span)
- `items`: আইটেম তালিকা (`id`, `title`, `artist`, `category`, `language`, `duration`, `media_type`, `media_url`, `cover_url`, `tags`)[span_13](start_span)[span_13](end_span)

## Sync Layer & App Integration
- ওয়েব/APK অ্যাপ (`ababil-studio-v10.html`) শুরুতে `localStorage` ও `IndexedDB` থেকে দ্রুত লোড হয়[span_14](start_span)[span_14](end_span)।
- এরপর `syncRemoteCatalog()` ফাংশনের মাধ্যমে GitHub Raw `data.json` (cache-busting `?t=` সহ) ফেচ করে নতুন শিল্পী, ফোল্ডার ও গান যুক্ত করে[span_15](start_span)[span_15](end_span)।
- নিচের **রিফ্রেশ** বোতামে চাপলে লোকাল রেন্ডারের পাশাপাশি রিমোট ক্যাটালগও সিঙ্ক হয়[span_16](start_span)[span_16](end_span)।

## Privacy & Security
- এই রিপোজিটরি বা ক্লায়েন্ট কোডে কোনো PIN, পাসওয়ার্ড, API Key, AdMob ID বা ব্যক্তিগত টোকেন কমিট করবেন না[span_17](start_span)[span_17](end_span)।
- Authenticated write বা controlled caching চাইলে Cloudflare Worker + KV লেয়ার ব্যবহার করুন[span_18](start_span)[span_18](end_span)।
