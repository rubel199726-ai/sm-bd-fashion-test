# SM BD Fashion — আপডেটেড ওয়েবসাইট প্যাকেজ

এই প্যাকেজটি আগের Cloudflare Workers + D1 সাইটের ওপর ভিত্তি করে তৈরি। পুরোনো Worker route, D1 binding এবং database ID রাখা হয়েছে। R2 যোগ করা হয়নি।

## গুরুত্বপূর্ণ: ডেটা সুরক্ষা
- `wrangler.toml`-এ আগের D1 Database ID `b60ad279-cfbb-473c-bd95-2ed82a216a70` এবং `DB` binding অপরিবর্তিত।
- `schema.sql` আবার চালাবেন না এবং পুরোনো D1 database মুছবেন/নতুন করবেন না। Worker প্রথমবার চলার সময় নতুন সেটিংস, নোটিশ, রিভিউ, অভিযোগ ও অ্যানালিটিক্স টেবিল তৈরি করবে; products টেবিলে প্রয়োজনীয় তিনটি নতুন কলাম যোগ করবে। পুরোনো product/order row মুছে ফেলা হয় না।
- Deploy করার আগে Cloudflare D1 থেকে ব্যাকআপ নিন। অ্যাডমিনের JSON backup-ও ডাউনলোড করে রাখুন। আগের ZIP-টিও আলাদা ব্যাকআপে রাখুন।
- `ADMIN_PASSWORD` ও `SESSION_SECRET` আগের Cloudflare Worker Secrets-এ যেমন আছে তেমনই রাখবেন। কখনো চ্যাট/GitHub-এ দেবেন না।

## কাস্টমার ওয়েবসাইট
- দেওয়া ব্র্যান্ড লোগো `public/logo.png`-এ রাখা হয়েছে; হেডারে ছোট স্বাভাবিক অনুপাতে দেখায়।
- ছোট ব্যানার, ব্যানার লিংক, বাংলা/ইংরেজি নোটিশ স্লাইডার (নোটিশ অ্যাডমিন থেকে), হোমপেজে বাংলা/English switch।
- মোবাইলে ২ কলামের স্কয়ার পণ্য কার্ড, ডাইনামিক ক্যাটাগরি, ক্যাটাগরি/নাম/বিবরণ সার্চ। কার্ডে ছবি, নাম, দাম ও অর্ডার বাটন।
- সাধারণ পণ্যে কার্টে যোগ ও পণ্যের বিস্তারিত পেজ থেকে `এখনই অর্ডার করুন`। সরাসরি অর্ডার করলে আগের কার্ট অক্ষত থাকে।
- Affiliate পণ্যের জন্য অ্যাডমিনে আলাদা ধরন ও HTTPS লিংক। ক্রেতা Affiliate লেখা দেখে না; শুধু `কিনুন` বাটন দেখে, যা বাইরের লিংক খোলে। Affiliate পণ্য ওয়েবসাইটের কার্ট/COD অর্ডারে ঢুকতে পারে না।
- Sold Out চিহ্ন ও অর্ডার বাটন বন্ধ।
- অর্ডার সফল হলে নিশ্চিত বার্তা, অর্ডার নম্বর ও কপি বাটন।
- রিভিউ জমা হলে অ্যাডমিন অনুমোদন না করা পর্যন্ত পাবলিক হয় না।
- About, Contact, Delivery, Return ও Privacy পেজ। রিটার্ন নীতিতে ৩ দিনের মধ্যে জানাতে বলা হয়েছে; ত্রুটিপূর্ণ পণ্যের দেরিতে আসা অভিযোগ আলাদাভাবে যাচাইয়ের কথা উল্লেখ আছে।
- অভিযোগ ফর্মে অর্ডার নম্বর ও ফোন যাচাই করে অ্যাডমিন প্যানেলে জমা হয়; ছবি দিতে ImgBB Secret প্রয়োজন।

