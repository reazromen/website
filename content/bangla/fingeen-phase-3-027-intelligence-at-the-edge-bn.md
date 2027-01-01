---
title: ডিভাইসের ভেতরেই বুদ্ধিমত্তা
url: /posts/fingeen-phase-3-027-intelligence-at-the-edge-bn.html
date: '2027-01-02'
read_time: 2
excerpt: কানেক্টেড ডিভাইসের প্রত্যেকটা সিদ্ধান্ত নেওয়ার জন্য রিমোট সার্ভারে ডাটা পাঠাতে
  হবে, এমন না।
draft: false
featured: false
language: bn
eyebrow: FINGEEN · Science & Engineering · FG-027
topic: engineering-notes
tags:
- fingeen
- founder-journey
- science
- fingeen-editorial-phase-3
---

একটা কন্ট্রোলার সেন্সরের ডাটা পেয়ে নির্দিষ্ট নিয়ম, স্ট্যাটিস্টিক্যাল ফিল্টার কিংবা ট্রেইন করা মডেল দিয়ে কাজ করতে পারে। বিভিন্ন কাজের জন্য বিভিন্ন পদ্ধতি। Espressif-এর ESP-DL উপযুক্ত ESP চিপে মডেল ইনফারেন্স চালানোর সুযোগ দেয়, তবে মডেলটা চিপের মেমোরি আর প্রসেসিং সক্ষমতার মধ্যে থাকতে হবে।

ফিঙিনের ছোট ডিভাইসে প্রথমে সাধারণ নিয়ম দিয়ে একটা বেসলাইন তৈরি করি। মডেল ব্যবহার করার যুক্তি থাকলে আলাদা টেস্ট ডাটায় তার একুরেসি, ইনফারেন্সের সময়, মেমোরি আর বিদ্যুৎ খরচ তুলনা করি। কোথায় ভুল করছে সেই উদাহরণও রাখি। ডেস্কটপে ভালো কাজ করা মডেল মাইক্রোকন্ট্রোলারে অন্যরকম পারফর্ম করতে পারে।

এজ প্রসেসিং দিয়ে কাঁচা ডাটা বাইরে পাঠানোর প্রয়োজন কমানো যায়, কিছু কাজ অফলাইনেও চালু রাখা যায়। তবে পুরো সিস্টেম কীভাবে বানানো হয়েছে তার ওপর গোপনীয়তা নির্ভর করে। নেটওয়ার্ক বন্ধ হলে ডিভাইসের মৌলিক কাজগুলো কীভাবে চলবে সেটা পরিষ্কার রাখতে চাই। আরও উন্নত ফিচার পরীক্ষা করে দরকার প্রমাণ হইলে যোগ করব।

## আরও পড়ার জন্য

- [Espressif ESP-DL introduction](https://docs.espressif.com/projects/esp-dl/en/latest/introduction/readme.html)

## কীভাবে পরীক্ষা করা যায়

একই ধরনের আলাদা করে রাখা সেন্সর ডাটায় সাধারণ নিয়ম আর ছোট একটা মডেল চালিয়ে তুলনা করা যায়। ভুল অ্যালার্ম, শনাক্ত করতে না পারা ঘটনা, মেমোরি আর inference-এর সময় লিখে রাখব। যে ডাটা দিয়ে মডেল শেখানো হয়েছে সেখানে ভালো ফল পেলেই সেটা ডিভাইসে দিয়ে দেব না।

- [NIST AI Risk Management Framework](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/)

[Read in English](/posts/fingeen-phase-3-027-intelligence-at-the-edge.html) · [তৃতীয় পর্বের সব লেখা](/posts/fingeen-science-and-engineering-bn.html)

[Reaz Romen](/author/reaz-romen.html) · Intelligent Systems Architect
