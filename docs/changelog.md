# Change Log
### v1.4.12 - 2026-12-31
* Added `customRules` (object) to the ``` POST /v1/determination/vat/transactions ``` response: when your organization has custom rules set up in Tax Agile, it lists the rules that changed the transaction, the value before and after each change, and any warnings. It's only present when there is something to report
* `customRules` can also be part of a 400 response with `VD003`, because a rule can be the reason the determination could not be completed
* For stored transactions, `customRules` is part of the `response` returned by ``` GET /v1/determination/vat/transactions ``` and ``` GET /v1/determination/vat/transactions/{id} ```
* Updated [API Documentation](../redoc-static.html)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.4.12)

### v1.4.11 - 2026-12-14
* The Tax Agile API release of 2026-12-11 changed how amounts are converted between currencies. This release documents that change, and the cross rate through USD added on 2026-12-14
* Changed ``` POST /v1/determination/vat/transactions ```: when no exchange rate is found for an amount that has to be converted to another currency, the API answers 400 with `VD003`, and the message states the required rate to send.
* Documented how to send your own exchange rate in `document.exchangeRate`: an object keyed by currency pair and date, used instead of Tax Agile's rate. A plain number is not used as a rate
* The same exchange rates apply to transactions sent with ``` POST /v1/datamanager/vat/uploads ```
* Updated the [VAT data model](oas/schemas/indirectTaxDataModelVat.json): `document.exchangeRate` is now published as an object of rates keyed by currency pair and date, free text fields state their 1000 character limit, and `item.itemType` has three new values: `Letting of agricultural land and buildings`, `Lease of a building conferring a right in rem` and `Letting of furnished residential accommodation`
* Updated [API Documentation](../redoc-static.html)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.4.11)

### v1.4.10 - 2026-11-23
* The VAT data model is now published as [indirectTaxDataModelVat](oas/schemas/indirectTaxDataModelVat.json), refreshed to the current data model, including the latest `item.itemType` values. It's used by ``` POST /v1/determination/vat/transactions ``` and ``` POST /v1/datamanager/vat/uploads ```
* Updated [API Documentation](../redoc-static.html)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.4.10)

### v1.4.9 - 2026-11-20
* Added `splitPayments` (boolean) to the ``` POST /v1/determination/vat/transactions ``` response: true when the split payment mechanism applies to the transaction (Poland and Italy)
* Added the `Error` status to ``` GET /v1/operations/{id} ```, returned with HTTP 200 when an operation fails. `Error` is a final status: stop polling, and for an upload fetch ``` GET /v1/datamanager/vat/uploads/{id} ``` to see the error message
* Added `error` as a `status` filter value on ``` GET /v1/operations ```
* Corrected the ``` GET /v1/operations ``` documentation: the OP003, OP004 and OP005 messages, the `pageSize` default (10), and the `entryDateTimeFrom` default (30 days before the request)
* Updated [API Documentation](../redoc-static.html) to Redoc 3, with a new layout and a light and dark mode
* Added downloads for the full OpenAPI specification and the VAT data model (JSON schema) to the [API Documentation](../redoc-static.html)
* Moved the OpenAPI files from `docs/swagger` to `docs/oas`. The data model schema is still available at its old location, so existing links keep working
* Added a [VAT Filer overview](filer/filer-overview.md) link to the navigation, and fixed broken links to the API documentation and the Postman sample collection
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.4.9)

### v1.4.8 - 2026-09-10
* Added developer preview endpoints in the sample postman collection
* Updated [Postman collection v1.4.8](Tax%20Agile%20-%20sample%20collection%20-%20v1.4.8.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.4.8)

### v1.4.7 - 2026-07-17
* Added ``` GET /v1/operations ``` to list operations with query parameters of `status`, `entryDateTimeFrom` and `entryDateTimeTo`
* Updated ``` GET /v1/datamanager/vat/uploads ``` with query parameters `name`, `entryDateTimeFrom` and `entryDateTimeTo`
* Updated [API Documentation](../redoc-static.html)
* Updated [Postman collection v1.4.7](Tax%20Agile%20-%20sample%20collection%20-%20v1.4.7.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.4.7)