## অ্যাডমিন
- পণ্য যোগ/এডিট/ডিলিট, ক্যাটাগরি, দাম, স্টক, সাইজ, রং, ছবি আপলোড ও প্রিভিউ। ImgBB API Key Worker Secret `IMGBB_API_KEY` হিসেবে সেট করতে হবে। Key কখনো সোর্স কোডে লিখবেন না।
- Affiliate পণ্যের আলাদা আপলোড টাইপ ও URL; Sold Out checkbox।
- অর্ডার তালিকা, Confirm → Shipped → Delivered ধাপে এক বাটনে অগ্রগতি, Cancel; অর্ডার ডিলিট বাটন নেই। প্যাকেজিং স্লিপে লোগো, অর্ডার ও COD তথ্য।
- নোটিশ, ব্যানার, ডেলিভারি চার্জের সেটিংস (ডিফল্ট বন্ধ), Meta/Google/TikTok tracking ID, Facebook Page URL, অভিযোগ ও রিভিউ অনুমোদন।
- ভিজিটর/পণ্য ভিউয়ের মৌলিক অ্যানালিটিক্স এবং JSON backup।

## বিজ্ঞাপন/ট্র্যাকিং সম্পর্কে সীমা
- Meta Pixel, Google Analytics/Ads ID, TikTok Pixel ID অ্যাডমিন সেটিংসে যোগ করা যায়। এগুলো বসালে সাইটে ট্র্যাকিং স্ক্রিপ্ট চালু হয়; বিজ্ঞাপন campaign নিজে থেকে তৈরি/চালু হয় না। Meta/Google/TikTok-এর নিজস্ব Business/Ads account, campaign, audience, budget ও platform-side setup আলাদা করতে হবে।
- Google Ads conversion event-এর জন্য Conversion ID এবং Conversion Label দুটোই লাগবে।
- ওয়েবসাইটে বিজ্ঞাপন দেখিয়ে আয় (যেমন AdSense) এই প্যাকেজে সক্রিয় করা হয়নি।

## ImgBB Secret
1. ImgBB থেকে API Key নিন।
2. Cloudflare → Workers & Pages → আপনার Worker → Settings → Variables and Secrets-এ `IMGBB_API_KEY` নামে Secret যোগ করুন।
3. Secret না থাকলে URL দিয়ে পণ্যের ছবি দেওয়া যাবে, কিন্তু গ্যালারি ও অভিযোগের ছবি আপলোড কাজ করবে না। পণ্যের ছবি সর্বোচ্চ ৮ MB; অভিযোগের ছবি সর্বোচ্চ ৫ MB।

## Deploy
1. ZIP Extract করে ভেতরের ফাইলগুলো GitHub repository root-এ আপলোড/replace করুন। `src/` ও `public/` ফোল্ডারসহ সব ফাইল রাখতে হবে।
2. আগের Cloudflare Worker ও D1 binding অপরিবর্তিত রাখুন।
3. Cloudflare deploy করুন।
4. `/api/health`, `/`, `/product.html`, `/order.html`, `/track.html`, `/admin.html`, `/about.html`, `/contact.html` পরীক্ষা করুন।
5. প্রথমে ছোট test product ও test order দিয়ে cart, buy now, affiliate link, admin confirm, tracking, print এবং complaint flow পরীক্ষা করুন।

## পরীক্ষা ও অসম্পূর্ণ সংযোগ
- Worker JavaScript ও HTML-এর inline JavaScript syntax check করা হয়েছে; ZIP integrity পরীক্ষা করা হবে।
- এই পরিবেশ থেকে আপনার Cloudflare account/D1-এ live deploy বা production data test করা হয়নি।
- অভিযোগ অ্যাডমিন প্যানেলে জমা হয়। স্বয়ংক্রিয় Gmail/email notification এখনো সংযুক্ত নয়; তার জন্য আলাদা mail service/credentials ও নিরাপদ backend integration প্রয়োজন।
- বাংলা/English switch বর্তমানে হোমপেজে কার্যকর; অন্য পেজের সব লেখা এখনো পূর্ণাঙ্গভাবে অনূদিত নয়।
- Meta Pixel ও Google tracking initialization storefront-এ আছে; TikTok Pixel storefront-এ আছে। Order completion event Meta/Google/TikTok-এ পাঠানোর অংশে Meta/Google যুক্ত; TikTok order-page initialization এবং সব প্ল্যাটফর্মে event deduplication/live validation আরও পরীক্ষা প্রয়োজন।
- Delivery fee UI/configuration রাখা হয়েছে, কিন্তু checkout-এ চার্জ এখনো যোগ হয় না; সেটি বন্ধই আছে।
