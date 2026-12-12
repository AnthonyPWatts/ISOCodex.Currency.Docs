# BulkMoneyImportTool

Mixed-currency CSV validation and rounding.

Requires the .NET 10 SDK selected by the repository `global.json`. Run from the repository root:

```powershell
dotnet run --project samples/BulkMoneyImportTool
```

The bundled CSV contains illustrative valid and invalid rows. Review files are written to the executable output directory under `Output/`; source CSV files are not changed. Pass a CSV path after `--` to use your own local sample.

Use the same four unquoted columns as the bundled file and a decimal point for amounts. Leave rounding blank or use `None` for strict precision checks. The example reads one record per line and splits on commas, so input fields cannot contain commas or line breaks.

The output includes exact minor units as a signed 64-bit integer. For GBP, `INV-1009` fits at 9,223,372,036,854,775,807 pence. The extra penny in `INV-1010` makes that row too large. The import records a rejection and continues with `INV-1011`. Read the results with a CSV parser because quoted error messages can span multiple lines.

All ISOCodex references use published NuGet packages. No private checkout, credentials or project references are needed.
