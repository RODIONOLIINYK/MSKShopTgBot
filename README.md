# MSK Shop Telegram bot

A Telegram companion for a storefront. Customers can pay for an existing order or open a support ticket in a private chat.

## Conversation flows

| Flow | How it works |
|---|---|
| Order payment | The bot requests an order ID, checks the order and handles pre-checkout and successful payment events. |
| Customer support | The bot collects a description of the problem and stores a ticket for follow-up. |
| Operator replies | Ticket commands let an operator review requests and send an answer. |

The [private chat handlers](tgbotbase3/handlers/personal_actions.py) implement the flows. Start with the [entry point](tgbotbase3/bot.py) and [dispatcher](tgbotbase3/dispatcher.py) to trace event routing. [Fluent messages](tgbotbase3/l10n/locale.ftl) hold localized text.

## Development context

The bot depends on a compatible shop database and external payment services. Use an isolated test bot, synthetic orders and sandbox payment settings for development.

The project builds on an [aiogram 3 starter template](tgbotbase3/README.md). See the [original MIT license](tgbotbase3/LICENSE) for attribution.
