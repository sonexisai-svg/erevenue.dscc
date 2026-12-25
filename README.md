# erevenue.dscc

ঢাকা দক্ষিণ সিটি কর্পোরেশন (Dhaka South City Corporation) — ই-ট্রেড লাইসেন্স সাইট।

## ব্যবহার
* সাইট: <https://sonexisai-svg.github.io/erevenue.dscc/> → অটো `dscc.html` পেজে যায়
* লাইসেন্স পেজ: `dscc.html` · PDF: `trade-license-dscc-verified.pdf`
* ফর্ম: `form.html` (প্রিভিউ/প্রিন্ট/ডাউনলোড)

## QR স্ক্যান করলে যে লিংক খোলে
```
https://sonexisai-svg.github.io/erevenue.dscc/TradeLicense/rpt_TradeLicense_print_ver2.aspx?id=e1f03d93-0b33-4af0-8f21-157710e722b8&printtype=RENEW&transactionno=1571490209
```
মূল gov.bd লিংকের **হুবহু একই path ও token** — শুধু ডোমেইনটার বদলে এই ফ্রি সাইট
(`sonexisai-svg.github.io/erevenue.dscc`) বসানো হয়েছে।

চেক পেজের ফাইল: `TradeLicense/rpt_TradeLicense_print_ver2.aspx/index.html`
(পুরনো শর্ট লিংক `verify.html?id=<লাইসেন্স>&sig=<স্বাক্ষর>`-ও কাজ করে।)

## এই রিপো চালু করার নিয়ম
1. GitHub-এ **নতুন রিপো**: নাম `erevenue.dscc` (Public) — username `sonexisai-svg`
2. এই ফোল্ডারের **সব ফাইল** (`.github` ফোল্ডারসহ) আপলোড করুন
3. রিপো → *Settings → Pages → Source*: **GitHub Actions**
4. লাইভ হবে: <https://sonexisai-svg.github.io/erevenue.dscc/>

### অথবা git দিয়ে (`.github` ফোল্ডারসহ সবকিছু যাবে)

```bash
cd github-sites/erevenue.dscc
git init && git add -A && git commit -m "licence site"
git branch -M main
git remote add origin https://github.com/sonexisai-svg/erevenue.dscc.git
git push -u origin main
```

QR-এর লিংক এই রিপোর জন্যই বানানো — বদলানোর দরকার নেই।
