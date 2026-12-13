# Aliya Promotions & Loyalty

Promotions, discounts, coupon codes, loyalty points, referrals and gift cards for your checkout, POS or booking system, without building a promotions engine. Your marketing team runs the campaigns in Aliya's admin; your code sends the cart and gets the price back, with every discount explained.

## Start from working code

| Quickstart | What it is |
|---|---|
| [aliya-quickstart-retail-dotnet](https://github.com/aliyapromotions/aliya-quickstart-retail-dotnet) | A small shop in .NET |
| [aliya-quickstart-node](https://github.com/aliyapromotions/aliya-quickstart-node) | A small shop in TypeScript on Node.js |
| [aliya-quickstart-hotels-dotnet](https://github.com/aliyapromotions/aliya-quickstart-hotels-dotnet) | A hotel booking site in .NET |

Each one is a template repository: **Use this template**, add your sandbox key, run it, then change a campaign in the admin and reload the cart. No redeploy. Each has an `integration/` folder to copy into your own application, and tests that run the sample's cases against your sandbox.

## Packages

- .NET: `dotnet add package InnovateSoftware.Promotions.Client` ([NuGet](https://www.nuget.org/packages/InnovateSoftware.Promotions.Client))
- TypeScript: `npm install @innovatesoftware/promotions-client` ([npm](https://www.npmjs.com/package/@innovatesoftware/promotions-client))
- Any other language: the Integration API over HTTP ([reference](https://api.aliyapromotions.com/docs/))

## With an AI coding agent

Each quickstart has an `AGENTS.md` with how the integration is built and what never to do (price on the client, confirm before payment). The docs are in plain text for agents at [llms.txt](https://api.aliyapromotions.com/llms.txt), and the [MCP server](https://api.aliyapromotions.com/docs/guides/mcp-server) lets an agent set up and simulate campaigns in your sandbox.

## Try it

- [A free sandbox](https://manage.aliyapromotions.com/sign-up?plan=sandbox&src=github): sample campaigns and an API key at once
- [Developer docs](https://api.aliyapromotions.com/docs/)
- [Website](https://www.aliyapromotions.com) · [Contact](https://www.aliyapromotions.com/contact/)

The quickstarts and SDKs are MIT licensed. Issues are off and pull requests aren't taken here: the code is maintained in our own repository and published to these. Questions go through the [contact form](https://www.aliyapromotions.com/contact/).
