# CheckoutPricingApi

Checkout totals, tax and explicit rounding over HTTP.

Requires the .NET 10 SDK selected by the repository `global.json`. Run from the repository root:

```powershell
dotnet run --project samples/CheckoutPricingApi --no-launch-profile --urls http://localhost:5003
```

Open [the endpoint index](http://localhost:5003/) or use the requests in [CheckoutPricingApi.http](CheckoutPricingApi.http). This local demonstration has no persistence or authentication and is not a production service.

## Quote validation

`POST /quotes` requires a non-empty `items` array. Each entry must be a line item with a positive quantity. Unit prices must already match the currency’s precision, even when a rounding mode is selected for calculations.

For example, posting `{ "currency": "GBP" }` returns HTTP 400 with this JSON body.

```json
{ "error": "At least one line item is required." }
```

The example also returns a JSON error for null entries and calculations that exceed the decimal range. See the [ASP.NET Core guide](../../docs/packages/ISOCodex.Currency.AspNetCore.md) for an example using validation problem details.

All ISOCodex references use published NuGet packages. No private checkout, credentials or project references are needed.
