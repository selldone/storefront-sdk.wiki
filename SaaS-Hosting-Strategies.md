# SaaS Hosting Strategies

The Storefront SDK and Selldone components are not only for single shops. Because all commerce operations run on Selldone, you can build a specialized e-commerce product for one industry and sell it as a SaaS, without writing backend code. This page describes the two hosting strategies, with their case studies.

## Why build on Selldone

- **Easy to use:** even with a few months of JavaScript and HTML experience, you can create a fully customized online store in a day.
- **Unlimited customization:** components and pages can be extended to build specialized solutions for different industries.
- **No backend to run:** products, orders, payments, customers and subscriptions are handled by Selldone Business OS. Examples: a subscription service for marketing analysis, or a platform for selling training courses.

<p align="center">
  <img src="https://raw.githubusercontent.com/selldone/storefront-sdk/main/_docs/images/selldone-screenshot.jpg" alt="A storefront built with Selldone components and the Storefront SDK" width="100%">
</p>

## Case study 1: Host the web app on your own backend

You run the web app and sell access to it yourself. Your customers connect their own Selldone shop.

1. Create an app with Selldone components.
2. Develop a website with a home page and onboarding.
3. Define subscription plans, code to sell subscriptions, and host the web app.
4. Users subscribe, connect their Selldone shop, and offer their services.

<p align="center">
  <img src="https://raw.githubusercontent.com/selldone/storefront-sdk/main/_docs/images/selldone-saas-hosting-strategies-1.jpg" alt="Self hosted app strategy" width="100%">
</p>

**Choose this when** you already have infrastructure, want full control over billing and onboarding, or your app combines Selldone data with other services.

## Case study 2: Host the web app on Selldone

Selldone hosts the web app and handles billing for you.

1. Create a custom web app with Selldone components.
2. Register and verify as a SaaS owner on Selldone.
3. Deploy the web app on Selldone and charge users via Selldone's subscription service.

<p align="center">
  <img src="https://raw.githubusercontent.com/selldone/storefront-sdk/main/_docs/images/selldone-saas-hosting-strategies-2.jpg" alt="Server-less app strategy" width="100%">
</p>

**Choose this when** you want a serverless setup: no hosting, no payment integration, and distribution through Selldone. Storefront web apps deployed on Selldone are called **Layouts**; you can manage them in the [developer panel](https://selldone.com/developer/layouts) and deploy them with the [Selldone CLI](https://github.com/selldone/cli).

## Building blocks

| Need | Project |
|---|---|
| Customer-facing data (products, basket, login) | Storefront SDK (this repository) |
| Ready-made storefront to start from | [storefront](https://github.com/selldone/storefront) |
| UI components | [components](https://github.com/selldone/components) |
| Drag-and-drop pages | [pagebuilder](https://github.com/selldone/pagebuilder) |
| Admin features for your customers | [backoffice-sdk](https://github.com/selldone/backoffice-sdk) |
| Marketplace vendor panels | [vendor-sdk](https://github.com/selldone/vendor-sdk) |
| Build and deploy to Selldone | [cli](https://github.com/selldone/cli) |

## Next steps

- [Getting Started](Getting-Started)
- [Storefront: Deploy & Hosting](https://github.com/selldone/storefront/wiki/Deploy-&-Hosting)
- [Selldone developer panel](https://selldone.com/developer)