### v1.4.6 - 2026-07-03
* Updated some endpoints currently in Developer Preview:
  * Added query parameter to ``` GET /v0/datamanager/vat/transactions ``` of `uploadId=` to allow query by the file upload unique ID
  * Added a route into the VAT Filer preview ``` PUT /v0/filer/vat/filings/events/companies/:c/filings/:f/periods/:p/status ``` which takes a body of `{ "status": "approved" }` and updates a particular return's filing status.
* Sample [Postman collection v1.4.6](Tax%20Agile%20-%20sample%20collection%20-%20v1.4.6.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.4.6)

### v1.4.5 - 2026-06-12
* Removed - ``` /v1/auditor/vat/audits ``` 
* Updated [API Documentation](../redoc-static.html) to remove ``` /v1/auditor/vat/audits ``
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.4.5)


### v1.4.4 - 2026-05-22
* Changes were made to the structure of the request/response body for the `/v0/companies` resource. Three fields were promoted from the registration level into the VAT domain level. The changed fields are `fixedRate`, `methodRecovery` and `typeOfVatPayer`.
  * Changed request ``` POST /v0/companies ```
  * Changed response ``` GET /v0/companies/{id} ```
  * Changed request ``` PUT /v0/companies/{id} ```
* Updated [API Documentation](../redoc-static.html)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.4.4)

### v1.4.3 - 2026-05-08
* DEPRECATION ALERT: ``` POST /v1/auditor/vat/audits ``` - deprecated from 2026-06-12
* DEPRECATION ALERT: ``` DELETE /v1/auditor/vat/audits ``` - deprecated from 2026-06-12
* Updated [API Documentation](../redoc-static.html) to add DEPRECATION alert on ``` /v1/auditor/vat/audits ``
* Sample [Postman collection v1.4.3](Tax%20Agile%20-%20sample%20collection%20-%20v1.4.3.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.4.3)

### v1.4.2 - 2026-03-06
* Removed Swagger UX from developer hub, replaced with Redoc version [API Documentation](../redoc-static.html)
* Updated Developer preview of VAT Filer API including the [VAT Filer - Overview](filer/filer-overview.md) in-depth getting started guide
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.4.2)

### v1.4.1 - 2026-02-21
* Changes were made to the configuration of our load balances that handle API traffic.
* No changes for clients of the main API in this version.
* For Connector Partners this version provides the preview of the provisioning api service (contact us directly for further information)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.4.1)

### v1.4.0 - 2026-01-23
* Added OAS documentation for the `companies` resource in [API Documentation](../redoc-static.html)
  * Documented ``` POST /v0/companies ```
  * Documented ``` GET /v0/companies ```
  * Documented ``` GET /v0/companies/{id} ```
  * Documented ``` PUT /v0/companies/{id} ```
  * Documented ``` DELETE /v0/companies/{id} ```
* This adds significant capabilities to the Tax Agile API, and has warranted a version point update from v1.3.x to v1.4.x but does not introduce any breaking changes to existing functionality.
* Sample [Postman collection v1.3.9](Tax%20Agile%20-%20sample%20collection%20-%20v1.3.9.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.4.0)

### v1.3.9 - 2026-01-06
* Introduced VAT Filer via the API - see [VAT Filer - Overview](filer/filer-overview.md) for in-depth getting started documentation
  * Preview ``` GET /v0/filer/vat/filings ```
  * Preview ``` GET /v0/filer/vat/filings/events ```
  * Preview ``` GET /v0/filer/vat/filings/events/companies/:id/filings/:id/periods/:id/reports/:id/metadata ```
  * Preview ``` POST /v0/filer/vat/filings/events/companies/:id/filings/:id/periods/:id/reports/:id ```
* Sample [Postman collection v1.3.9](Tax%20Agile%20-%20sample%20collection%20-%20v1.3.9.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.3.9)

### v1.3.8 - 2025-12-12
* The "VAT Determination - Response" object schema was updated to include additional attributes which affects:
  * Changed ```POST /v1/determination/vat/transactions```
  * Changed ```GET /v1/determination/vat/transactions```
  * Changed ```GET /v1/determination/vat/transactions/{id}```
  * Changed ```GET /v1/auditor/vat/audits/{id}/results```
