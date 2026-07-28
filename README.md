# YOOOP — case study

**A full social platform for female entrepreneurs — architected and shipped end to end by one engineer.**

🟢 Live: **[yooop.app](https://yooop.app)** · Case study: **[catapulthq.dev/work/yooop](https://catapulthq.dev/work/yooop/)**

![YOOOP hero](assets/yooop-01-hero.png)

## The scope

The kind of build that normally staffs a team of five:

- **Seven post formats** — text, image, video, polls, events, and more
- **Real-time feeds** — live updates across the network
- **Native mobile apps** — iOS + Android (App Store & Google Play)
- **Media pipeline** — upload, processing, delivery
- **Admin panel** — full moderation and operations tooling
- **Funding access & intelligent matchmaking** — the product's core differentiators

## Architecture

```
React Native / Expo (iOS + Android)     Next.js (web)
              \                          /
               NestJS API  ·  real-time layer
                        |
                  PostgreSQL  ·  media pipeline
```

- Multi-surface product: one backend serving web, two native apps, and admin
- Real-time layer for feeds and notifications
- Production-grade: tenant isolation, review gates, tested deploys

## Stack

`NestJS` `TypeORM` `PostgreSQL` `React Native / Expo` `Next.js` `TypeScript`

## Screenshots

| | |
|---|---|
| ![Features](assets/yooop-02-features.png) | ![Platform](assets/yooop-03-more.png) |

## Why is the source private?

YOOOP is a live commercial product. This repo is the public case study — the code belongs to the product.

---

Built by [Catapult](https://catapulthq.dev) — founder-led, AI-native product studio. Production MVPs in 24 hours to one week, fixed price. **[Get a quote →](https://catapulthq.dev/#pricing)**
