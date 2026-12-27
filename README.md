# DormCheck

One place for college students to plan their move, split a checklist with roommates, and buy and sell dorm gear with verified students at their own school.

Designed and built solo by [Ethan Tran](https://ethanvutran.com) for Pitt and CMU, on web, iOS and Android. It reached **80+ student signups** before it was shelved in November 2026.

| Campus home | Marketplace | Move-in checklist |
| :---: | :---: | :---: |
| <img src="docs/screenshots/home.png" width="245" alt="Campus home with shortcuts to housing, shopping and move-in planning"> | <img src="docs/screenshots/marketplace-demo.jpg" width="245" alt="Marketplace with a microwave, textbook, desk lamp and mini fridge"> | <img src="docs/screenshots/checklist.png" width="245" alt="Move-in checklist with tasks and progress"> |

<sub>Demo data. The marketplace image is a mockup.</sub>

## What it did

- **Move-in checklist** shared live between roommates
- **Student marketplace** and subleases, open only to verified school emails
- **Messages**, group chats, and a housing explorer with maps

## How it was built

| Part | Built with |
|---|---|
| App | React 19, TypeScript, Vite, Tailwind, TanStack Query |
| iOS and Android | Capacitor, from the same code |
| Backend | Supabase (Postgres, Auth, Realtime, Storage, Edge Functions) |
| Server functions | Vercel |

Each school's data is kept apart by the database itself, not just the app. The [rules](supabase/migrations/20260710055901_tenant_isolation_rls.sql) and the [test that proves them](supabase/tests/tenant_isolation.test.sql) are here.

The full project had 169 unit test files, 50 database test files and 32 end-to-end test files. Claude was used as an AI coding assistant.

## Where to look

- [`src/components/marketplace`](src/components/marketplace) and [`src/components/checklist`](src/components/checklist): the main features
- [`api`](api): email, notifications and scheduled jobs
- [`supabase/functions`](supabase/functions): image moderation, push and account deletion

This is selected source to read, not a project to run. The app and its services are shut down.

## License

Copyright DormCheck LLC. All rights reserved, source shared for viewing only. See [LICENSE](LICENSE).

The marketplace image is shared under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). It uses a resized [microwave photo by Jstapko](https://commons.wikimedia.org/wiki/File:Microwave_oven,_front.JPG).
