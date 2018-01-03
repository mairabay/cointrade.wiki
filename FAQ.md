# FAQ - Frequently Asked Questions

## [Cost](#cost-1)
1. [How much does it cost to use this bot?](#how-much-does-it-cost-to-use-this-bot-1)
1. [How will I be billed?](#how-will-I-be-billed-1)
1. [Do I need to enter any credit card information to sign up?](#do-I-need-to-enter-any-credit-card-information-to-sign-up-1)
1. [How do I donate?](#how-do-I-donate-1)

## [Earning](#earning-1)
1. [How much can I earn with this bot?](#how-much-can-I-earn-with-this-bot-1)
1. [How soon will I see profits?](#how-soon-will-I-see-profits-1)

## [Trading Strategies](#trading-strategies-1)
1. [How does this bot work?](#how-does-this-bot-work-1)
1. [Will other strategies be available in the future?](#will-other-strategies-be-available-in-the-future-1)
1. [I really want to do [INSERT THE NAME OF YOUR FAVOURITE TRADING STRATEGY HERE]. Can you add support for it?](#can-you-add-support-for-my-favourite-trading-strategy-1)

## [Risks](#risks-1)
1. [Can I lose money using this bot?](#can-I-lose-money-using-this-bot-1)
1. [What are the risks involved in using the bot?](#what-are-the-risks-involved-in-using-the-bot-1)
1. [What are the risks involved in using the bot's default trading strategy?](#what-are-the-risks-involved-in-using-the-bot-s-default-trading-strategy-1)

## [Exchanges](#exchanges-1)
1. [What exchanges do you support?](#what-exchanges-do-you-support-1)
1. [Do you plan on supporting other exchanges in the future?](#do-you-plan-on-supporting-other-exchanges-in-the-future-1)
1. [I really want to trade in [INSERT THE NAME OF YOUR FAVOURITE EXCHANGE HERE]. Can you add support for it?](#can-you-add-support-for-my-favourite-exchange-1)

***

# Answers

## Cost
1. ### How much does it cost to use this bot? 
   - There is no monthly fee to use the bot. You only pay if you make a profit. Additionally, unlike some exchanges, we take a percentage of your profit, not of your investment. See the welcome page for the current fee being charged.
1. ### Do I need to enter any credit card information to sign up?
   - No. We do not ask for or store any credit card information.
1. ### How will I be billed?
   - The fee will be automatically withdrawaled from your account (in the exchange and currency in which you made the profit) after the bot makes the sale. If the currency of the profit is fiat and you don't have the ability to transfer it (due to unverified account or exchange limits), the bot will buy a cryptocurrency (chosen at our discretion) and make the withdrawal in that cryptocurrency. All this will be done automatically, you don't have to worry about it.
1. ### How do I donate?
   - Please send donations to the following wallets:
      - BTC
      - ETH

## Earning
1. ### How much can I earn with this bot?
   - The [default trading strategy](#how-does-this-bot-work-1) aims to make a 10% profit. However, please understand that the cryptocurrency market, like Forex and other markets, is unpredictable. We cannot promise a specific earning or percentage. Ultimately, the amount that you can earn depends on how much you invest, the percentage of profit targeted in your bot's [trading strategy](#trading-strategies-1), and how the price of the cryptocurrency moves.
1. ### How soon will I see profits?
   - We estimate that you can start seeing profits in a week or two using the [default trading strategy](#how-does-this-bot-work-1). However, please understand that the cryptocurrency market, like Forex and other markets, is unpredictable. We cannot promise a specific timeline for making a profit. The time it will take for you to make a profit will depend on the volatility of the currency bought and the configuration of your bot's [trading strategy](#trading-strategies-1).

## Trading Strategies
1. ### How does this bot work?
   - The current default trading strategy works based on the "buy low and sell high" principle. How do we know when to buy? [add bying stuff]. After receiving confirmation from the exchange of the purchase, the bot creates a sell order using the target percentage sell profit configured (default is 10%). Once the sale is made, the bot buys the currency again at the percentage buy profit configured (default is 2%). Then the cycle starts again: make a sale order of 10% more than the purchase price, etc. This way you take advantage of the currency price when it goes up **and** when it goes down. See below for an example:
      - Example: The bot buys 1 BTC for 100 USD. Then sells 1 BTC when it reaches 110 USD. Then buys 1 BTC again when it drops to 107.80 USD. Then sells when it goes up to 118.58 USD and buys again at 116.20 USD. And so on...

1. ### Will other strategies be available in the future?
   - Yes, we are working to add other strategies. Please see the tag [trading-strategies](https://github.com/mairabay/cointrade/labels/trading-strategies) in the [issues section](https://github.com/mairabay/cointrade/issues) to see what is on our roadmap.

1. ### Can you add support for my favourite trading strategy?
   - Yes, we'd love to support your favourite trading strategy. Please check the [issues page](https://github.com/mairabay/cointrade/labels/trading-strategies) and see if it is already in our to-do list. You can [upvote it](https://github.com/MechWarriorOnline/issue-tracker/wiki/How-To-Upvote-An-Issue) if you'd like us to prioritize it. And if you'd like us to rush the work on it, please make a [donation](#how-do-I-donate-1) (the larger the donation, the faster it will get done) and add a comment on the issue. If there is no issue, please [create a new one](https://github.com/mairabay/cointrade/issues/new).

## Risks
1. ### Can I lose money using this bot?
   - Yes, it is possible that you might lose money using this bot. See [here](#what-are-the-risks-involved-in-using-the-bot-1) for details.

1. ### What are the risks involved in using the bot?
   - The most important point you need to understand is that the cryptocurrency market is very volatile. Prices can drop sharply. You might lose all the money you invested. By investing in this market and using the bot you accept these risks.
   - Here are some more details on the risks of trading cryptocurrencies with this bot:
      - Price risk: the price of the currency you are trading might drop sharply and never recover.
      - Exchange risks: the exchange you are using might go bankrupt, get hacked, or lose your money in another way
      - IT Security risks: we make every possible effort to protect your API Keys and Secret. However, we cannot guarantee 100% security (in fact, anyone who does is lying). Please see our [Privacy Policy-add link] for details on our security policies.
      - Trading Strategy risks: see [here](#what-are-the-risks-involved-in-using-the-bot-s-default-trading-strategy-1) for the risks of using the [default trading strategy](#how-does-this-bot-work-1).

1. ### What are the risks involved in using the bot's default trading strategy?
   - If you enable the stop-loss and the price of the cryptocurrency you are trading hits that mark, the bot will sell it and you will have lost money. How to minimize this? I know this goes against most traditional trading advice, but the solution is to have the stop-loss disabled (as it is by default) and wait for the currency's price to go back up again. There is still a risk that the price never recovers. By using this bot you are accepting this and all the other risks [mentioned above](#what-are-the-risks-involved-in-using-the-bot-1).
   

## Exchanges
1. ### What exchanges do you support?
   - Currently, only BitFinex is supported.

1. ### Do you plan on supporting other exchanges in the future?
   - Yes, we are working to add other exchanges. Please see the tag [exchanges](https://github.com/mairabay/cointrade/labels/exchanges) in the [issues section](https://github.com/mairabay/cointrade/issues) to see what is on our roadmap.

1. ### Can you add support for my favourite exchange?
   - Yes, we'd love to support your favourite exchange. Please check the [issues page](https://github.com/mairabay/cointrade/labels/exchanges) and see if it is already in our to-do list. You can [upvote it](https://github.com/MechWarriorOnline/issue-tracker/wiki/How-To-Upvote-An-Issue) if you'd like us to prioritize it. And if you'd like us to rush the work on it, please make a [donation](#how-do-I-donate-1) (the larger the donation, the faster it will get done) and add a comment on the issue. If there is no issue, please [create a new one](https://github.com/mairabay/cointrade/issues/new).
