<div align="center">

# MSK Shop Telegram Bot

Order payments and support tickets with **asynchronous Python** and **aiogram 3**.

[![Dialogue · State machine](https://img.shields.io/badge/Dialogue-State%20machine-345BB5)](tgbotbase3/handlers/personal_actions.py#L30-L36) [![Payments · Telegram](https://img.shields.io/badge/Payments-Telegram-7547AD)](tgbotbase3/handlers/personal_actions.py#L158-L172) [![Async SQL · aiomysql](https://img.shields.io/badge/Async%20SQL-aiomysql-087A72)](tgbotbase3/handlers/personal_actions.py#L61-L79)

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![aiogram 3](https://img.shields.io/badge/aiogram%203-168AC2?logo=telegram&logoColor=white) ![Fluent](https://img.shields.io/badge/Fluent-5850AB)

[Flows](#conversation-flows) · [Handlers](tgbotbase3/handlers/personal_actions.py) · [Dispatcher](tgbotbase3/dispatcher.py) · [Localization](tgbotbase3/l10n/locale.ftl)

</div>

---

I implemented two private-chat workflows for a storefront. The bot keeps track of the next expected input so an order ID and a support message follow different paths through the same chat.

## Conversation flows

| Task | User action | Bot behavior |
|:---|:---|:---|
| Pay for an order | Select payment and enter the order ID | Look up the order, handle pre-checkout and process the payment confirmation |
| Ask for help | Choose support and describe the issue | Collect the message and save a ticket |
| Answer a ticket | Review open tickets and select a reply | Route the operator’s answer to the customer |

The [private chat handlers](tgbotbase3/handlers/personal_actions.py) define the conversation states, ticket schema and database calls. The [entry point](tgbotbase3/bot.py) and [dispatcher](tgbotbase3/dispatcher.py) connect those handlers to the bot.

## Commands

| Command | Purpose |
|:---|:---|
| `/start` | Open the main menu |
| `/view_all_tickets` | List support tickets |
| `/reply_ticket` | Send a ticket response |
| `/answer_format` | Show the expected reply format |

## Development

Use the [dependency list](tgbotbase3/requirements.txt), a separate test bot, a compatible shop database and sandbox payments. The [Fluent messages](tgbotbase3/l10n/locale.ftl) contain localized text.

Built on an [aiogram starter template](tgbotbase3/README.md) by Priler. See the [original MIT license](tgbotbase3/LICENSE).
