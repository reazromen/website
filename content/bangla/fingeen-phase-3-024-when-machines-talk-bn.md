---
title: যন্ত্রগুলো যখন একে অপরের সঙ্গে কথা বলে
url: /posts/fingeen-phase-3-024-when-machines-talk-bn.html
date: '2027-01-02'
read_time: 2
excerpt: শুধু মেসেজ পৌঁছাল কি না, সেটা না। মেসেজ পেয়ে অন্য যন্ত্রটা কী করে, সেই প্রশ্নটাও
  গুরুত্বপূর্ণ।
draft: false
featured: false
language: bn
eyebrow: FINGEEN · Science & Engineering · FG-024
topic: engineering-notes
tags:
- fingeen
- founder-journey
- science
- fingeen-editorial-phase-3
---

MQTT-তে একটা ব্রোকারের মাধ্যমে টপিক অনুযায়ী মেসেজ আদান-প্রদান করা যায়। ESP-NOW হচ্ছে Espressif-এর কানেকশনলেস Wi-Fi যোগাযোগের একটা পদ্ধতি। Bluetooth Low Energy কাছাকাছি ডিভাইসের যোগাযোগের আরেকটা সুযোগ দেয়। এগুলো বিভিন্ন লেয়ারে কাজ করে, প্রয়োজনও আলাদা।

দুইটা নোডের একটা পরীক্ষায় সিরিয়াল নম্বর দিয়ে মেসেজ পাঠাই, আর কোন কোন নম্বর রিসিভার পাইল সেটা রাখি। একই ধরনের অবস্থায় কতটা মেসেজ পৌঁছাল, সময়ের তারতম্য আর ডুপ্লিকেট তুলনা করি। MQTT-এর ডেলিভারি গ্যারান্টি QoS ও সেশনের আচরণের ওপর নির্ভর করে। মেসেজ পৌঁছানো মানেই মোটর ঘুরছে, এমন প্রমাণ না।

BYOS-এ ডিভাইসের পরিচয়, কমান্ড দেওয়ার অনুমতি আর যন্ত্রটা বাস্তবে কী অবস্থায় আছে তা যাচাই, তিনটা আলাদা বিষয়। একটা নোড ডিসকানেক্ট হলে বা মেসেজ আসতে দেরি হলে কী ঘটে সেটাও শেখার সিস্টেমে দেখা দরকার। এগুলা পরীক্ষার প্রস্তাব, ইতিমধ্যে করা বেঞ্চমার্কের ফলাফল না।

## আরও পড়ার জন্য

- [OASIS MQTT 5.0](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html)
- [Espressif ESP-NOW](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/network/esp_now.html)
- [Microchip: BLE introduction](https://developerhelp.microchip.com/xwiki/bin/view/applications/ble/introduction/)

## কীভাবে পরীক্ষা করা যায়

প্রস্তাবিত দুই বোর্ডের ল্যাবে প্রত্যেকটা মেসেজের সঙ্গে ক্রমিক সংখ্যা দেব আর কখন পৌঁছাল লিখে রাখব। ইচ্ছা করে কানেকশন বন্ধ করে আবার চালু করব, পাঠানো মেসেজের লগের সঙ্গে পাওয়া মেসেজ মিলাব। মেসেজ পৌঁছানোর নিশ্চয়তা আর মেসেজ অনুযায়ী কাজটা সম্পন্ন হওয়ার নিশ্চয়তা এক না।

[Read in English](/posts/fingeen-phase-3-024-when-machines-talk.html) · [তৃতীয় পর্বের সব লেখা](/posts/fingeen-science-and-engineering-bn.html)

[Reaz Romen](/author/reaz-romen.html) · Intelligent Systems Architect
