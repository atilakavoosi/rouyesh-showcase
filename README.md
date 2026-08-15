# 🌱 Rouyesh (رویش)

> Persian-first PWA daily coach for training, nutrition & recovery — built solo.

[![Live Demo](https://img.shields.io/badge/demo-live-4c9d63?style=flat-square)](https://rouyesh.vercel.app)
[![Made with Next.js](https://img.shields.io/badge/Next.js-14-000000?style=flat-square&logo=next.js&logoColor=white)](https://nextjs.org)
[![PWA](https://img.shields.io/badge/PWA-installable-5a0fc8?style=flat-square)](https://web.dev/progressive-web-apps/)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

## چیه؟ / What is it?

**رویش** یک PWA فارسی (راست‌به‌چپ) و کاملاً آفلاین‌محوره که هر روز بهت می‌گه «امروز چه‌کار کنم»: تمرین همون روز، فاز و هفته‌ی برنامه، چک‌لیست آب/مکمل/خواب، و خلاصه‌ی کالری و ماکرو.

**Rouyesh** is a Persian (RTL), offline-first Progressive Web App that answers one question every day: *"what do I do today?"* — the day's workout, program phase/week, hydration/supplement/sleep checklist, and a calorie/macro summary.

## ✨ ویژگی‌ها / Features

- 🗓️ برنامه‌ی تمرینی ۱۲ هفته‌ای با فاز‌بندی خودکار / 12-week periodized training program
- 🍽️ ردیابی تغذیه و ماکرو / Nutrition & macro tracking
- 💾 داده‌محلی‌محور (Dexie/IndexedDB) با خروجی/ورودی JSON — بدون نیاز به اینترنت / Local-first data (Dexie/IndexedDB) with JSON export/import — works fully offline
- 📱 نصب‌شدنی روی گوشی مثل یک اپ واقعی (PWA) / Installable as a native-feeling app
- 🔐 حساب کاربری و بازخورد کاربر با Supabase / Account & feedback via Supabase
- ✅ موتور برنامه با تست واحد قفل‌شده / Program engine backed by locked unit tests

## 📱 دمو / Demo

<!-- اسکرین‌شات/GIF واقعی از اپ رو اینجا اضافه کن، مثلاً: ![screenshot](assets/home.png) -->

دموی زنده: **[rouyesh.vercel.app](https://rouyesh.vercel.app)**

## 🏗️ معماری (سطح‌بالا) / High-level Architecture

```mermaid
flowchart LR
    U["کاربر / User"] --> PWA["Rouyesh PWA<br/>(Next.js, client-side)"]
    PWA --> LDB["IndexedDB<br/>(local-first data)"]
    PWA --> SB["Supabase<br/>(auth + feedback)"]
    PWA --> HOST["Vercel<br/>(hosting)"]
```

## 🛠️ استک فنی / Tech Stack

Next.js 14 · TypeScript · Tailwind CSS · Supabase · Dexie (IndexedDB) · PWA

## 💡 چرا ساختمش؟ / Why I built this

<!-- یه پاراگراف کوتاه درباره‌ی انگیزه‌ی ساخت رویش اینجا اضافه کن -->

## 👤 سازنده / Creator

<!-- لینک لینکدین/معرفی خودت رو اینجا اضافه کن -->

## 🔒 درباره‌ی سورس‌کد / About the source

سورس‌کد این پروژه به دلیل ماهیت تجاری، private نگه داشته شده. برای دمو یا همکاری با من تماس بگیرید.

The source code is kept private for commercial reasons. Reach out for a live demo or collaboration.
