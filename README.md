# Слей вакансії — frontend prototype

Статичний, dependency-free prototype маркетплейсу вакансій.

## Що працює
- responsive homepage
- live search + filters
- TOP sorting
- category shortcuts
- individual job page
- 7-step post-job flow
- package selection
- demo checkout/success state

## Production integration needed
Для реального запуску замінити mock jobs/frontend submit на Next.js + PostgreSQL/Prisma, додати storage для logo, server-side payment webhook (LiqPay/WayForPay/mono/Fondy), moderation/admin, Telegram Bot API, transactional email, analytics та JobPosting schema.

## Font
CSS використовує `local('Jeko')`. Для production додайте ваш ліцензований Jeko webfont у `@font-face`; якщо його немає, використається системний neo-grotesk fallback.