* Updated [Swagger](swagger/index.html)
* Sample [Postman collection v1.3.6](Tax%20Agile%20-%20sample%20collection%20-%20v1.3.6.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.3.8)

### v1.3.7 - 2025-12-05
* TLS minimum version of 1.2 is now enforced, with weaker CBC ciphers not offered.
* We added a [Coming soon](coming-soon.md) page to this Developer Hub to give you some early visibility of API changes in development.
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.3.7)

### v1.3.6 - 2025-11-29
* Introduced the Companies resource within the 'Developer Previews' folder of the Sample Postman collection. These are previews and are declared with the `v0` versioning so may change without notice. We would welcome feedback on any issues found on these endpoints, so we can move to `v1` published endpoints in early 2026.
  * Preview ``` POST /v0/companies ```
  * Preview ``` GET /v0/companies ```
  * Preview ``` GET /v0/companies/{id} ```
  * Preview ``` PUT /v0/companies/{id} ```
  * Preview ``` DELETE /v0/companies/{id} ```
* Sample [Postman collection v1.3.6](Tax%20Agile%20-%20sample%20collection%20-%20v1.3.6.postman_collection.json)

> **TLS minimum version 1.2** 
> 
> With this release, we planned to disable earlier TLS versions and disable the CBC ciphers. However, due to this release being made on 29/Nov between Black Friday and Cyber Monday; we postponed this change, until our next release. 
>
> Please ensure your API client is supporting TLS 1.2.


### v1.3.5 - 2025-05-09
* Changed ``` GET /v1/determination/vat/transactions/:id ``` to return a more specific value in the field `source`. Previously it would state `api` but not it states `calculator-api`.
* Sample [Postman collection v1.3.5](Tax%20Agile%20-%20sample%20collection%20-%20v1.3.5.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.3.5)

### v1.3.4 - 2025-02-09
* Changed ``` POST /v1/datamanager/vat/uploads ``` to add more validation multpart/form-data use-case, returning more detailed error codes/messages
* Sample (same as v1.3.3 no changes) [Postman collection v1.3.3](Tax%20Agile%20-%20sample%20collection%20-%20v1.3.3.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.3.4)

### v1.3.3 - 2024-12-14
* Changed ``` POST /v1/datamanager/vat/uploads ``` to support a data mapping being used on a JSON body payload
* Sample [Postman collection v1.3.3](Tax%20Agile%20-%20sample%20collection%20-%20v1.3.3.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.3.3)

### v1.3.2 - 2024-11-11
* Updated the VAT Data Model schema in swagger docs
  * Previously we were not correctly representing the data type `number` in the schema documentation.
  * We have corrected that, so now the schema matches the examples provided in the Postman collection.
* Sample (same as v1.3.0 no changes) [Postman collection v1.3.0](Tax%20Agile%20-%20sample%20collection%20-%20v1.3.0.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.3.2)

### v1.3.1 - 2024-09-30
* Moved the API infrastructure to be accessed via a load balancer
* Added staging-api.taxagile.io endpoint to swagger docs
* Removed test-api.taxagile.io from documentation (deprecated)
* Updated VAT Data model to include new item types
  * Admission to virtual events
  * Electric vehicle charging
* Changed ``` POST /v1/datamanager/vat/uploads ``` and ``` POST /v1/auditor/vat/audits ``` to validate the request body dates are sent in YYYY-MM-DD format. If not, a 400 will be returned.
* Updated Swagger.json as it had some minor typos in the v1.3.0 release.
* Sample (same as v1.3.0 no changes) [Postman collection v1.3.0](Tax%20Agile%20-%20sample%20collection%20-%20v1.3.0.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.3.1)

### v1.3.0 - 2024-08-09
* Published ``` POST /v1/datamanager/vat/uploads ```
* Published ``` GET /v1/datamanager/vat/uploads ```
* Published ``` GET /v1/datamanager/vat/uploads/{id} ```
* Published ``` DELETE /v1/datamanager/vat/uploads/{id} ```
* Changed ``` POST /v1/auditor/vat/audits ```
* Changed ``` GET /v1/auditor/vat/audits ```
* Changed ``` GET /v1/auditor/vat/audits/{id} ```
* Changed ``` GET /v1/auditor/vat/audits/{id}/results ```
* Changed ``` DELETE /v1/auditor/vat/audits/{id} ```
* Sample [Postman collection v1.3.0](Tax%20Agile%20-%20sample%20collection%20-%20v1.3.0.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.3.0)

