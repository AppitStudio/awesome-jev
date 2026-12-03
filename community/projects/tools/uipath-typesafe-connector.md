# TypeSafe connector for UiPath (preview)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

UiPath Integration Service connector, in preview, that calls Jev on your own TypeSafe tenant from UiPath automations. It adds List Models, Choice, Score and Noul (yes/no) activities, plus Evaluate (System One), which asks any mix of them about the same state in one request.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://docs.uipath.com/integration-service/automation-cloud/latest/user-guide/uipath-typesafe-typesafe) |
| Maintainer | [UiPath](https://www.uipath.com). Independently curated. |
| Format | Hosted connector in UiPath Integration Service (preview), used from Maestro Automate, Maestro Orchestrate and other UiPath surfaces that support connectors. |
| Requirements | A UiPath Automation Cloud account with Integration Service; your own TypeSafe API key. |
| License | Closed source, part of the commercial UiPath platform. No public implementation. |
| Pricing and access | Commercial UiPath platform; Jev usage is billed by TypeSafe on your key. Preview status. Checked 2026-12-03. |
| Disclosure | Closed source and commercial. AI-assisted catalog review; no affiliation with UiPath or TypeSafe. Listing is not an endorsement. No live request was made on the review host. |
| Jev evidence | [Connector docs](https://docs.uipath.com/integration-service/automation-cloud/latest/user-guide/uipath-typesafe-typesafe) ("The API uses TypeSafe's Jev models") and the [UiPath announcement](https://www.uipath.com/blog/product-and-updates/typesafe-connector-bring-jev-models-to-uipath) (2026-10-20). Vendor documentation; the implementation could not be inspected. |

## When to use

- RPA and business-process teams that want bounded steps (ticket routing, disputed versus late invoices, whether to trust an extracted value) answered with a confidence that can hand off to a person below a threshold.
- Mismatch: if you are not on UiPath; call the TypeSafe API or an SDK directly.

## How it works

Connect the TypeSafe connector in Integration Service with your API key; the activities then post your state and questions to TypeSafe's System One API and return the typed answer, per-option probabilities and confidence for each. Because the connector uses your own key, UiPath says requests are governed by your agreement with TypeSafe and are not routed through the UiPath AI Trust Layer.

## Get started

In Integration Service, add the TypeSafe connector, create a connection with your TypeSafe API key, then search for "Jev", "TypeSafe" or "System One" in the activities panel and add Choice, Score, Noul or Evaluate (System One) to your workflow.

## Examples and demos

- [UiPath announcement with early internal findings](https://www.uipath.com/blog/product-and-updates/typesafe-connector-bring-jev-models-to-uipath)
- [About the TypeSafe connector](https://docs.uipath.com/integration-service/automation-cloud/latest/user-guide/uipath-typesafe-typesafe)

## Limits and data handling

The state you pass (text or JSON from your automation) goes to TypeSafe. The connector is in preview. UiPath's figures, such as 94% agreement with its LLM-as-judge, are its own internal experiments.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) from UiPath's connector docs and announcement. Closed source; no live request made. Catalog checks (`npm run check`) ran locally; they verify navigation, not vendor claims. AI-assisted review.