### v1.2.5 - 2024-05-22
* Updated ``` POST /v1/determination/vat/transactions ``` 
  * Added a query parameter ``` taxCodeScheme ``` which can be used with ``` useTaxCodes ``` parameter to specify whether the taxCode in the response body is from Tax Codes setup in your account, or returning a known scheme (e.g. Avalara).
* Sample [Postman collection v1.2.5](Tax%20Agile%20-%20sample%20collection%20-%20v1.2.5.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.2.5)

### v1.2.4 - 2024-05-03
* Added support for the Avalara iVAT Reporting XML as an input format for VAT Filer
  *  Updated ``` POST /v1/auditor/vat/audits ```
* Sample [Postman collection v1.2.4](Tax%20Agile%20-%20sample%20collection%20-%20v1.2.4.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.2.4)

### v1.2.3 - 2024-02-20
* Updated VAT Data model to add 4 new fields:
  * date.originalDocDate
  * document.originalDocNumber
  * item.originalValue
  * item.originalVatAmountToCheck
* These fields are available in the body requests of: 
  * ``` POST /v1/determination/vat/transactions ```
  * ``` POST /v1/auditor/vat/audits ```
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.2.3)

### v1.2.2 - 2023-11-28
* Updated ``` GET /v1/auditor/vat/audits/{id}/results```
* Sample [Postman collection v1.2.2](Tax%20Agile%20-%20sample%20collection%20-%20v1.2.2.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.2.2)

### v1.2.1 - 2023-11-10
* Updated ``` POST /v1/determination/vat/transactions```
* Sample [Postman collection v1.2.1](Tax%20Agile%20-%20sample%20collection%20-%20v1.2.1.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.2.1)

### v1.2.0 - 2023-09-15
* Updated ``` POST /v1/determination/vat/transactions```
* Sample [Postman collection v1.2.0](Tax%20Agile%20-%20sample%20collection%20-%20v1.2.0.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.2.0)

### v1.1.2 - VAT Auditor - GA - v1 - 2023-07-28
* Published ``` GET /v1/auditor/vat/audits/ ```
* Published ``` GET /v1/auditor/vat/audits/{id} ```
* Published ``` GET /v1/auditor/vat/audits/{id}/results ```
* Sample [Postman collection v1.1.2](Tax%20Agile%20-%20sample%20collection%20-%20v1.1.2.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.1.2)

### v1.1.1 - 2023-06-02
* Published ``` GET /v0/auditor/vat/audits/{id}/results ```
* Sample [Postman collection v1.1.1](Tax%20Agile%20-%20sample%20collection%20-%20v1.1.1.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.1.1)

### v1.1.0 - VAT Auditor - Preview - v0 - 2023-04-28
* Published ``` POST /v1/auditor/vat/audits ```
* Published ``` GET /v0/auditor/vat/audits ```
* Published ``` GET /v0/auditor/vat/audits/{id} ```
* Published ``` DELETE /v1/auditor/vat/audits/{id} ```
* Published ``` GET /v1/operations/{id} ```
* Sample [Postman collection v1.1.0](Tax%20Agile%20-%20sample%20collection%20-%20v1.1.0.postman_collection.json)
* Release note [Release](https://github.com/taxagile/developer-hub/releases/tag/v1.1.0)

### v1.0.2 - 2023-01-06
* Added ```isExternalTransit = false``` to sample body
* Updated the response body of the transaction detail request
```GET /v1/determination/vat/transactions/{id}?detail=true```
* Sample [Postman collection v1.0.2](Tax%20Agile%20-%20sample%20collection%20-%20v1.0.2.postman_collection.json)

### v1.0.1 - VAT Determination - 2022-06-29
* Published ```GET /v1/determination/vat/transactions```
* Published ```GET /v1/determination/vat/transactions/{id}```
* Sample [Postman collection v1.0.1](Tax%20Agile%20-%20sample%20collection%20-%20v1.0.1.postman_collection.json)

### v1.0.0 - VAT Determination - GA - v1 - 2022-06-28
* Published ```POST /v1/determination/vat/transactions```
