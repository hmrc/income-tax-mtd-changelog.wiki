# Making Tax Digital for Income Tax changelog archive

***

**Note:** The changelog is now being maintained at [this page](https://github.com/hmrc/income-tax-mtd-changelog), where the latest updates will appear.

This wiki page is an archive of older changelog entries for reference.

### 1 May 2026 

The following changes are now available in Sandbox:

### Endpoint affected: Create CIS Deductions for Subcontractor


- Validation is implemented for the contractorName using a regex pattern
- The new validation error FORMAT_CONTRACTOR_NAME is introduced and returned consistently with existing error handling patterns
- Existing valid requests remain unaffected and continue to succeed
- The new error improves error reporting and is not a breaking change

---

### 1 May 2024

The following change is now available in Sandbox:

#### property-business-api v4

These endpoints no longer return HATEOAS links:

- `Create an Historic FHL UK Property Annual Submission`
- `Amend an Historic FHL UK Property Annual Submission`
- `Retrieve an Historic FHL UK Property Annual Submission`
- `Delete an Historic FHL UK Property Annual Submission`
- `Create an Historic Non FHL UK Property Annual Submission`
- `Amend an Historic Non FHL UK Property Annual Submission`
- `Retrieve an Historic Non FHL UK Property Annual Submission`
- `Delete an Historic Non FHL UK Property Annual Submission`

---

### 30 April 2024

The following changes are now available in Sandbox:
#### individual-calculations-api v5
`Retrieve a Self Assessment Tax Calculation` now supports `totalTaxableTransitionProfit` and `transitionProfitDetail` within the new `transitionProfit` object.

#### business-details-api v1
All endpoints now support `STATEFUL` gov-test-scenario.

---

### 17 April 2024

The following change is now available in Sandbox:

#### property-business-api v4

Version 4.0 of this API is now available with the following features.

These endpoints:

- `Create a UK Property Income & Expenses Period Summary` 
- `Amend a UK Property Income & Expenses Period Summary`
- `Retrieve a UK Property Income & Expenses Period Summary`
- `Create a Foreign Property Income & Expenses Period Summary` 
- `Amend a Foreign Property Income & Expenses Period Summary`
- `Retrieve a Foreign Property Income & Expenses Period Summary`

now support:

- combining `rentARoom` and `amountClaimed` values with a `consolidatedExpenses` value.
- `residentialFinancialCost` and `residentialFinancialCostsCarriedForward` fields within the `ukNonFhlProperty` object.

All expense fields for these endpoints now accept negative values and a monetary value between -99,999,999,999.99 and 99,999,999,999.99 (to two decimal places) except for `residentialFinancialCost`, `residentialFinancialCostsCarriedForward` and `rentARoom`.

---

### 16 April 2024

The following changes are now available in the Sandbox:

#### self-employment-business-api v3

- Added optional  `transitionProfitAmount` and `transitionProfitAccelerationAmount` fields in `annualAdjustmentsType` object of `Retrieve a Self-Employment Annual Submission` and `Create and Amend Self-Employment Annual Submission` endpoints.
- New error code `RULE_WRONG_TPA_AMOUNT_SUBMITTED` to `Create and Amend Self-Employment Annual Submission` endpoint.


The following changes are now available in Production:

#### individual-calculations-api v5

`Retrieve a Self Assessment Tax Calculation` includes the following properties:
- `calculation.reliefs.giftAidTaxReductionWhereBasicRateDiffers`
- `calculation.taxCalculation.incomeTax.giftAidTaxChargeWhereBasicRateDiffer` and
- `taxDeductedAtSource.taxTakenOffTradingIncome`.

In addition, `cashOrAccruals` and `documentDetails.documentDueDate` are now mandatory.

#### business-details-api v1

* `Retrieve Business Details` includes the object `quarterlyTypeElection` and 
* a new endpoint, `Create and Amend Quarterly Period Type for a Business` is now available.

#### self-assessment-accounts-api v3

New API version v3.0 is now available.

* The `Retrieve Balance and Transactions` response property `documentDueDate` is now optional.
* New endpoints `Opt Out of Coding Out`, `Retrieve Coding Out Status` and `Opt in to Coding Out` are now available.

All endpoints replace their respective v2 equivalents, which are now deprecated. Please use the new v3 endpoints instead.

#### cis-deductions-api v2

New API version v2.0 is now available

The endpoint `Retrieve CIS deductions for Subcontractor` includes 
* a new error, `RULE_TAX_YEAR_RANGE_INVALID` when the date range provided exceeds four years before the current year, and 
* the `fromDate` and `toDate` parameters have been replaced with `taxYear` and `source` path parameters.

All endpoints replace their respective v1 equivalents, which are now deprecated. Please use the new v2 endpoints instead.

#### obligations-api v2

New API version v2.0 is now available

* The endpoint `Retrieve Income Tax (Self Assessment) Final Declarations Obligations` returns an array instead of a single object.

All endpoints replace their respective v1 equivalents, which are now deprecated. Please use the new v2 endpoints instead.

---

### 11 April 2024

Update section [Mapping APIs to Self Assessment tax return forms](#mapping-apis-to-self-assessment-tax-return-forms) as follows:

- add CSV file and listing for SA108
- update CSV files (from v1 to v2) and change list of related APIs for SA100, SA101, SA102 and SA106 because of breakup of individuals-income-received-api

---

### 10 April 2024

The following change is now available in Sandbox:

#### self-assessment-bsas-api

Version `4.0` of this API supports stateful test scenarios, enabling you to submit custom test data and then retrieve or list it from a different endpoint.

A `STATEFUL` Gov-Test-Scenario has been added for the below endpoints:

- Trigger a Business Source Adjustable Summary
- List a Business Source Adjustable Summary
- Retrieve a Self-Employment Business Source Adjustable Summary (BSAS)
- Submit Self-Employment Accounting Adjustments
- Retrieve a UK Property Business Source Adjustable Summary (BSAS)
- Submit UK Property Accounting Adjustments
- Retrieve a Foreign Property Business Source Adjustable Summary (BSAS)
- Submit Foreign Property Accounting Adjustments

You can test the Self-Employment and Property Business user journeys by submitting data by using the Property Business API or the Self Employment API and then adjusting these values by using the Business Source Adjustable Summary API.

The following change is available in Sandbox and Production:

#### individual-calculations-api

Add content about Self Assessment tax return form mappings to landing page and API reference of all available versions of the API.

The following change is available in Sandbox:

#### self-assessment-accounts-api

Add content about Self Assessment tax return form mappings to landing page and API reference of all available versions of the API.

---

### 9 April 2024

As part of the breakup of individuals-income-received-api, the following APIs are available in Sandbox.

#### individuals-capital-gains-income-api

This API enables you to retrieve, create, amend or delete data relating to capital gains income.

#### individuals-dividends-income-api

This API enables you to retrieve, create, amend or delete data relating to dividends income.

#### individuals-employments-income-api

This API enables you to retrieve, create, amend or delete data relating to

- employment income
- other employment income
- non-PAYE employment income

#### individuals-foreign-income-api

This API enables you to retrieve, create, amend or delete data relating to foreign income.

#### individuals-insurance-policies-income-api

This API enables you to retrieve, create, amend or delete data relating to insurance policies income.

#### individuals-other-income-api

This API enables you to retrieve, create, amend or delete data relating to other income.

#### individuals-pensions-income-api

This API enables you to retrieve, create, amend or delete data relating to pensions income.

#### individuals-savings-income-api

This API enables you to retrieve, create, amend or delete data relating to savings income.

The following changes are available in Sandbox and Production.

#### Multiple APIs

Add content about Self Assessment tax return form mappings to landing pages and API reference of all available versions of the following APIs:

- [individuals-disclosures-api](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-disclosures-api)
- [individuals-reliefs-api](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-reliefs-api)
- [individuals-state-benefits-api](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-state-benefits-api)

---

### 21 March 2024

The following changes are now available in the Sandbox:

#### mtd-sa-test-support-api

New endpoint `Create and Amend Test ITSA Status`.

* This endpoint enables you to create and amend a test ITSA status for a specified customer (identified by a National
  Insurance number) and tax year.

---

### 15 March 2024

The following change is now available in Sandbox and Production:

#### self-assessment-accounts-api

#### individuals-business-eops-api

Deprecated endpoints will now return the following response headers:

- Deprecation - the deprecation date/time
- Link - a link to the relevant API documentation
- Sunset (if available) - date/time after which the endpoint may not be available

For more details, see
the [service guide](https://developer.service.hmrc.gov.uk/guides/income-tax-mtd-end-to-end-service-guide/documentation/how-to-integrate.html#indicating-deprecation-in-headers).

---

### 5 March 2024

The following change is now available in Sandbox and Production:

#### obligations-api

Deprecated endpoints will now return the following response headers:

- Deprecation - the deprecation date/time
- Link - a link to the relevant API documentation
- Sunset (if available) - date/time after which the endpoint may not be available

For more details, see
the [service guide](https://developer.service.hmrc.gov.uk/guides/income-tax-mtd-end-to-end-service-guide/documentation/how-to-integrate.html#indicating-deprecation-in-headers).

---

### 4 March 2024

The following changes are now available in the Sandbox:

#### self-assessment-accounts-api

* New `STATEFUL` Gov-Test-Scenarios were added to the following v3.0 endpoints:
    * `Opt In to Coding Out`
    * `Retrieve Coding Out Status`
    * `Opt Out of Coding Out`

---

### 01 March 2024

The following change is now available in Sandbox and Production:

#### cis-deductions-api

Deprecated endpoints will now return the following response headers:

- Deprecation - the deprecation date/time
- Link - a link to the relevant API documentation
- Sunset (if available) - date/time after which the endpoint may not be available

For more details, see
the [service guide](https://developer.service.hmrc.gov.uk/guides/income-tax-mtd-end-to-end-service-guide/documentation/how-to-integrate.html#indicating-deprecation-in-headers).

---

### 15 February 2024

The following change is now available in Sandbox and Production:

#### self-assessment-bsas-api

Deprecated endpoints will now return the following response headers:

- Deprecation - the deprecation date/time
- Link - a link to the relevant API documentation
- Sunset (if available) - date/time after which the endpoint may not be available

For more details, see
the [service guide](https://developer.service.hmrc.gov.uk/guides/income-tax-mtd-end-to-end-service-guide/documentation/how-to-integrate.html#indicating-deprecation-in-headers).


---

### 12 February 2024

The following change is now available in Sandbox:

#### self-assessment-accounts-api

New endpoint `Opt Out of Coding Out V3`.

* This endpoint enables a customer (identified by a National Insurance number) to opt out of coding out for a specified
  tax year.

---

### 7 February 2024

The following change is now available in Sandbox:

#### self-assessment-accounts-api

New endpoint `Opt In to Coding Out V3`.

* This endpoint enables a customer (identified by a National Insurance number) to opt in to coding out for a specified
  tax year.

---

### 2 February 2024

The following fix relating to RULE_TO_DATE_BEFORE_FROM_DATE and RULE_END_DATE_BEFORE_START_DATE validation errors has
been applied to Sandbox and Production:

* With this change, date validation logic has been loosened to allow the submission end date to be same as start date in
  the following API's

#### property-business-api

#### self-assessment-bsas-api

#### individuals-business-eops-api

#### other-deductions-api

#### self-employment-business-api

#### individuals-state-benefits-api

---

### 1 February 2024

The following change is now available in Sandbox:

#### self-assessment-accounts-api

For endpoint `Retrieve Coding Out Status`, the following MTD errors have been amended to be returned with a `RULE`
prefix:

- `BUSINESS_PARTNER_NOT_EXIST` -> `RULE_BUSINESS_PARTNER_NOT_EXIST`
- `ITSA_CONTRACT_OBJECT_NOT_EXIST` -> `RULE_ITSA_CONTRACT_OBJECT_NOT_EXIST`

---

### 29 January 2024

#### individuals-charges-api

* API version `1.0` has been retired in Sandbox and Production. Please update to use the newest available version of the
  API `2.0`.

#### individual-calculations-api

* API version `3.0` has been retired in Sandbox and Production. Please update to use the newest available version of the
  API `5.0`.
* Updated the timezone in the deprecation headers, from `UTC` to `GMT`.

---

### 24 January 2024

The following change is now available in Sandbox and Production:

#### individual-calculations-api

Deprecated endpoints will now return the following response headers:

- Deprecation - the deprecation date/time
- Link - a link to the relevant API documentation
- Sunset (if available) - date/time after which the endpoint may not be available

The 'API lifecycle & deprecation' section of the Making Tax Digital for Income Tax end-to-end service guide will be
updated with more details.

---

### 23 January 2024

The following change is now available in Sandbox:

#### self-assessment-accounts-api

New endpoint `Retrieve Coding Out Status`.

* This endpoint enables you to retrieve opt-out of coding out status for a specified customer (identified by a National
  Insurance number) and tax year.

---

### 17 January 2024

#### self-employment-business-api

* API version `v1.0` has been retired in Sandbox and Production. Please update to use the newest available version of
  the API `v3.0`.

---

### 15 January 2024

#### individual-losses-api

* API version `v3.0` has been retired in Sandbox and Production. Please update to use the newest available version of
  the API `v4.0`.

* The below API versions have been deprecated in Sandbox and Production and will no longer accept new subscriptions.
  Existing subscriptions will continue to work.
    * `individual-calculations-api v4.0`
    * `individuals-business-eops-api v2.0`
    * `individuals-expenses-api v1.0`
    * `individuals-income-received-api v1.0`
    * `property-business-api v2.0`
    * `self-assessment-bsas-api v3.0`
    * `self-employment-business-api v2.0`

---

### 5 January 2024

The following change is now available in Sandbox:

#### business-details-api

New endpoint `Create and Amend Quarterly Period Type for a Business`.

* This endpoint enables you to create and amend the type of quarterly reporting period used for a business for a
  specific tax year.

#### self-employment-business-api

For the ` Create a Self-Employment Period Summary` endpoint, the Gov Test Scenario STATEFUL will now return
RULE_MISALIGNED_PERIOD where the period start and end dates do not match the correct quarterly period dates outlined
here - https://www.gov.uk/guidance/using-making-tax-digital-for-income-tax

---

### 4 January 2024

The following changes are now available in Sandbox:

#### property-business-api

For `Create a Foreign Property Income & Expenses Period Summary`
and `Create a UK Property Income & Expenses Period Summary` endpoints:

* New Stateful Gov Test Scenario `MISALIGNED` for error `RULE_MISALIGNED_PERIOD`

---

### 21 December 2023

The following change is now available in Sandbox:

#### self-assessment-individual-details-api

New API version v2.0 is now available.

For the v2.0 `Retrieve ITSA Details` endpoint:

* New enum value `MTD ITSA Opt-Out` added to `statusReason` field.

---

### 20 December 2023

The following change is now available in Sandbox:

#### business-details-api

For `Retrieve Business Details` endpoint:

* New optional object `quarterlyTypeChoice` has been added to the response object.

#### mtd-sa-test-support-api

For `Create a Test Business` endpoint:

* New optional object `quarterlyTypeChoice` has been added to the request object.
* New error `FORMAT_QUARTERLY_PERIOD_TYPE` has been added

---

### 19 December 2023

The following changes have been made to the Developer Hub API documentation:

#### cis-deductions-api

Wording has changed to clarify and emphasise the need to pass the `taxYear` query parameter for tax years 2023-24
onwards for the following endpoints (v1.0 and v2.0):

* `Delete CIS Deductions for Subcontractor`

#### individual-calculations-api

Wording has changed to clarify and emphasise the need to pass the `taxYear` query parameter for tax years 2023-24
onwards for the following endpoints (v3.0, v4.0 and v5.0):

* `List Self Assessment Tax Calculations`

#### self-assessment-bsas-api

Wording has changed to clarify and emphasise the need to pass the `taxYear` query parameter for tax years 2023-24
onwards for the following endpoints (v3.0 and v4.0):

* `Submit Foreign Property Accounting Adjustments`
* `Submit UK Property Accounting Adjustments`
* `Submit Self-Employment Accounting Adjustments`
* `Retrieve a Foreign Property Business Source Adjustable Summary`
* `Retrieve a UK Property Business Source Adjustable Summary`
* `Retrieve a Self-Employment Business Source Adjustable Summary`
* `List Business Source Adjustable Summaries`

---

### 14 December 2023

The following changes are now available in Production:

#### business-details-api

For `Retrieve Business Details` endpoint:

* New optional fields `yearOfMigration`, `firstAccountingPeriodStartDate` and `firstAccountingPeriodEndDate`
* New array `latencyDetails` added

#### individuals-business-eops-api

New API version v3.0 is now available

For `Submit End of Period Statement for a Business` endpoint:

* New error `RULE_BUSINESS_INCOME_PERIOD_RESTRICTION` added

#### individual-calculations-api

New API version v5.0 is now available

For `Retrieve a Self Assessment Tax Calculation` endpoint:

* The field `totalAnnuityPaymentsTaxCharged` is returned as decimal in both non-TYS and TYS request.
* New object `statePension` added in all the versions
* In the `non-TYS` request:
    * New field `cessationDate` added
* In the `TYS` request:
    * New fields `cessationDate`, `commencementDate` and `itsaStatus` added
    * New objects `otherIncome` added
    * Updated field `totalAnnuityPaymentsTaxCharged` from integer to number

#### individuals-expenses-api

New API version v2.0 is now available

For `Create and Amend Employment Expenses (TYS)` endpoint:

* New error `RULE_INVALID_SUBMISSION_PENSION_SCHEME` added

#### individuals-income-received-api

New API version v2.0 is now available

For `Create and Amend Employment Financial Details` endpoint:

* New error `RULE_INVALID_SUBMISSION_PENSION_SCHEME` added

For `Create and Amend Other Income (TYS)` endpoint:

* New error `RULE_UNALIGNED_CESSATION_TAX_YEAR` added
* The field `foreignTaxCreditRelief` is now optional

For `Retrieve Other Income (TYS)` endpoint:

* New object `postCessationReceipts` added
* The field `foreignTaxCreditRelief` is now optional

#### property-business-api

New API version v3.0 is now available

The field `lossBroughtForward` is removed from the following TYS endpoints:

* `Create and Amend a Foreign Property Annual Submission`
* `Create and Amend a UK Property Business Annual Submission`
* `Retrieve a Foreign Property Annual Submission`
* `Retrieve a UK Property Business Annual Submission`

#### self-assessment-bsas-api

New API version v4.0 is now available

For `Retrieve a Self-Employment Business Source Adjustable Summary` endpoint:

* The data fields in `adjustableSummaryCalculation` now accept both positive and negative values

Updated error message for `MATCHING_RESOURCE_NOT_FOUND` in the following endpoint:

* `Trigger a Business Source Adjustable Summary`

#### self-assessment-individual-details-api

* A new microservice `Self Assessment Individual Details API` has been released. The current version (1.0) of this API
  enables you to obtain the ITSA status for a given National Insurance number for a specified tax year, and optionally
  future years after that tax year. A National Insurance number and tax year must be provided.

#### self-employment-business-api

New API version v3.0 is now available

The fields inside the `periodExpenses` and `periodDisallowableExpenses` objects now accept negative values in the
following endpoints:

* `Create a Self-Employment Period Summary (TYS)`
* `Amend a Self-Employment Period Summary (TYS)`
* `Retrieve a Self-Employment Period Summary (TYS)`

---

### 7 December 2023

The following change is now available in Sandbox:

#### business-details-api

When using the STATEFUL Gov-Test-Scenario, the `accountingType` field will default to CASH if the `accountingType` field
for a business created using the the mtd-sa-test-support-api `Create a Test Business` endpoint has not been given a
value.

The following change has been made to the Developer Hub API documentation:

#### self-employment-business-api

Wording has changed to clarify and emphasise the need to pass the `taxYear` query parameter for tax years 2023-24
onwards for the following endpoints (V1.0, v2.0 and v3.0):

* `Amend a Self-Employment Period Summary`
* `Retrieve a Self-Employment Period Summary`

---

### 30 November 2023

The following change is now available in Sandbox:

#### self-employment-business-api

New data field `taxTakenOffTradingIncome` has been added to the periodIncome object in the following v3.0 endpoints:

* Create a Self-Employment Period Summary
* Amend a Self-Employment Period Summary
* Retrieve a Self-Employment Period Summary

#### individual-calculations-api

New data field taxTakenOffTradingIncome has been added to the taxDeductedAtSource response body in Retrieve a Self
Assessment Tax Calculation (v4.0 and v5.0) endpoint.

---

### 29 November 2023

The following change is now available in Sandbox:

#### self-assessment-accounts-api

New API version 3.0 with the following change:

* `Retrieve Balance and Transactions` response field `documentDueDate` is now optional.

---

### 17 November 2023

The following change is now available in Sandbox:

#### individual-calculations-api

The following items have been added to the response of `Retrieve a Self Assessment Tax Calculation` endpoint:

* `calculation.reliefs.giftAidTaxReductionWhereBasicRateDiffers` object
* `calculation.taxCalculation.incomeTax.giftAidTaxChargeWhereBasicRateDiffers` field

---

### 15 November 2023

The following change is now available in Sandbox:

#### self-assessment-bsas-api

* The error message for 404 `MATCHING_RESOURCE_NOT_FOUND` has been updated
  in `Trigger a Business Source Adjustable Summary`

---

### 31 October 2023

An issue has been fixed in Production whereby the taxYear 2017-18 was incorrectly not accepted for the following
endpoints:

#### property-business-api

* `Retrieve a Historic FHL UK Property Business Annual Submission`
* `Create and Amend a Historic FHL UK Property Business Annual Submission`
* `Delete a Historic FHL UK Property Business Annual Submission`
* `Retrieve a Historic Non-FHL UK Property Business Annual Submission`
* `Create and Amend a Historic Non-FHL UK Property Business Annual Submission`
* `Delete a Historic Non-FHL UK Property Business Annual Submission`

---

### 30 October 2023

An issue has been fixed in Production whereby the supplied periodId was not being accepted for Q4 of tax year 2021-22,
but was, incorrectly, being accepted for Q4 of tax year 2016-17. This affects the following endpoints:

#### property-business-api

* `Retrieve a Historic Non-FHL UK Property Income & Expenses Period Summary`
* `Retrieve a Historic FHL UK Property Income & Expenses Period Summary`
* `Amend a Historic Non-FHL UK Property Income & Expenses Period Summary`
* `Amend a Historic FHL UK Property Income & Expenses Period Summary`

---

### 27 October 2023

A previous update made the final letter of a National Insurance number optional for the following API endpoints in
sandbox:

#### business-details-api

* `List All Businesses`
* `Retrieve Business Details`

#### self-assessment-test-support

* `Create a Test Business`
* `Delete a Test Business`

This change has been reverted and a full 9 digit National Insurance number format is now required.

---

### 9 October 2023

The following changes are now available in Sandbox and Production:

#### ALL MTD-APIS

* Date fields only accept within the range of 1900-01-01 and 2100-01-01.

---

### 3 October 2023

The following changes are now available in the Sandbox:

#### self-assessment-test-support

* The final letter of a National Insurance number is now optional for the following API endpoints:
    * `Create a Test Business`
    * `Delete a Test Business`

#### business-details-api

* The final letter of a National Insurance number is now optional for the following API endpoints:
    * `List All Businesses`
    * `Retrieve Business Details`

---

### 29 September 2023

The following changes are now available in the Sandbox:

#### self-employment-business-api

* Support for the `STATEFUL_DELETE` Gov-Test-Scenario for `Delete a Self-Employment Annual Submission` endpoint has
  been removed in v3.0. This has been replaced with the `STATEFUL` Gov-Test-Scenario.

#### property-business-api

* Support for the `STATEFUL_DELETE` Gov-Test-Scenarios for
  endpoints `Delete a Historic FHL UK Property Business Annual Submission`
  and `Delete a Historic Non-FHL UK Property Business Annual Submission` has
  been removed in v3.0. This has been replaced with the `STATEFUL` Gov-Test-Scenario.

#### individuals-reliefs-api

* Support for the `STATEFUL_DELETE` Gov-Test-Scenario for `Delete Charitable Giving Tax Relief` endpoint has been
  removed in v1.0. This has been replaced with the `STATEFUL` Gov-Test-Scenario.

---

### 28 September 2023

The following changes are now available in the Sandbox:

#### individuals-income-received-api

* New `STATEFUL` Gov-Test-Scenarios were added to the following v2.0 endpoints:
    * `Create and Amend`, `Retrieve` and `Delete Other Income`
    * `Create and Amend`, `Retrieve` and `Delete Savings Income`
    * `Create and Amend`, `Retrieve` and `Delete Other Capital Gains and Disposals`

#### individuals-state-benefits-api

* New `STATEFUL` Gov-Test-Scenarios were added to the following v1.0 endpoints:
    * `Create`, `Amend`, `List` and `Delete State Benefit`
    * `Amend` and `Delete State Benefit Amounts`

#### self-assessment-accounts-api

* New `STATEFUL` Gov-Test-Scenarios were added to the following v2.0 endpoints:
    * `Create or Amend`, `Retrieve` and `Delete Coding Out Underpayments and Debt Amounts`

#### cis-deductions-api

* New `STATEFUL` Gov-Test-Scenarios were added to the following v2.0 endpoints:
    * `Create` `Amend`, `Retrieve` and `Delete CIS Deductions for Subcontractor`

#### self-assessment-bsas-api

* New dynamic Gov-Test-Scenarios were added to the following v4.0 endpoints:
    * `Retrieve a Foreign Property Business Source Adjustable Summary (BSAS)`
    * `Retrieve a UK Property Business Source Adjustable Summary (BSAS)`
    * `Retrieve a Self-Employment Business Source Adjustable Summary (BSAS)`
    * `List Business Source Adjustable Summaries (BSAS)`

#### individual-calculations-api

* New `DYNAMIC` Gov-Test-Scenario was added to the following endpoints in v4.0 and later:
    * `Retrieve a Self Assessment Tax Calculation`

#### mtd-sa-test-support-api

* Additional validation error codes added to `Create a Test Business` endpoint:
    * `MISSING_FIRST_ACCOUNTING_PERIOD_START_DATE`
    * `MISSING_FIRST_ACCOUNTING_PERIOD_END_DATE`
    * `RULE_FIRST_ACCOUNTING_DATE_RANGE_INVALID`
    * `RULE_UNEXPECTED_BUSINESS_ADDRESS`
    * `RULE_MISSING_BUSINESS_ADDRESS`
    * `RULE_UNEXPECTED_TRADING_NAME`
    * `RULE_MISSING_TRADING_NAME`

#### business-details-api

* A new error `INVALID_IDTYPE` has been added to the following API endpoints:
    * `List All Businesses`
    * `Retrieve Business Details`

### 21 September 2023

The following changes are now available in the Sandbox:

#### individual-calculations-api

* Data field taxTakenOffTradingIncome has been removed from the taxDeductedAtSource response body in Retrieve a Self
  Assessment Tax Calculation (v4.0 and v5.0) endpoint.
  (This field will be reinstated in a future release).

#### self-employment-business-api

* Data field taxTakenOffTradingIncome has been removed from the periodIncome object in the following v3.0 endpoints (
  This field will be reinstated in a future release):
    * Create a Self-Employment Period Summary
    * Amend a Self-Employment Period Summary
    * Retrieve a Self-Employment Period Summary

---

### 20 September 2023

#### individual-calculations-api

Version 5.0 is now available in the sandbox with the following changes:

* The format of the `calculation.taxCalculation.totalAnnuityPaymentsTaxCharged` field has been changed from Integer to
  Decimal (decimal places <= 2).

---

### 14 September 2023

The following changes are now available in the Sandbox:

#### mtd-sa-test-support-api

* A number of corrections have been made to the Developer Hub documentation for this API. In particular,
  some `List Checkpoints` endpoint fields were incorrectly named:
    * `Checkpoints` should have been `checkpoints`, and
    * `checkpointcreationTimestamp` should have been `checkpointCreationTimestamp`.

* All endpoints on this test-support API now use application-restricted authorisation. They will still also allow valid
  user-restricted OAuth 2.0 access tokens.

---

### 6 September 2023

The following changes are now available in the Sandbox:

#### individuals-income-received-api

* New `STATEFUL` Gov-Test-Scenarios were added to the following v2 endpoints:
    * `Create and Amend`, `Retrieve` and `Delete Employment Financial Details`
    * `Create and Amend`, `Retrieve` and `Delete Insurance Policies Income`
    * `Create and Amend`, `Retrieve` and `Delete Pensions Income`
    * `Add`, `List`, `Create and Amend` and `Retrieve UK Savings Account`
    * `Create and Amend`, `Retrieve` and `Delete CGT Residential Property Disposals (non-PPD)`
    * `Create and Amend`, `Retrieve` and `Delete CGT Residential Property Disposals (PPD)`

* Code improvement for breaking change, The code changes are for v2:
    * A new `RULE_INVALID_SUBMISSION_PENSION_SCHEME` error has been added.

#### self-employment-business-api

* New `DYNAMIC` Gov-Test-Scenarios added to v3.0 endpoint:
    * `Retrieve a Self-Employment Period Summary`

#### individuals-expenses-api

* Code improvement for breaking change, The code changes are for v2:
    * A new `RULE_INVALID_SUBMISSION_PENSION_SCHEME` error has been added.

#### mtd-sa-test-support-api

* New feature `Create`, `Restore`, `List` and `Delete Checkpoint`. These endpoints enable you to create, restore, list
  and delete a checkpoint for the stateful data for a particular NINO.
* New feature `Create`,  `Delete Test Business`. These endpoints enable you to create and delete test businesses as
  required.

* Upgrade `HTTP Client` to Version 2
* New `Auto delete checkpoint` feature. This feature will auto delete checkpoints after 7 days.

---

### 23 August 2023

The following changes are now available in the Sandbox:

#### business-details-api

* For `Retrieve Business Details` endpoint:
    * Updated `taxYear1` and `taxYear2` fields in `Latency Details` response object to the format YYYY-YY (e.g 2018-19)

---

### 22 August 2023

#### self-assessment-api

* Version 2.0 is has been retired in Production and the sandbox.

#### property-business-api

* Version 1.0 is has been retired in Production and the sandbox.

#### self-assessment-bsas-api

Version 4.0 is now available in the sandbox with the following changes:

* `Retrieve Self-Employment BSAS` endpoint: Data fields within the `adjustableSummaryCalculation` response object can
  now return negative values.

#### self-assessment-biss-api

* In Production, the following properties are now mandatory in the retrieve a business income source summary endpoint
  response:
    * `total.income`
    * `total.expenses`
    * `profit.income`
    * `profit.expenses`
    * `loss.net`
    * `loss.taxable`

---

### 14 August 2023

The following change is now available in the Sandbox:

#### business-details-api

* The properties `yearOfMigration`, `firstAccountingPeriodStartDate`, `firstAccountingPeriodEndDate` and the
  object `latencyDetails` were added to the `Retrieve Business Details` endpoint.

---

### 08 August 2023

The following changes are now available in the Sandbox:

#### individual-calculations-api

* For `Retrieve a Self Assessment Tax v4.0` endpoint:
    * New data fields `cessationDate`and `commencementDate` have been added to the `businessIncomeSources` response
      object.
    * New object `otherIncome` has been added to the `calculation` response object.
    * New data field `taxTakenOffTradingIncome` has been added to the `taxDeductedAtSource` response object.
    * New data field `itsaStatus` has been added to the `personalInformation` response object.

---

### 2 August 2023

The following changes are now available in the Sandbox:

#### self-assessment-accounts-api

* For version 1.0 and later, Gov-Test-Scenario values that are not supported by the sandbox will now result in a status
  code 400 response with an error code of RULE_INCORRECT_GOV_TEST_SCENARIO.

#### business-details-api

* For version 1.0, Gov-Test-Scenario values that are not supported by the sandbox will now result in a status
  code 400 response with an error code of RULE_INCORRECT_GOV_TEST_SCENARIO.

---

### 1 August 2023

#### self-assessment-bsas-api

* Version 2.0 is has been retired in Production and the sandbox.

### 3 August 2023

#### individuals-business-eops-api

* Version 1.0 is has been retired in Production and the sandbox.

#### self-assessment-accounts-api

* Version 1.0 is has been retired in the sandbox.

#### individuals-calculations-api

* Version 2.0 is has been retired in Production and the sandbox.

### 26 July 2023

The following changes are now available in the Sandbox:

#### self-employment-business-api

New API Version v3.0 is now available

* For `v2.0` and `v3.0`:
* Updated data fields within the `periodExpenses` & `periodDisallowableExpenses` objects to accept negative values in
  the following endpoints:
    * `Create`, `Retrieve` and `Amend a Self-Employment Period Summary`
* A new data field `taxTakenOffTradingIncome` has been added to the `incomesType` object in the following endpoints:
    * `Create`, `Retrieve` and `Amend a Self-Employment Period Summary`

### individuals-charges-api

* Version 1.0 is has been deprecated in Production and the sandbox and will no longer accept new subscriptions to this
  version. Existing subscriptions will continue to work.

---

### 24 July 2023

The following changes are now available in the Sandbox:

#### individual-losses-api

* New `STATEFUL` Gov-Test-Scenarios were added to the following v4.0 endpoints:
    * `Create`, `Retrieve`, `List` and `Delete Loss Claims`
    * `Amend a Loss Claims Type`
    * `Amend Loss Claims Order`

#### individuals-income-received-api

* New `STATEFUL` Gov-Test-Scenarios were added to the following endpoints:
    * `Add`, `Amend` and `Delete Custom Employment`
    * `Retrieve` and `List Employments`
    * `Create and Amend`, `Retrieve` and `Delete Non-PAYE Employment Income`
    * `Create and Amend`, `Retrieve` and `Delete Other Employment Income`
    * `Create and Amend`, `Retrieve` and `Delete Dividends Income`
    * `Create and Amend`, `Retrieve` and `Delete UK Dividends Income`
    * `Create and Amend`, `Retrieve` and `Delete Foreign Income`

* New `DYNAMIC` Gov-Test-Scenario added to `Retrieve Other Income` endpoint

#### obligations-api

* New `DYNAMIC` Gov-Test-Scenarios added to v2.0 endpoints:
    * `Retrieve Income Tax (Self Assessment) Income and Expenditure Obligations`
    * `Retrieve Income Tax (Self Assessment) Final Declaration Obligations`
    * `Retrieve Income Tax (Self Assessment) End of Period Statement Obligations`

#### individuals-calculations-api

* New `DYNAMIC` Gov-Test-Scenario added to v3.0 `List Self Assessment Tax Calculations` endpoint

#### individuals-expenses-api

* New `DYNAMIC` Gov-Test-Scenario added to `Retrieve Employment Expenses` endpoint

#### self-employment-business-api

* New `DYNAMIC` Gov-Test-Scenario added to v2.0 `List Self-Employment Period Summaries` endpoint

#### cis-deductions-api

* New `DYNAMIC` Gov-Test-Scenario added to `Retrieve CIS Deductions for Subcontractor` endpoint

#### mtd-sa-test-support-api

* New feature in the `Delete Stateful Test Data` endpoint. This endpoint allows a developer to delete stateful test data
  using a nino supplied by
  them in the sandbox environment.

---

### 20 July 2023

The following changes are now available in the Sandbox:

#### self-employment-business-api

* `Delete a Self-Employment Annual Submission` STATEFUL_DELETE gov test scenario is deprecated and will be removed on 05
  September 2023. It will be replaced by the STATEFUL Gov-Test-Scenario.

#### property-business-api

* `Delete a Historic FHL UK Property Business Annual Submission` & ` Delete a Historic Non-FHL UK Property Business Annual Submission`
  STATEFUL_DELETE gov test scenario is deprecated and will be removed on 05 September 2023. It will be replaced by the
  STATEFUL Gov-Test-Scenario.

---

### 18 July 2023

The following changes are now available in the Sandbox:

New API Version v3.0 is now available for:

* `self-employment-business-api`
* `property-business-api`
* `individuals-business-eops-api`

* A new error `RULE_BUSINESS_INCOME_PERIOD_RESTRICTION` and gov-test-scenario `BUSINESS_INCOME_PERIOD_RESTRICTION` has
  been added to the following API endpoints:
    * `Create a Self-Employment Period Summary` for `self-employment-business-api v3`
    * `Create a UK Property Income & Expenses Period Summary` for `property-business-api v3`
    * `Submit End of Period Statement for a Business` for `individuals-business-eops-api v3`

### 14 July 2023

#### individuals-calculations-api

* Version 3.0 is has been deprecated in Production and the sandbox and will no longer accept new subscriptions to this
  version. Existing subscriptions will continue to work.

### 11 July 2023

The following changes are now available in the Sandbox:

#### individuals-income-received-api v2

* A new error `RULE_INVALID_SUBMISSION_PENSION_SCHEME` has been added to `Create and Amend Employment Expenses`.

#### individuals-expenses-api v2

* A new error `RULE_INVALID_SUBMISSION_PENSION_SCHEME` has been added to `Create and Amend Financial Details`.

#### individuals-calculations-api v4

* Updated the `totalIncomeTaxAndNicsDue` to optional in the V4.0 API documentation for
  endpoint `List Self Assessment Tax Calculations`.

---

### 10 July 2023

The following changes are now available in the Sandbox:

#### obligations-api

* For version 1.0 and later, Gov-Test-Scenario values that are not supported by the sandbox will now result in a status
  code 400 response with an error code of RULE_INCORRECT_GOV_TEST_SCENARIO.

#### individuals-reliefs-api

* `Delete Charitable Giving Tax Relief` STATEFUL_DELETE gov test scenario is deprecated and will be removed on 05
  September 2023. It will be replaced by the STATEFUL Gov-Test-Scenario.

---

### 6 July 2023

The following changes are now available in the Sandbox:

#### individuals-state-benefits

* For version 1.0, Gov-Test-Scenario values that are not supported by the sandbox will now result in a status code 400
  response with an error code of RULE_INCORRECT_GOV_TEST_SCENARIO.

---

### 3 July 2023

The following changes are now available in Production:

### individuals-charges-api

New API Version v2.0 is now available

* `Retrieve Pensions Charges` and `Create and Amend Pensions Charges` have been updated
  with `isAnnualAllowanceReduced`, `moneyPurchasedAllowance` and `taperedAnnualAllowance` removed
  from  `pensionSavingsTaxCharges` and added to  `pensionContributions`

All endpoints replace their respective v1 equivalents, which are now deprecated. Please use the new v2 endpoints
instead.

### individuals-calculations-api

New API version v4.0 is now available in Production

* `List Self Assessment Tax Calculations` has been updated: `biss` and `POA` removed from
  the `calculationType`, `totalIncomeTaxAndNicsDue` is now optional and
  `calculationTimeStamp` now has three digits for milliseconds instead of two
* `Retrieve a Self Assessment Tax Calculation` has new
  properties `calculation.endOfYearEstimate.totalAllowancesAndDeductions`, `calculation.reliefs.basicRateExtension.totalBasicRateExtension`, `calculation.reliefs.basicRateExtension.giftAidRelief`, `calculation.reliefs.basicRateExtension.pensionsContributionRelief`
  and `calculation.employmentAndPensionsIncome.employmentAndPensionsIncomeDetail.offPayrollWorker`

All endpoints replace their respective v3 equivalents, which are now deprecated. Please use the new v4 endpoints
instead.

### individuals-income-received-api

* The property `offPayrollWorker` has been added to `Create and Amend Employment Financial Details`
  and `Retrieve an Employment and its Financial Details`

---

### 28 June 2023

The following changes are now available in the Sandbox:

#### cis-deductions-api

New API Version `v2.0`
Updated Endpoint: `Retrieve CIS Deductions for Subcontractor`

* Updated endpoint URL
    * Added `taxYear` as path parameter
    * Added `source` as path parameter
    * Removed `fromDate` and `toDate` from query parameters as they are replaced by `taxYear` path parameter
* Removed `DATE_RANGE_OUT_OF_DATE` gov-test-scenario
* Added `TAX_YEAR_RANGE_INVALID` gov-test-scenario

---

### 27 June 2023

The following changes are now available in the Sandbox:

### individuals-income-received-api

* The error `RULE_DISPOSAL_DATE` was removed, and a new error, `RULE_DISPOSAL_DATE_NOT_FUTURE` added
  to `Create and Amend Other Capital Gains and Disposals`
* The description for the error `RULE_DISPOSAL_DATE` in `Create and Amend CGT Residential Property Disposals (non-PPD)`
  was updated
* The property `foreignTaxCreditRelief` is now optional
  for `Retrieve Dividends Income`, `Retrieve Pensions Income`, `Retrieve Other Income`
  and `Create and Amend Other Income`

#### obligations-api

* Updated the `status` query parameter description in the v1.0 API documentation for endpoints:
    * `Retrieve Income Tax (Self Assessment) Income and Expenditure Obligations`
    * `Retrieve Income Tax (Self Assessment) End of Period Statement Obligations`

---

### 26 June 2023

The following changes are now available in the Sandbox:

#### self-employment-business-api

* New `STATEFUL` Gov-Test-Scenarios were added to the following endpoints:
    * `Create and Amend`, `Retrieve` and `Delete Self Employment Annual Submission`
    * `Create`, `Amend`, `Retrieve` and `List Self Employment Period Summaries`

#### individuals-charges-api

* New `STATEFUL` Gov-Test-Scenario was added to the following endpoint:
    * `Create and Amend`, `Retrieve` and `Delete Pensions Charges`

#### individuals-disclosures-api

* New `STATEFUL` Gov-Test-Scenario was added to the following endpoint:
    * `Create and Amend`, `Retrieve` and `Delete Disclosures`

* New `DYNAMIC` Gov-Test-Scenario was added to the following endpoint:
    * `Retrieve Disclosures`

#### individuals-expenses-api

* New `STATEFUL` Gov-Test-Scenarios were added to the following endpoints:
    * `Create and Amend`, `Retrieve` and `Delete Other Expenses`
    * `Create and Amend`, `Retrieve` and `Delete Employment Expenses`

#### individual-losses-api

* New `STATEFUL` Gov-Test-Scenario was added to the following endpoint:
    * `Create`, `Amend`, `Retrieve`, `List` and `Delete Brought Forward Losses`

* New `DYNAMIC` Gov-Test-Scenarios were added to the following endpoints:
    * `Amend a Brought Forward Loss Amount`
    * `Amend a Loss Claim Type`
    * `List Loss Claims`

#### other-deductions-api

* New `STATEFUL` Gov-Test-Scenario was added to the following endpoint:
    * `Create and Amend`, `Retrieve` and `Delete Deductions`

#### obligations-api

* New `DYNAMIC` Gov-Test-Scenario was added to the following v1.0 endpoint:
    * `Retrieve Income Tax (Self Assessment) Final Declaration Obligations`

#### individuals-reliefs-api

* New `STATEFUL` Gov-Test-Scenarios were added to the following endpoints:
    * `Create and Amend`, `Retrieve` and `Delete Relief Investments`
    * `Create and Amend`, `Retrieve` and `Delete Other Reliefs`
    * `Create and Amend`, `Retrieve` and `Delete Foreign Reliefs`
    * `Create and Amend`, `Retrieve` and `Delete Pensions Reliefs`
    * `Create and Amend`, `Retrieve` and `Delete Charitable Giving Tax Reliefs`

#### business-details-api

* New `DYNAMIC` Gov-Test-Scenario was added to the following endpoint:
    * `Retrieve Business Details`

#### self-assessment-bsas-api

* New `DYNAMIC` Gov-Test-Scenario was added to the following endpoint:
    * `List Business Source Adjustable Summaries`

#### individuals-state-benefits-api

* New `DYNAMIC` Gov-Test-Scenario was added to the following endpoint:
    * `List State Benefits`

---

### 26 June 2023

The following changes are now available in the Sandbox:

#### obligations-api

* `Retrieve Income Tax (Self Assessment) Final Declaration Obligations`:
    * New, optional `status` query parameter. This may specify either Open or Fulfilled. If `status` isn't provided,
      both Open and Fulfilled obligations will be returned.
    * A new error code has been added: FORMAT_STATUS.
    * govTestScenarios removed: OPEN and FULFILLED.
    * The `taxYear` query parameter's default behaviour has changed. If `taxYear` isn't provided, data will be returned
      for the last 5 years, i.e. current tax year and up to 4 years previously.

---

### 22 June 2023

The following changes are now available in the Sandbox and Production:

#### cis-deductions-api

* Updated the `periodData` field description in the API documentation for:
    * `Create CIS Deductions for Subcontractor`
    * `Amend CIS Deductions for Subcontractor`
    * `Retrieve CIS Deductions for Subcontractor`

---

### 20 June 2023

The following changes are now available in the Sandbox:

#### individuals-income-received-api

* Updated endpoint `Create and Amend other income`:
    * Creation of new field `postCessationReceipts` in request object
    * Added a new `RULE_UNALIGNED_CESSATION_TAX_YEAR`
* Updated endpoint `Retrieve other income`:
    * Creation of new field `postCessationReceipts` in response object

---

### 16 June 2023

The following changes are now available in the Sandbox:

#### individuals-reliefs-api

* For version 1.0, Gov-Test-Scenario values that are not supported by the sandbox will now result in a status code 400
  response with an error code of RULE_INCORRECT_GOV_TEST_SCENARIO.

---

### 14 June 2023

The following changes are now available in the Sandbox:

#### individuals-income-received-api

New API Version `v2.0`
Updated Endpoint: `Create and Amend Dividends Income`

* The field `foreignTaxCreditRelief`  in request objects: `dividendIncomeReceivedWhilstAbroad` and  `foreignDividend` is
  now optional.

Updated Endpoint: `Create and Amend Pensions Income`

* The field `foreignTaxCreditRelief`  in request object: `foreignPension` is now optional.

Updated Endpoint: `Retrieve Savings Income`

* The field `foreignTaxCreditRelief`  in request object: `foreignInterest` is now optional.

#### individuals-calculations-api

New API Version `v4.0`
Updated Endpoint: `List Self Assessment Tax Calculations`

* The field `totalIncomeTaxAndNicsDue`  in request object: `taxCalculations` is now optional.

---

### 7 June 2023

The following changes are now available in the Sandbox:

#### cis-deductions-api

* For version 1.0 and later, Gov-Test-Scenario values that are not supported by the sandbox will now result in a status
  code 400 response with an error code of RULE_INCORRECT_GOV_TEST_SCENARIO.

---

### 6 June 2023

The following change is now available in the Sandbox:

#### self-assessment-assist (HMRC Assist API)

* Renamed from transactional-risking to self-assessment-assist and taxyear included as part of URL
    * Error codes and description updated and additional error codes added please refer
      to [endpoint documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-assist)
      for details.

---

### 1 June 2023

The following changes are now available in the Sandbox:

#### property-business-api

* New `STATEFUL` Gov-Test-Scenarios were added to the following endpoints:
    * `Create and Amend` and `Retrieve UK Property Business Annual Submission`
    * `Create and Amend` and `Retrieve a Foreign Property Annual Submission`
    * `Delete a Property Annual Submission`
    * `Create and Amend`, `Retrieve` and `Delete a Historic non-FHL UK Property Business Annual Submission`
    * `Create and Amend`, `Retrieve` and `Delete a Historic FHL UK Property Business Annual Submission`
    * `Create`, `Amend`, `List` and `Retrieve a Historic non-FHL UK Property Income & Expenses Period Summary`
    * `Create`, `Amend`, `List` and `Retrieve a Historic FHL UK Property Income & Expenses Period Summary`
    * `Create`, `Amend` and `Retrieve a Foreign Property Income & Expenses Period Summary`
    * `Create`, `Amend` and `Retrieve UK Property Income & Expenses Period Summary`
    * `List Property Income & Expenses Period Summaries`

#### obligations-api

* For version 1.0, new `DYNAMIC` Gov-Test-Scenarios were added to the following endpoints:
    * `Retrieve Income Tax (Self Assessment) End of Period Statement Obligations`
    * `Retrieve Income Tax (Self Assessment) Income and Expenditure Obligations`

#### individual-losses-api

* New `DYNAMIC` Gov-Test-Scenario was added to the `List Brought Forward Losses` endpoint.

#### business-details-api

* New `CASH` and `ACCRUALS` Gov-Test-Scenarios were added to the `Retrieve Business Details` endpoint.

#### mtd-sa-test-support-api

* A new microservice `Self-Assessment Test Support API` has been released and is available to developers in the
  sandbox environment. The current version (1.0) of this API provides a means for developers to delete all
  vendor-supplied stateful test data in the sandbox environment.

---

### 31 May 2023

The following changes are now available in the Sandbox.

#### self-employment-business-api

* Added new `BOTH_EXPENSES_SUPPLIED` Gov-Test-Scenario to the following endpoints:
    * Create a Self-Employment Period Summary
    * Amend a Self-Employment Period Summary
* Gov-Test-Scenario values that are not supported by the sandbox will now result in a status code 400 response with an
  error code of `RULE_INCORRECT_GOV_TEST_SCENARIO`.

#### individuals-expenses-api

* Added new `TAX_YEAR_NOT_ENDED` Gov-Test-Scenario to the following endpoints:
    * Create and Amend Employment Expenses
    * Ignore Employment Expenses
* Gov-Test-Scenario values that are not supported by the sandbox will now result in a status code 400 response with an
  error code of `RULE_INCORRECT_GOV_TEST_SCENARIO`.

---

### 26 May 2023

The following change is now available in the Sandbox.

#### self-assessment-bsas-api

* For version 2.0 and later, Gov-Test-Scenario values that are not supported by the sandbox will now result in a status
  code 400 response with an error code of RULE_INCORRECT_GOV_TEST_SCENARIO.

---

### 24 May 2023

The following changes are now available in the Sandbox.

#### self-assessment-biss-api

* For version 2.0 and later, Gov-Test-Scenario values that are not supported by the sandbox will now result in a status
  code 400 response with an error code of RULE_INCORRECT_GOV_TEST_SCENARIO.

---

### 18 May 2023

**✂️ Deprecation of API versions**

The following API versions have been deprecated in Production and Sandbox:

#### individual-losses-api

* **Individual Losses API V3.0**

#### self-employment-business-api

* **Self Employment Business API V1.0**

These deprecated versions cannot be subscribed to any longer. However, they can be called if the subscription was made
before this status change.

---

### 17 May 2023

The following changes are now available in the Sandbox and Production.

#### individuals-income-received-api

* `RULE_LOSSES_GREATER_THAN_GAIN` error was removed for following endpoints:
    * `Create and Amend 'Report and Pay Capital Gains Tax on Residential Property' Overrides (PPD)`
    * `Create and Amend CGT Residential Property Disposals (non-PPD)`

* `RULE_COMPLETION_DATE_BEFORE_DISPOSAL_DATE` error was removed for the following endpoint:
    * `Create and Amend CGT Residential Property Disposals (non-PPD)`

The following changes are now available in the Sandbox.

#### individuals-income-received-api

* New gov-test-scenarios were added for `Create and Amend Other Capital Gains and Disposals` endpoint:
    * `INVALID_DISPOSAL_DATE`
    * `INVALID_ACQUISITION_DATE`

* New gov-test-scenarios were added for `Create and Amend 'Report and Pay Capital Gains Tax on Residential Property'
  Overrides (PPD)` endpoint:
    * `RULE_DUPLICATED_PPD_SUBMISSION_ID`
    * `RULE_TAX_YEAR_NOT_ENDED`

* New gov-test-scenarios were added for `Create and Amend CGT Residential Property Disposals (non-PPD)` endpoint:
    * `RULE_ACQUISITION_DATE_AFTER_DISPOSAL_DATE`
    * `RULE_COMPLETION_DATE`
    * `RULE_DISPOSAL_DATE`

---

### 16 May 2023

The following changes are now available in the Sandbox and Production.

### individuals-income-received-api

* Added new `TAX_YEAR_NOT_ENDED` Gov-Test-Scenario to the following endpoints:
    * `Ignore Employment`
    * `Unignore Employment`
    * `Create and Amend Employment Financial Details`

### property-business-api

* Added new `PROPERTY_INCOME_ALLOWANCE` Gov-Test-Scenario to the following endpoints:
    * `Create and Amend a Foreign Property Annual Submission`
    * `Create and Amend a UK Property Annual Submission`
* Added new `DUPLICATE_COUNTRY_CODE` Gov-Test-Scenario to the following endpoints:
    * `Create and Amend a Foreign Property Annual Submission`

---

### 15 May 2023

The following changes are now available in the Sandbox.

#### other-deductions-api

* For version 1.0 and later, Gov-Test-Scenario values that are not supported by the sandbox will now result in a status
  code 400 response with an error code of `RULE_INCORRECT_GOV_TEST_SCENARIO`.

---

### 11 May 2023

The following changes are now available in the Sandbox.

#### individual-losses-api

* For version 3.0 and later, Gov-Test-Scenario values that are not supported by the sandbox will now result in a status
  code 400 response with an error code of `RULE_INCORRECT_GOV_TEST_SCENARIO`.

---

### 3 May 2023

The following changes are now available in the Sandbox.

#### obligations-api

New API Version `v2.0`

Updated Endpoint: `Retrieve Income Tax (Self Assessment) Final Declaration Obligations (V2)`

* Response body updated to be an array of obligations
* Error `RULE_TAX_YEAR_NOT_SUPPORTED` description and message updated
* Error `RULE_TAX_YEAR_TOO_LONG` replaced with `RULE_TAX_YEAR_RANGE_INVALID`
* Gov-Test-Scenario `MULTIPLE` added

---

### 27 April 2023

The following changes are now available in the Sandbox.

#### individuals-disclosures-api

* For version 1.0, Gov-Test-Scenario values that are not supported by the sandbox will now result in a status code 400
  response with an error code of `RULE_INCORRECT_GOV_TEST_SCENARIO`.

#### individuals-expenses-api

* For version 1.0, Gov-Test-Scenario values that are not supported by the sandbox will now result in a status code 400
  response with an error code of `RULE_INCORRECT_GOV_TEST_SCENARIO`.

---

### 20 April 2023

The following changes are now available in the Sandbox.

#### individuals-charges-api

* For versions 1.0 and later, Gov-Test-Scenario values that are not supported by the sandbox will now result in a status
  code 400 response with an error code of `RULE_INCORRECT_GOV_TEST_SCENARIO`.

---

### 18 April 2023

#### Improved documentation

We have switched to a new tool for publishing API documentation. The details of API endpoints are now presented in an
improved format in Production and the sandbox.

We have also updated the descriptions of a number of properties across the APIs to make them easier to understand.

#### business-details-api

The following changes have been made to the documentation:

* Added missing `message` attribute to all example error codes
* Documented that `correlationId` is mandatory

#### cis-deductions-api

The following changes are now available in Production:

* Some error response status codes are corrected from 403 to 400 for the following endpoints:
    * `Amend CIS Deductions For Subcontractor`
    * `Create CIS Deductions For Subcontractor`
    * `Retrieve CIS Deductions For Subcontractor`
* Updated endpoint `Amend CIS Deductions for Subcontractor`
    * New error `RULE_TAX_YEAR_NOT_SUPPORTED` added
    * Providing empty `periodData` array now returns a `RULE_INCORRECT_OR_EMPTY_BODY_SUBMITTED` error
* Updated endpoint `Create CIS Deductions for Subcontractor`
    * Providing empty `periodData` array now returns a `RULE_INCORRECT_OR_EMPTY_BODY_SUBMITTED` error

#### individual-calculations-api

The following changes are now available in Production:

* Some error response status codes are corrected from 403 to 400 for the following `v3.0` endpoints:
    * `Submit a Self Assessment Final Declaration`
    * `Trigger a Self Assessment Tax Calculation`
* A new field is added to `Retrieve a Self Assessment Tax Calculation` endpoint:
    * `underLowerProfitThreshold` to section `calculation.taxCalculation.nics.class2Nics`
* New error codes are added for `Submit a Self Assessment Final Declaration` endpoint:
    * `RULE_FINAL_DECLARATION_TAX_YEAR`
    * `RULE_FINAL_DECLARATION_IN_PROGRESS`
* New Gov-Test-Scenario header values added to support new errors

* The `biss` option of the `calculationType` field is removed from `List Self Assessment Tax Calculations`

* Documentation has been updated for `List Self Assessment Tax Calculations`
    * Description of the endpoint
    * Description of the `calculationTimestamp` field

#### individual-losses-api

The following changes are now available in Production:

* Some error response status codes are corrected from 403 to 400 for the following `v4.0` endpoints:
    * `Amend a Brought Forward Loss Amount`
    * `Create a Brought Forward Loss`
    * `Create a Loss Claim`
    * `Delete a Brought Forward Loss`

* New API Version `v4.0` is available with the following endpoints:
    * `List Loss Claims`
    * `List Brought Forward Losses`

Both endpoints replace their respective v3 equivalents, which are now deprecated, and not available in v4. Please use
the new v4 endpoints instead.

The new endpoints require a tax year path parameter; previously this was an optional query parameter.

In v3, if either endpoint is called without the tax year query parameter, the array returned will include losses for all
available tax years up to the latest completed tax year.

* Documentation updated to clarify description of `Create Loss Claims` endpoint.

#### individuals-business-eops-api

The following changes are now available in Production:

* An error response status code is corrected from 403 to 400 for `Submit End of Period Statement for a Business` `v2.0`

#### individuals-charges-api

The following changes are now available in Production:

* Updated endpoint `Delete Pension Charges`
    * New error `RULE_TAX_YEAR_NOT_SUPPORTED` added
* Documentation for `Delete Pension Charges` is updated with the missing `message` attribute added to all example error
  codes

#### individuals-disclosures-api

The following changes are now available in Production:

* Some error response status codes are corrected from 403 to 400 for these endpoints:
    * `Create and Amend Disclosures`
    * `Create Marriage Allowance Claim`
    * `Delete Disclosures`

#### individuals-expenses-api

The following changes are now available in Production:

* `RULE_TAX_YEAR_NOT_SUPPORTED` description and message are updated to indicate that there could be a maximum as well as
  a minimum supported tax year

* Updated documentation:
  The descriptions of these endpoints are updated:
    - `Create And Amend Employment Expenses`
    - `Ignore Employment Expenses`
    - `Create And Amend Other Expenses`
    - `Delete Other Expenses`
    - `Retrieve Other Expenses`

* `Amend Employment Expenses` renamed to `Create And Amend Employment Expenses`

* `Amend Other Expenses` renamed to `Create And Amend Other Expenses`

#### individuals-income-received-api

The following changes are now available in Production:

* Some error response status codes are corrected from 403 to 400 for the following endpoints:
    * `Add a UK Savings Account`
    * `Create and Amend ‘Report and Pay Capital Gains Tax on Property’ Overrides (PPD)`
    * `Ignore Employment`
    * `Unignore Employment`
    * `Amend Custom Employment`
    * `Delete Custom Employment`
* Updated endpoint `Create and Amend Savings Income`
    * `foreignTaxCreditRelief` is changed from mandatory to optional
* Updated endpoint `Create and Amend Employment Financial Details`
    * New error `NOT_ALLOWED_OFF_PAYROLL_WORKER` is added
* Documentation is updated:
* `Capital Gains on Residential Property Disposals` resources are updated
* `Create and Amend Employment Financial Details` description is updated
* `Delete Employment Financial Details` description is updated
* `Ignore Employment` description is updated
* `Unignore Employment` description is updated
* `Create and Amend a UK Savings Account Annual Summary`
  and `Retrieve UK Savings Account Annual Summary` - `taxedUkInterest` field is updated
* `Create and Amend Pensions Income` and `Retrieve Pensions Income` - `taxableAmount` field is updated
* `Create And Amend Savings Income` request and `Retrieve Savings Income` response - `grossAmount` field is updated
* `Create And Amend Savings Income` request and `Retrieve Savings Income` response - `specialWithholdingTax` field is
  updated
* `Create And Amend Dividends Income` request and `Retrieve Dividends Income` response - `specialWithholdingTax` field
  is updated

#### individuals-reliefs-api

The following changes are now available in Production:

* Error response status codes are corrected from 403 to 400 for `Create and Amend Other Reliefs`.
* Description and message are updated for `RULE_TAX_YEAR_NOT_SUPPORTED` to indicate that there could be a maximum as
  well as a minimum supported tax year.

* Updated endpoint `Create And Amend Relief Investments` - `knowledgeIntensive` field is now optional

#### individuals-state-benefits-api

The following changes are now available in Production:

* Some error response status codes are corrected from 403 to 400 for the following endpoints:
    * `Create State Benefit`
    * `Ignore State Benefit`
    * `Unignore State Benefit`
* Updated documentation:
    * Updated name and description for the endpoint `Amend State Benefit Amounts`
    * Updated description for `Ignore State Benefit`
    * Updated description for `Unignore State Benefit`
* Added new Gov-Test-Scenario header values for `Ignore State Benefit`, `Unignore State Benefit`, `Amend State Benefit`
  and `Create State Benefit`, see [sandbox changelog](https://github.com/hmrc/income-tax-mtd-changelog#13-april-2023)

#### obligations-api

The following changes are now available in Production:

* Some error response status codes are corrected from 403 to 400 for the following endpoints:
    * `Retrieve Income Tax (Self Assessment) Crystallisation Obligations`
    * `Retrieve Income Tax (Self Assessment) End of Period Statement Obligations`
    * `Retrieve Income Tax (Self Assessment) Income and Expenditure Obligations`
* Updated documentation:
    * Updated the description for `ruleFromDateNotSupported` error
    * Renamed endpoint from `Retrieve Income Tax (Self Assessment) Crystallisation Obligations`
      to `Retrieve Income Tax (Self Assessment) Final Declaration Obligations`
    * Updated the downstream URL for all three endpoints

#### other-deductions-api

The following changes are now available in Production:

* Updated the description and message for `RULE_TAX_YEAR_NOT_SUPPORTED` to indicate that there could be a maximum as
  well as a minimum supported tax year
* Updated documentation
* Endpoint `Amend Other Deductions` renamed to `Create And Amend Other Deductions`

#### property-business-api

The following changes are now available in Production:

* Updated the descriptions of:
    * `Amend a Historic FHL UK Property Income & Expenses Period Summary`
    * `Create a Historic FHL UK Property Income & Expenses Period Summary`
    * `Create a Historic Non-FHL UK Property Income & Expenses Period Summary`

#### self-assessment-accounts-api

The following changes are now available in Production:

* Updated `List Self Assessment Payments & Allocation Details` - added `MISSING_PAYMENT_LOT_ITEM`
  and `RULE_INCONSISTENT_QUERY_PARAMS` errors

* Updated documentation:
    * Updated the description of `List Self Assessment Payments & Allocation Details`
    * Updated the description and message for `RULE_TAX_YEAR_NOT_SUPPORTED` to indicate that there could be a maximum as
      well as a minimum supported tax year

#### self-assessment-biss-api

The following changes are now available in Production:

* Error response status code corrected from 403 to 400 for `Retrieve a Business Income Source Summary`

#### self-assessment-bsas-api

The following changes are now available in Production:

* Some error response status codes are corrected from 403 to 400 for the `v3.0` following endpoints:
    * `Submit Foreign Property Accounting Adjustments`
    * `Submit Self-Employment Accounting Adjustments`
    * `Submit UK Property Accounting Adjustments`
    * `Trigger a Business Source Adjustable Summary`

#### self-employment-business-api

The following changes are now available in Production:

* New API Version `v2.0`. The following endpoints have been updated to replace their respective v1 equivalents. Please
  use the new v2 endpoints instead.

* `Create a Self-Employment Period Summary`
    * Added `RULE_INVALID_SUBMISSION_PERIOD` and `RULE_INVALID_SUBMISSION_END_DATE` errors
* `Create a Self-Employment Period Summary`, `Retrieve a Self-Employment Period Summary`, `Amend a Self-Employment Period Summary`
* In all 3 endpoints, renamed `periodAllowableExpenses` and all its properties to remove the word "allowable";
  e.g. `periodAllowableExpenses` becomes `periodExpenses`.
* Updated documentation - updated the description of `periodExpenses` field

The following change is now available in the Sandbox:

For versions 1.0 and later, Gov-Test-Scenario values that are not supported by the sandbox will now result in a status
code 400 response with an error code of `RULE_INCORRECT_GOV_TEST_SCENARIO`.

---

### 14 April 2023

The following changes are now available in the Sandbox.

#### individuals-charges-api

Minor clarifications made to the developer hub documentation for the `Create and Amend Pension Charges` endpoint:

* Fixed the `isAnnualAllowanceReduced` description to clarify that it's a mandatory field
* Updated the `formatProviderName` and `formatProviderAddress` error descriptions

### 13 April 2023

The following changes are now available in the Sandbox:

#### individuals-state-benefits-api

* New Gov-Test-Scenario header values added to `Amend State Benefit` and `Create State Benefit`:
    * `START_DATE_AFTER_TAX_YEAR_END`
    * `END_DATE_BEFORE_TAX_YEAR_START`
* New Gov-Test-Scenario header value added to `Ignore State Benefit`, `Unignore State Benefit`
  and `Create State Benefit`:
    * `TAX_YEAR_NOT_ENDED`

### 30 March 2023

The following changes are now available in the Sandbox:

#### individuals-income-received-api

* For version 1.0, Gov-Test-Scenario values that are not supported by the sandbox will now result in a status code 400
  response with an error code of `RULE_INCORRECT_GOV_TEST_SCENARIO`.

### 22 March 2023

The following changes are now available in the Sandbox.

#### individuals-income-received-api

Minor clarifications made to developer hub documentation. The following descriptions were updated:

* `grossAmount` field in `Create And Amend Savings Income` request and `Retrieve Savings Income` response.
* `specialWithholdingTax` field in `Create And Amend Savings Income` request and `Retrieve Savings Income` response.
* `specialWithholdingTax` field in `Create And Amend Dividends Income` request and `Retrieve Dividends Income` response.

#### individual-losses-api

Minor clarifications made to developer hub documentation:

* Updated description of Create Loss Claims endpoint.

Updated Endpoint: `Amend Loss Claims Order`

* Fix HATEOAS links in response

Updated Endpoint: `List Loss Claims`

* Fix HATEOAS links in response

#### self-employment-business-api

Minor clarifications made to developer hub documentation:

* Updated description of `periodExpenses` field in multiple endpoints.

---

### 15 March 2023

The following changes are now available in the Sandbox.

#### individuals-charges-api

New API Version `v2.0`

Updated Endpoint: `Create and Amend Pension Charges (V2)`

* Fields added to the `pensionContributions` request
  object: `isAnnualAllowanceReduced`, `moneyPurchasedAllowance`, `taperedAnnualAllowance`
* Fields removed from the `pensionSavingsTaxCharges` request
  object: `isAnnualAllowanceReduced`, `moneyPurchasedAllowance`, `taperedAnnualAllowance`

Updated Endpoint: `Retrieve Pension Charges (V2)`

* Fields added to the `pensionContributions` response
  object: `isAnnualAllowanceReduced`, `moneyPurchasedAllowance`, `taperedAnnualAllowance`
* Fields removed from the `pensionSavingsTaxCharges` response
  object: `isAnnualAllowanceReduced`, `moneyPurchasedAllowance`, `taperedAnnualAllowance`

---

### 14 March 2023

The following changes are now available in the Sandbox.

#### property-business-api

* For versions 2.0 and later, Gov-Test-Scenario values that are not supported by the sandbox will now result in a status
  code 400 response with an error code of `RULE_INCORRECT_GOV_TEST_SCENARIO`.

---

### 8 March 2023

The following changes are now available in the Sandbox.

#### Individual-losses-api

New API Version `v4.0`

New endpoints in v4:

* `List Loss Claims`
* `List Brought Forward Losses`

Both endpoints replace their respective v3 equivalents, which are now deprecated, and not available in v4. Please use
the new v4 endpoints instead.

The new endpoints require a tax year path parameter; previously this was an optional query parameter.

In v3, if either endpoint is called without the tax year query param, the array returned will include losses for all
available tax years up to the latest completed tax year.

#### Individuals-income-received-api

Endpoint: `Retrieve an Employment and its Financial Details`

* Updated response data field `offPayrollWorker` to be optional

#### Individual-calculations-api

Endpoint: `Submit a Self Assessment Final Declaration`

* New error codes added:
    * `RULE_FINAL_DECLARATION_TAX_YEAR`
    * `RULE_FINAL_DECLARATION_IN_PROGRESS`

* New Gov-Test-Scenario header values added to support new errors.

---

### 23 February 2023

The following changes are now available in the Sandbox.

#### Self-employment-business-api

New API Version `v2.0`

Endpoint: `Retrieve a Self-Employment Period Summary`

* Renamed `periodAllowableExpenses` and all its properties, removing ‘allowable’
    * e.g `periodAllowableExpenses` → `periodExpenses`

Endpoint: `Amend a Self-Employment Period Summary`

* Renamed `periodAllowableExpenses` and all its properties, removing ‘allowable’
    * e.g `periodAllowableExpenses` → `periodExpenses`

Endpoint: `Create a Self-Employment Period Summary`

* Renamed `periodAllowableExpenses` and all its properties, removing ‘allowable’
    * e.g `periodAllowableExpenses` → `periodExpenses`

#### Self-assessment-api

self-assessments-api `v2.0` has now been deprecated

---

### 22 February 2023

The following changes are now available in the Sandbox.

#### Individuals-charges-api

Endpoint: `Create and Amend Pension Charges`

* Fields added to the `pensionSavingsTaxCharges`
  object: `isAnnualAllowanceReduced`, `moneyPurchasedAllowance`, `taperedAnnualAllowance`
* Fields removed from the `pensionContributions`
  object: `isAnnualAllowanceReduced`, `moneyPurchasedAllowance`, `taperedAnnualAllowance`

Endpoint: `Retrieve Pensions Charges`

* Fields added to the `pensionSavingsTaxCharges`
  object: `isAnnualAllowanceReduced`, `moneyPurchasedAllowance`, `taperedAnnualAllowance`
* Fields removed from the `pensionContributions`
  object: `isAnnualAllowanceReduced`, `moneyPurchasedAllowance`, `taperedAnnualAllowance`

---

### 25 January 2023

The following changes are now available in the Sandbox.

#### Property-business-api

Endpoint: `Retrieve a UK Property Income & Expenses Period Summary`

* Added `periodCreationDate` field

Endpoint: `Create a UK Property Income & Expenses Period Summary`

* Added TYS downstream error codes for endpoint

#### Individuals-income-received-api

Endpoint: `Retrieve an Employment and its Financial Details`

* New field `offPayrollWorker` added to the `employment` object

Endpoint: `Create and Amend Employment Financial Details`

* New field `offPayrollWorker` added to the `employment` object

---


## 10th January 2023

The following changes were made to sandbox.

For the following endpoints, some error response status codes have been corrected from 403 Forbidden to 400 Bad Request:

* cis-deductions-api v1.0
  * Amend CIS Deductions For Subcontractor
  * Create CIS Deductions For Subcontractor
  * Retrieve CIS Deductions For Subcontractor
* individual-calculations-api v3.0
  * Submit a Self Assessment Final Declaration
  * Trigger a Self Assessment Tax Calculation
* individual-losses-api v1.0
  * Amend a Brought Forward Loss Amount
  * Create a Brought Forward Loss
  * Create a Loss Claim
  * Delete a Brought Forward Loss
* individuals-business-eops-api v2.0
  * Submit End of Period Statement for a Business
* individuals-disclosures-api v1.0
  * Create and Amend Disclosures
  * Create Marriage Allowance Claim
  * Delete Disclosures
* individuals-income-received-api v1.0
  * Add a UK Savings Account
  * Create and Amend ‘Report and Pay Capital Gains Tax on Property’ Overrides (PPD)
  * Ignore Employment
  * Unignore Employment
* individuals-reliefs-api v1.0
  * Create and Amend Other Reliefs
* individuals-state-benefits-api v1.0
  * Create State Benefit
  * Ignore State Benefit
  * Unignore State Benefit
* obligations-api v1.0
  * Retrieve Income Tax (Self Assessment) Crystallisation Obligations
  * Retrieve Income Tax (Self Assessment) End of Period Statement Obligations
  * Retrieve Income Tax (Self Assessment) Income and Expenditure Obligations
* self-assessment-biss-api v2.0
  * Retrieve a Business Income Source Summary
* self-assessment-bsas-api v3.0
  * Submit Foreign Property Accounting Adjustments
  * Submit Self-Employment Accounting Adjustments 
  * Submit UK Property Accounting Adjustments
  * Trigger a Business Source Adjustable Summary

The following changes were made to sandbox.

For the following APIs, the RULE_TAX_YEAR_NOT_SUPPORTED description and message have been updated to indicate that there could be a maximum as well as a minimum supported tax year:

* individuals-charges-api v1.0
* individuals-expenses-api v1.0
* individuals-income-received-api v1.0
* individuals-reliefs-api v1.0
* individuals-state-benefits-api v1.0
* other-deductions-api v1.0
* self-assessment-accounts-api v2.0

### individuals-expenses-api `v1.0`

For endpoint `Create And Amend Other Expenses`:
* Update endpoint name to include ‘create’.

## 9th January 2023

#### individual-calculations-api, individual-business-eops-api, and self-assessment-accounts-api

**✂️ Deprecation of API versions** `API version Deprecation` `Deployed to Production`
* The following API versions have been deprecated:

  #### individual-calculations-api
   * **Individual Calculations API V2.0**

  #### individuals-business-eops-api
   * **Individual Business End of Period API V1.0**

These deprecated versions cannot be subscribed to any longer. However, they can be called if the subscription was made before this status change. 


**✂️ Deprecation of API versions** `API version Deprecation` `Deployed to Sandbox`
* The following API versions have been deprecated:

  #### self-assessment-accounts-api
   * **Self Assessment Accounts API V1.0**

These deprecated versions cannot be subscribed to any longer. However, they can be called if the subscription was made before this status change. 



## 5th January 2023

### individual-calculations-api `v3.0`

For endpoint:
`Retrieve a Self Assessment Tax Calculation`

* Added new field underLowerProfitThreshold to section calculation.taxCalculation.nics.class2Nics.
* Added totalAllowancesAndDeductions field Path: calculation.endOfYearEstimate.totalAllowancesAndDeductions.
* Added totalBasicRateExtension, giftAidRelief, pensionContributionReliefs new field Path: calculation.reliefs.basicRateExtension.
* Added offPayrollWorker (OPW) flag for API#1885. Path: calculation.employmentAndPensionsIncome.employmentAndPensionsIncomeDetail.


## 21 December 2022

### self-assessment-accounts-api `v1.0` and `v2.0`

* Minor re-wording of the Coding Out endpoint descriptions in the API documentation.

## 15 December 2022

### property-business-api `v2.0`

* Update the API documentation to clarify usage of "historic" endpoints.

## 14 December 2022

The following changes were made to production.

### self-assessment-accounts-api `v2.0`

The following Payments & Liabilities and Coding our Underpayments and Debts endpoints are now available:   

* `Retrieve History of a Self Assessment Charge`
* `Retrieve Self Assessment Balance and Transactions`
* `List Self Assessment Payments & Allocation Details`
* `Retrieve Coding Out underpayments and debt amounts`
* `Create or Amend Coding out underpayment and debt amounts`
* `Delete Coding Out underpayments and debt amounts`

### property-business-api `v2.0`

The following Historic FHL and non-FHL UK Property Business endpoints are now available:

* `Retrieve a Historic FHL UK Property Business Annual Submission`
* `Create and Amend a Historic FHL UK Property Business Annual Submission`
* `Delete a Historic FHL UK Property Business Annual  Submission`
* `Retrieve a Historic Non-FHL UK Property Business Annual Submission`
* `Create and Amend a Historic Non-FHL UK Property Business Annual Submission`
* `Delete a Historic Non-FHL UK Property Business Annual  Submission`
* `List Historic FHL UK Property Income & Expenses Period Summary`
* `Create a Historic FHL UK Property Income & Expenses Period Summary`
* `Retrieve a Historic FHL UK Property Income & Expenses Period Summary`
* `Amend a Historic FHL UK Property Income & Expenses Period Summary`
* `List Historic Non-FHL UK Property Income & Expenses Period Summary`
* `Create a Historic Non-FHL UK Property Income & Expenses Period Summary`
* `Retrieve a Historic Non-FHL UK Property Income & Expenses Period Summary`
* `Amend a Historic Non-FHL UK Property Income & Expenses Period Summary`

### individuals-income-received-api `v1.0`

The following Dividends and Savings Income endpoints are now available:

* `Retrieve Dividends Income`
* `Create and Amend Dividends Income`
* `Delete Dividends Income`
* `Create and Amend Savings Income`
* `Retrieve Savings Income`
* `Delete Savings Income`
* `List All UK Savings Accounts`
* `Add a UK Savings Account`




### individuals-reliefs-api `v1.0`

The following Charitable Givings endpoints are now available:

* `Retrieve Charitable Giving Tax Relief`
* `Create and Amend Charitable Giving Tax Relief`
* `Delete Charitable Giving Tax Relief`




### self-employment-business-api `v1.0`

The following endpoints are now available:

* `Retrieve a Self-Employment Annual Submission`
* `Create and Amend a Self-Employment Annual Submission`
* `Delete a Self-Employment Annual Summary`
* `List Self-Employment Period Summaries`
* `Create a Self-Employment Period Summary`
* `Retrieve a Self-Employment Period Summary`
* `Amend a Self-Employment Period Summary`

## 1 December 2022

The following changes were made to sandbox.

#### individual-calculations-api `v3.0`
For endpoint:
* `List Self Assessment Tax Calculations`
  * _RULE_TAX_YEAR_NOT_SUPPORTED_ description and message updated to indicate that there could be a maximum as well as a minimum supported tax year.
  * taxYear query parameter description updated to clarify that calculations from a single tax year are returned with the default as the current tax year.

For endpoint:
* `Retrieve a Self Assessment Tax Calculation`
  * _RULE_TAX_YEAR_NOT_SUPPORTED_ description and message updated to indicate that the endpoint 
returns calculations from a single tax year, which by default is the current tax year.

For endpoint:
* `Trigger a Self Assessment Tax Calculation`
  * _RULE_TAX_YEAR_NOT_SUPPORTED_ description and message updated to indicate that there could be a maximum as well as a minimum supported tax year.
  * New error codes added applicable to tax years from 2023-24:
_RULE_INCOME_SOURCES_CHANGED_, _RULE_RESIDENCY_CHANGED_, _RULE_TAX_YEAR_NOT_ENDED_, 
_RULE_RECENT_SUBMISSIONS_EXIST_,
_RULE_CALCULATION_IN_PROGRESS_, and _RULE_BUSINESS_VALIDATION_FAILURE_.
  * New Gov-Test-Scenario header values added to support new errors.


#### self-employment-business api `v1.0`

For endpoints:
* `Delete Self-Employment Annual Submission`
* `Create and Amend Self-Employment Annual Submission`
* and `Retrieve a Self-Employment Annual Submission`
  * _RULE_TAX_YEAR_NOT_SUPPORTED_ description and message updated to indicate that there could be a maximum as well as a minimum supported tax year.
    
For endpoint:
* `Create Self-Employment Period Summary`
  * New error codes added applicable to tax years from 2023-24: _RULE_TAX_YEAR_NOT_SUPPORTED_, _RULE_DUPLICATE_SUBMISSION_.
  * New Gov-Test-Scenario header values added to support new errors.

For endpoint:
* `Amend Self-Employment Period Summary`
  * New _taxYear_ query parameter added that must be supplied only for tax years from 2023-24.
  * New error codes added applicable to tax years from 2023-24: 
_RULE_TAX_YEAR_NOT_SUPPORTED_, _FORMAT_TAX_YEAR_, _RULE_TAX_YEAR_RANGE_INVALID_.
  * New error codes added applicable to tax years earlier than 2023-24: _INVALID_TAX_YEAR_PARAMETER_.
  * New Gov-Test-Scenario header values added to support new errors.


#### property-business-api `v2.0`

For endpoints:
* `Create and Amend a Foreign Property Annual Submission`
* `Create and Amend a UK Property Business Annual Submission`
* `Retrieve a Foreign Property Annual Submission`
* `Retrieve a UK Property Business Annual Submission`
* `Create a Foreign Property Income & Expenses Period Summary`
* `Create a UK Property Income & Expenses Period Summary`
* `Amend a Foreign Property Income & Expenses Period Summary`
* `Amend a UK Property Income & Expenses Period Summary`
* `List Property Income & Expenses Period Summaries`
* `Retrieve a Foreign Property Income & Expenses Period Summary`
* `Retrieve a UK Property Income & Expenses Period Summary`
* and `Delete a Property Annual Submission`
  * _RULE_TAX_YEAR_NOT_SUPPORTED_ description and message updated to indicate that there could be a maximum as well as a minimum supported tax year.


#### self-assessment-biss-api `v2.0`

For endpoint:
* `Retrieve a Business Income Source Summary`
  * _RULE_TAX_YEAR_NOT_SUPPORTED_ description and message updated to indicate that there could be a maximum as well as a minimum supported tax year.


#### individuals-business-eops-api `v2.0`

For endpoint:
* `Submit End of Period Statement for a Business`
  * For tax years from 2023-24 a generic _RULE_BUSINESS_VALIDATION_FAILURE_ can occur without an errorId.
  * New error codes added applicable to tax years from 2023-24: _RULE_TAX_YEAR_NOT_SUPPORTED_.
  * New Gov-Test-Scenario header values added to support new errors.


#### individual-losses-api `v3.0`

For endpoint:
* `List Loss Claims`
  * _RULE_TAX_YEAR_NOT_SUPPORTED_ description and message updated to indicate that there could be a maximum as well as a minimum supported tax year.
  * _taxYearClaimedFor_ is mandatory for returning data related to tax years from 2023-24.

For endpoint:
* `List Brought Forward Losses`
  * _RULE_TAX_YEAR_NOT_SUPPORTED_ description and message updated to indicate that there could be a maximum as well as a minimum supported tax year.
  * _taxYearBroughtForwardFrom_ is mandatory for returning data related to tax years from 2023-24.


#### self-assessment-bsas-api `v3.0`

For endpoints:
* `Submit Foreign Property Accounting Adjustments`
* `Submit UK Property Accounting Adjustments`
* and `Submit Self-Employment Accounting Adjustments`
  * New _taxYear_ query parameter added that must be supplied only for tax years from 2023-24.
  * New error codes added applicable to tax years from 2023-24:
    _RULE_TAX_YEAR_NOT_SUPPORTED_, _FORMAT_TAX_YEAR_, _RULE_TAX_YEAR_RANGE_INVALID_.
  * New error codes added applicable to tax years earlier than 2023-24: _INVALID_TAX_YEAR_PARAMETER_.
  * New Gov-Test-Scenario header values added to support new errors.

For endpoint:
* `Trigger a Business Source Adjustable Summary`
  * New error codes added applicable to tax years from 2023-24: _RULE_TAX_YEAR_NOT_SUPPORTED_.
  * New Gov-Test-Scenario header values added to support new errors.

For endpoint:
* `List Business Source Adjustable Summaries`
  * _RULE_TAX_YEAR_NOT_SUPPORTED_ description and message updated to indicate that there could be a maximum as well as a minimum supported tax year.

For endpoints:
* `Retrieve a Foreign Property Business Source Adjustable Summary`
* `Retrieve a Self-Employment Business Source Adjustable Summary`
* and `Retrieve a UK Property Business Source Adjustable Summary`
  * New _taxYear_ query parameter added that must be supplied only for tax years from 2023-24.
  * New error codes added applicable to tax years from 2023-24:
    _RULE_TAX_YEAR_NOT_SUPPORTED_, _FORMAT_TAX_YEAR_, _RULE_TAX_YEAR_RANGE_INVALID_.
  * New error codes added applicable to tax years earlier than 2023-24: _INVALID_TAX_YEAR_PARAMETER_.
  * New Gov-Test-Scenario header values added to support new errors.

***

</details>

<details closed>

<summary>
 <b>14 November 2022</b>

 - self-assessment-biss-api
 </summary>

#### self-assessment-biss-api

:confetti_ball: **New endpoints available for testing in Sandbox** `v2.0` `Documentation + Testable in Sandbox`

  **Endpoints for self-assessment-biss-api:** 
  - Retrieve a Business Income Source Summary

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-biss-api/2.0)

</details>

<details closed>

<summary>
 <b>31 October 2022</b>

 - New `taxYear` query parameter for a small number of APIs
</summary>

New `taxYear` query parameter for a small number of APIs, now available for testing in Sandbox. This parameter will be required from tax years 2023-24 onwards, but should not be included for tax years prior to that.

The following API endpoints are affected and available for testing:

**[Self-Employment Business](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-employment-business-api/1.0):**
 - List self-employment period summaries
 - Retrieve a self-employment period summary

**[CIS Deductions](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/cis-deductions-api/1.0):**
 - Delete CIS deductions for a subcontractor 

Click the above links for the API developer documentation.

</details>

<details closed>


<summary>
 <b>28 October 2022</b>

 - self-assessment-accounts-api
 </summary>

#### self-assessment-accounts-api

:confetti_ball: **New endpoints available for testing in Sandbox** `v2.0` `Documentation + Testable in Sandbox`

  **Endpoints for self-assessment-accounts-api:** 
  - Retrieve History of a Self Assessment Charge
  - Retrieve Self Assessment Balance & Transactions
  - List Self Assessment Payments & Allocation Details

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-accounts-api/2.0)

</details>

<details closed>

<summary>
 <b>21 October 2022</b>

 - individuals-reliefs-api
 </summary>

#### individuals-reliefs-api

:confetti_ball: **New endpoints available for testing in Sandbox** `v1.0` `Documentation + Testable in Sandbox`

  **Endpoints for Charitable Giving:** 
  - Create & Amend Charitable Giving Tax Relief for a Tax Year
  - Retrieve Charitable Giving Tax Relief for a Tax Year
  - Delete Charitable Giving Tax Relief for a Tax Year

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-reliefs-api/1.0)

</details>


</details>

<details closed>
<summary>
 <b>17 October 2022</b>

 - property-business-api
 </summary>

#### property-business-api

:confetti_ball: **New endpoints available for testing in Sandbox** `v2.0` `Documentation + Testable in Sandbox`

  **Endpoints for Historic Furnished Holiday Lettings (FHL) UK Property Business Annual Submission:** 
  - Retrieve a Historic Furnished Holiday Lettings (FHL) UK Property Business Annual Submission
  - Create & Amend a Historic FHL UK Property Business Annual Submission
  - Delete a Historic FHL Uk Property Business Annual Submission

  **Endpoints for Historic Non-Furnished Holiday Lettings (Non-FHL) UK Property Business Annual Submission:** 
  - Retrieve a Historic Non-FHL UK Property Business Annual Submission
  - Create & Amend a Historic Non-FHL UK Property Business Annual Submission
  - Delete a Historic Non-FHL UK Property Business Annual Submission

  **Endpoints for Historic Furnished Holiday Lettings (FHL) UK Property Income & Expenses Period Summary:** 
  - Retrieve a Historic FHL UK Property Income & Expenses Period Summary
  - Amend a Historic FHL UK Property Income & Expenses Period Summary
  - Create a Historic FHL Property Income & Expenses Period Summary
  - List Historic FHL Property Income & Expenses Period Summary

  **Endpoints for Historic Non-Furnished Holiday Lettings (Non-FHL) UK Property Income & Expenses Period Summary:** 
  - Retrieve a Historic non-FHL Property Income & Expenses Period Summary
  - Amend a Historic non-FHL Property Income & Expenses Period Summary
  - Create a Historic non-FHL Property Income & Expenses Period Summary
  - List Historic FHL Property Income & Expenses Period Summary

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0)

</details>


</details>

<details closed>

<summary>
<b> 14 October 2022</b>

`These changes are available for testing in Sandbox`

- individuals-income-received-api

</summary>

#### individuals-income-received-api

**Create and amend UK dividends income annual summary & Create and Amend a UK savings account annual summary -**

Downstream Request URL changed specific for 23/24 tax year & newer only

Downstream Tax Year format has changed (eg. 23-24)

Updated tax year format in downstream request mapping

Changes to downstream errors:

* Renamed INVALID_TYPE(400)  to  INVALID_INCOMESOURCE_TYPE(400) 
* Renamed INVALID_TAXYEAR(400) to  INVALID_TAX_YEAR(400)
* Added INVALID_CORRELATIONID (400)
* Removed INVALID_PAYLOAD from 422 
* NOT_FOUND_INCOME_SOURCE  was previously a 403 code, this is now renamed to INCOME_SOURCE_NOT_FOUND and is now a 404 code
* Added INCOMPATIBLE_INCOME_SOURCE (422)
* Added TAX_YEAR_NOT_SUPPORTED (422)
* MISSING_CHARITIES_NAME_GIFT_AID was previously a 403 code, this is now a 422 code
* MISSING_GIFT_AID_AMOUNT was previously a 403 code, this is now a 422 code
* MISSING_CHARITIES_NAME_INVESTMENT was previously a 403 code, this is now a 422 code
* MISSING_INVESTMENT_AMOUNT was previously a 403 code, this is now a 422 code
* INVALID_ACCOUNTING_PERIOD was previously a 403 code, this is now a 422 code
* Removed NOT_FOUND (404)
* Updated vendor error message and description for TAX_YEAR_NOT_SUPPORTED


**Retrieve UK dividends income annual summary & Retrieve UK savings account annual summary -**

Downstream Request URL changed specific for 23/24 tax year & newer only

Downstream Tax Year format has changed (eg. 23-24)

Changes to downstream errors:
* INVALID_TAXYEAR (400) changed to INVALID_TAX_YEAR
* Added INVALID_CORRELATION_ID (400)
* INVALID_INCOME_SOURCE (400) changed to INVALID_INCOMESOURCE_ID (400)
* Added INVALID_INCOMESOURCE_TYPE  (400)
* NOT_FOUND_PERIOD (404) renamed to SUBMISSION_PERIOD_NOT_FOUND
* NOT_FOUND_INCOME_SOURCE (404) there are currently 2 codes with different descriptions, there is now only 1 code renamed to INCOME_DATA_SOURCE_NOT_FOUND 
* Added new code TAX_YEAR_NOT_SUPPORTED (422)
* Updated vendor error message and description for TAX_YEAR_NOT_SUPPORTED

**Retrieve other employment income -**

Downstream Request URL changed specific for 23/24 tax year & newer only

Downstream Tax Year format has changed (eg. 23-24)

Use the already existing taxYear parameter for TYS backend APIs as well.

SchemePlanType was incorrect, EMI is now Enterprise Management Incentive instead of Equated Monthly Instalment 

Changes to downstream errors:

* NO_DATA_FOUND (404) re-named to NOT_FOUND (404)
* Added TAX_YEAR_NOT_SUPPORTED (422)
* Updated vendor error message and description for RULE_TAX_YEAR_NOT_SUPPORTED

**Delete other employment income**

Downstream Request URL changed specific for 23/24 tax year & newer only

Downstream Tax Year format has changed (eg. 23-24)

Changes to downstream errors:
* Added downstream error code TAX_YEAR_NOT_SUPPORTED (422)
* Updated vendor error message and description for RULE_TAX_YEAR_NOT_SUPPORTED

</details>

***

<details closed>

<summary>
<b> 25 August 2022</b>

`This change is available for testing in the Sandbox`

- self-assessment-accounts-api

</summary>

#### self-assessment-accounts-api
:wrench: **DUPLICATE_ID_NOT_ALLOWED Error code added**

The "Create or Amend Coding Out underpayment and debt amounts" endpoint doesn't allow duplicate ID values in the request.
Requests with duplicate IDs will now result in the DUPLICATE_ID_NOT_ALLOWED response error code.

The documentation for this change can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-accounts-api/1.0)

</details>

<details closed>
<summary>
<b>26 July 2022</b>

`Now Available in Production`

New API versions:
- individual-calculations-api `v3.0`

</summary>

#### individual-calculations-api v3.0 [documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/3.0)
:wrench: **Updates to the following endpoint** `v3.0` `Available in Production`
- List Self Assessment Tax Calculations
- Trigger a Self Assessment Tax Calculation
- Submit a Self Assessment Final Declaration
- Retrieve a Self Assessment Tax Calculation

</details>

<details closed>
<summary>
 <b>13 June 2022</b>

 - self-employment-business-api
 </summary>

#### self-employment-business-api

🎉 **New API Version - `v1.0` `Now Available in Sandbox`**

:confetti_ball: **Endpoints available for testing in Sandbox** `v1.0` `Documentation + Testable in Sandbox`
  - **Retrieve a Self-Employment Annual Submission**
  - **Create and Amend Self-Employment Annual Submission**
  - **Delete a Self-Employment Annual Submission**
  - **List Self-Employment Period Summaries**
  - **Create a Self-Employment Period Summary**
  - **Retrieve a Self-Employment Period Summary**
  - **Amend a Self-Employment Period Summary**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-employment-business-api/1.0)

</details>

<details closed>
<summary>
 <b>25 May 2022</b>

 - individual-business-eops-api
 </summary>

#### individual-business-eops-api

🎉 **New API Version - `v2.0` `Now Available in Sandbox`**

:confetti_ball: **Endpoint available for testing in Sandbox** `v2.0` `Documentation + Testable in Sandbox`
  - **Submit End of Period Statement for a Business**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-business-eops-api/2.0)

</details>


<details closed>
<summary>
 <b>25 May 2022</b>

 - individual-calculations-api
 </summary>

#### individual-calculations-api

:wrench: **Updates to the following endpoint `v3.0`**

  - **Retrieve a Self Assessment Tax Calculation**
    - `type` in inputs.allowancesReliefsAndDeductions array changed to optional
    - `dtaRate` in calculation.reliefs.foreignTaxCreditRelief.foreignTaxCreditReliefDetail array now allows decimal values up to 2 decimal places

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/3.0)

</details>


<details closed>
<summary>
 <b>23 May 2022</b>

 - individuals-income-received-api
 </summary>

#### individuals-income-received-api `v1.0`

The field occupationalPension will now be returned for customer added employments

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-income-received-api/1.0)

</details>

<details closed>
<summary>
 <b>17 May 2022</b>

 - individual-calculations-api
 </summary>

#### individual-calculations-api

🎉 **New API Version - `v3.0` `Now Available in Sandbox`**

:confetti_ball: **Endpoints available for testing in Sandbox** `v3.0` `Documentation + Testable in Sandbox`
  - **List Self Assessment Tax Calculations**
  - **Trigger a Self Assessment Tax Calculation**
  - **Retrieve a Self Assessment Tax Calculation**
  - **Submit a Self Assessment Final Declaration**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/3.0)

</details>

<details closed>
<summary>
 <b>27 April 2022</b>

 - individual-losses-api
 - self-assessment-biss-api
 </summary>

#### individual-losses-api and self-assessment-biss-api
**⛔️ Retirement of API versions** `API version retirement` `No Longer Available in Sandbox and Production`
* The following API versions have been retired and are no longer available in Sandbox and Production:

  #### individual-losses-api
   * **Individual Losses API V2.0**

  #### self-assessment-biss-api
   * **Business Income Source Summary V1.0**

</details>

<details closed>
<summary>
<b>14 April 2022</b>

- property-business-api
- self-assessment-biss-api
- individual-losses-api
- self-assessment-bsas-api

</summary>

#### property-business-api, self-assessment-biss-api, individual-losses-api, and self-assessment-bsas-api
**✂️ Deprecation of API versions** `API version Deprecation` `Deployed to Production`
* The following API versions have been deprecated:

  #### property-business-api
   * **Property Business API V1.0**

  #### self-assessment-biss-api
   * **Business Income Source Summary API V1.0**

  #### individual-losses-api
   * **Individual Losses API V2.0**

  #### self-assessment-bsas-api
   * **Business Source Adjustable Summary API V2.0**

These deprecated versions cannot be subscribed to any longer. However, they can be called if the subscription was made before this status change. 
</details>

<details closed>
<summary>
<b>30 March 2022</b>

- individuals-income-received-api

</summary>

#### individuals-income-received-api [documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-income-received-api/1.0)

:wrench: **Updates to the following endpoint** `v1.0` `Available in Production`
- Delete a Custom Employment
  - New error (RULE_DELETE_FORBIDDEN) when attempting to delete an HMRC held employment
  - Corresponding new Gov-Test-Scenario (DELETE_FORBIDDEN) 
</details>

<details closed>
<summary>
<b>29 March 2022</b>

- All MTD Repositories

</summary>

### All MTD Repositories

📦 Upgraded dependencies and plugins
</details>

<details closed>
<summary>
<b>22 March 2022</b>

`Now Available in Production`

New API versions:
- individual-losses-api `v3.0`
- self-assessment-biss-api `v2.0`
- self-assessment-bsas-api `v3.0`
- property-business-api `v2.0`

Updates:
- self-assessment-api `v2.0`
- individuals-income-received-api `v1.0`
- individuals-business-eops-api `v1.0`

</summary>

#### individual-losses-api v3.0 [documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-losses-api/3.0)
:wrench: Business ID is now mandatory for UK Property.

#### self-assessment-biss-api v2.0 [documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-biss-api/2.0)
:wrench: Business ID is now mandatory for UK Property. Redesigned endpoint.

#### self-assessment-bsas-api v3.0 [documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/3.0)
:wrench: Additional fields and redesigned 'summary' response.

#### property-business-api v2.0 [documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0)
:wrench: Additional fields for Foreign Property. Additional endpoints for UK Property for tax years 2022-23 onwards. For UK property previous years, continue to use self-assessment-api.

#### self-assessment-api v2.0 [documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-api/2.0)
:wrench: Additional tax year rules for UK Property periods and annuals, which support up to tax year 2021-22. Additional rules for self-employment annuals regarding the field 'tradingIncomeAllowance'.

#### individuals-income-received-api v1.0 [documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-income-received-api/1.0)
:wrench: Retrieve All CGT Residential Property Disposals and Overrides (Includes PPD and Non-PPD) updated with new field 'ppdYearToDate'.

#### individuals-business-eops-api v1.0 [documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-business-eops-api/1.0)
:wrench: Additional errors added. 

</details>

<details closed>
<summary>
<b>21 March 2022</b>

- self-assessment-bsas-api
</summary>

#### self-assessment-bsas-api

:wrench: **Updates to the following endpoint** `v3` `Deployed to Sandbox`  

- Retrieve a Self-Employment Business Source Adjustable Summary (BSAS)
  - `taxableProfit` and `adjustedIncomeTaxLoss` in `adjustableSummaryCalculation` changed to integers
  - `adjustedSummaryCalculation` object changed to optional
  - `costOfGoodsBoughtDisallowable` in `adjustedSummaryCalculation.additions` renamed to `costOfGoodsDisallowable`
  - Responses section updated to include three examples; Full expenses, Consolidated Expenses and Trading Allowance.

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/3.0)

</details>

<details closed>
<summary>
<b>17 March 2022</b>

- self-assessment-bsas-api
</summary>

#### self-assessment-bsas-api

:wrench: **Updates to the following endpoint** `v3` `Deployed to Sandbox`  

- Retrieve a Self-Employment Business Source Adjustable Summary (BSAS)
  - the `goodAndServicesOwnUse` field has been renamed `goodsAndServicesOwnUse` (in `adjustableSummaryCalculation.additions` and in `adjustedSummaryCalculation.additions`)

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/3.0)

</details>

<details closed>
<summary>
<b>9 March 2022</b>

- self-assessment-api
- property-business-api
</summary>

#### self-assessment-api

:wrench: **Updates to the following endpoint** `r3` `Deployed to Sandbox`  

- Update and Retrieve Properties (both FHL and Other) Annual Summary
- Update and Retrieve Self-Employment Annual Summary
  - `lossBroughtForward` element has been removed from `adjustments`

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-api/2.0)

#### property-business-api

:wrench: **Updates to the following endpoint** `all versions` `Deployed to Sandbox`  

- Amend and Retrieve Annual Summary
  - `lossBroughtForward` element has been removed from `adjustments`

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0)

</details>

<details closed>
<summary>
<b>2 March 2022</b>

- individuals-income-received-api
</summary>

#### individuals-income-received-api

:wrench: **Updates to the following endpoint** `v1.0` `Deployed to Sandbox`  

- Retrieve an Employment
  - The addition of the optional boolean field `occupationalPension`

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-income-received-api/1.0)

</details>

<details closed>
<summary>
<b>28 February 2022</b>

- individuals-expenses-api
- self-assessment-biss-api
</summary>

#### individuals-expenses-api

🔧 **Amend Employment Expenses** `v1.0` `Sandbox`
- new gov-test-scenario added (NOT_FOUND)
- new error - MATCHING_RESOURCE_NOT_FOUND

🔧 **Ignore Employment Expenses** `v1.0` `Sandbox`
- new gov-test-scenario added (NOT_FOUND)
- new error - MATCHING_RESOURCE_NOT_FOUND

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-expenses-api/1.0)

#### self-assessment-biss-api

:book: **Retrieve Business Income Source Summary** `v2.0` `Sandbox`
- Added RULE_NO_INCOME_SUBMISSIONS_EXIST error and gov-test-scenario to Documentation

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-biss-api/2.0)

</details>

<details closed>
<summary>
<b>24 February 2022</b>

- self-assessment-bsas-api
- individual-losses-api
</summary>

#### self-assessment-bsas-api

🎉 **New API Version - `v3.0` `Now Available in Sandbox`**

:confetti_ball: **Endpoints available for testing in Sandbox** `v3.0` `Documentation + Testable in Sandbox`
  - **List Business Source Adjustable Summaries**
  - **Trigger a Business Source Adjustable Summary**
  - **Retrieve a Self Employment Business Source Adjustable Summary (BSAS)**
  - **Submit Self-Employment Accounting Adjustments**
  - **Retrieve a UK Property Business Source Adjustable Summary (BSAS)**
  - **Submit UK Property Accounting Adjustments**
  - **Retrieve a Foreign Property Business Source Adjustable Summary (BSAS)**
  - **Submit Foreign Property Accounting Adjustments**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/3.0)

#### individual-losses-api
🎉 **New API Version - `v3.0` `Now Available in Sandbox`**

:confetti_ball: **Endpoints available for testing in Sandbox** `v3.0` `Documentation + Testable in Sandbox`
  - **List Brought Forward Losses**
  - **Create a Brought Forward Loss**
  - **Retrieve a Brought Forward Loss**
  - **Delete a Brought Forward Loss**
  - **Amend a Brought Forward Loss Amount**
  - **List Loss Claims**
  - **Create a Loss Claim**
  - **Retrieve a Loss Claim**
  - **Delete a Loss Claim**
  - **Amend a Loss Claim Type**
  - **Amend Loss Claims Order**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-losses-api/3.0)

</details>

<details closed>
<summary>
<b>22 February 2022</b>

- self-assessment-bsas-api
- individuals-business-eops-api
</summary>

#### self-assessment-bsas-api

:book: **Endpoint with only documentation available in Sandbox** `v3.0` `Documentation only`
  - **Submit Self-Employment Accounting Adjustments**

:wrench: **Updates to the following endpoint** `v3.0` `Documentation only`
  - **Retrieve a Foreign Property Business Source Adjustable Summary**
     - The following fields have been updated from integers to decimals for Foreign Non-FHL
       - adjustableSummaryCalculation.countryLevelDetail.taxableProfit
       - adjustableSummaryCalculation.countryLevelDetail.adjustedIncomeTaxLoss
       - adjustedSummaryCalculation.countryLevelDetail.taxableProfit
       - adjustedSummaryCalculation.countryLevelDetail.adjustedIncomeTaxLoss

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/3.0)

#### individuals-business-eops-api
:wrench: **Updates to the following endpoint** `v1.0` `Testable in Sandbox`
  - **Submit End of Period Statement for a Business**
     - New error RULE_BUSINESS_VALIDATION_FAILURE, with Gov-Test-Scenario.

</details>

<details closed>
<summary>
<b>21 February 2022</b>

- self-assessment-bsas-api
</summary>

#### self-assessment-bsas-api

:book: **Documentation updated for the following endpoints** `v3.0` `Documentation only `
  - **Retrieve a Foreign Property Business Source Adjustable Summary**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/3.0)
</details>

<details closed>
<summary>
<b>17 February 2022</b>

- self-assessment-bsas-api
</summary>

#### self-assessment-bsas-api

:book: **Documentation updated for the following endpoints** `v3.0` `Documentation only `
  - **Retrieve a UK Property Business Source Adjustable Summary**
    - Field `inputs.submissionPeriods` marked as mandatory (as per Foreign Property and Self-Employment endpoints)  
  
  - **Retrieve a UK Property Business Source Adjustable Summary**, **Retrieve a Foreign Property Business Source Adjustable Summary**
and **Retrieve a Self-Employment Property Business Source Adjustable Summary**
    - Field `inputs.typeOfBusiness` marked as mandatory

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/3.0)

</details>

<details closed>
<summary>
<b>17 February 2022</b>

- individuals-income-received-api
- self-assessment-bsas-api
</summary>

#### individuals-income-received-api

:wrench: **Updates to the following endpoint** `v1.0` `Deployed to Sandbox`  

Retrieve All CGT Residential Property Disposals and Overrides
  * The removal of the 'ppdReturnCharge' field in 'MultiplePropertyDisposals' and 'SinglePropertyDisposals' objects
  * The addition of the 'ppdYearToDate' in the 'PpdService' object

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-business-eops-api/1.0)

#### self-assessment-bsas-api

:book: **Endpoint with only documentation available in Sandbox** `v3.0` `Documentation only`
  - **Submit UK Property Accounting Adjustments**


:wrench: **Update to the following endpoints** `v3.0` `Documentation only`
  - **Retrieve a UK Property Business Source Adjustable Summary**
  - **Submit UK Property Accounting Adjustments**
  
  Url changed to state 'uk-property' instead of 'property'
  
The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/3.0)

</details>

<details closed>
<summary>
<b>16 February 2022</b>

- self-assessment-bsas-api
- individuals-business-eops-api
</summary>

#### self-assessment-bsas-api

:book: **Endpoint with only documentation available in Sandbox** `v3.0` `Documentation only`
  - **Submit Foreign Property Accounting Adjustments**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/3.0)

#### individuals-business-eops-api

:wrench: **Gov-Test-Scenario Updates** `v1.0` `Deployed to Sandbox`  
* The updates to the Gov-Test-Scenarios for `Submit End of Period Statement for a Business` include the following:
  * The removal of `RULE_` prefix from Gov-Test-Scenarios
  * MATCHING_RESOURCE_NOT_FOUND updated to NOT_FOUND
  * The addition of the new Gov-Test-Scenarios CONSOLIDATED_EXPENSES and MISMATCHED_END_DATE.

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-business-eops-api/1.0)

</details>

<details closed>
<summary>
<b>15 February 2022</b>

- self-assessment-bsas-api
</summary>

#### self-assessment-bsas-api

:book: **Endpoint with only documentation available in Sandbox** `v3.0` `Documentation only`
  - **Trigger a Business Source Adjustable Summary**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/3.0)

</details>

<details closed>
<summary>
<b>14 February 2022</b>

- self-assessment-api
- self-assessment-bsas-api
</summary>

#### self-assessment-api

:wrench: Updates to the following endpoints `v2.0` `Deployed to Sandbox`
  1. **Get a self-employment annual summary**
  2. **Amend a self-employment annual summary**
     * Updated max value of `1000.00` for allowances.tradingAllowance
     * Removal of field nonFinancials.payVoluntaryClass2Nic
 
ℹ️<br>
[Self Assessment API](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-api/2.0) UK Property periodics and annuals endpoints are available for tax years up to 2021-22.<br>
Future years are supported by the [Property Business API](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0).<br>
 
  3. **Create a non-FHL UK property update period**
  4. **Get a non-FHL UK property business annual summary**
  5. **Amend a non-FHL UK property business annual summary**
  6. **Create a FHL UK property update period**
  7. **Get a FHL UK property business annual summary**
  8. **Amend a FHL UK property business annual summary**
     * New error `RULE_TAX_YEAR_NOT_SUPPORTED` when using tax year 2022-23 onwards.
     * New Gov-Test-Scenario header `RULE_TAX_YEAR_NOT_SUPPORTED`.

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-api/2.0)

#### self-assessment-bsas-api

:wrench: **Add RULE_TYPE_OF_BUSINESS_INCORRECT error for retrievals endpoints (to match corresponding submission endpoints)** `v3.0` `Deployed to Sandbox`
  - **Retrieve a Self Employment Business Source Adjustable Summary (BSAS)**
     - Error replaces RULE_NOT_SELF_EMPLOYMENT
  - **Retrieve a UK Property Business Source Adjustable Summary (BSAS)**
     - Error replaces RULE_NOT_UK_PROPERTY
  - **Retrieve a Foreign Property Business Source Adjustable Summary (BSAS)**
     - Error replaces RULE_NOT_FOREIGN_PROPERTY

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/3.0)

</details>

<details closed>
<summary>
<b>11 February 2022</b>

- self-assessment-api
- self-assessment-bsas-api
</summary>

#### self-assessment-api

:wrench: **Updated description and example capitalAllowanceSingleAssetPool field** `v2.0` `Deployed to Sandbox`
  - **Get a self-employment annual summary**
  - **Amend a self-employment annual summary**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-api/2.0)

#### self-assessment-bsas-api

:wrench: **Updated description and example capitalAllowanceSingleAssetPool field** `v3.0` `Deployed to Sandbox`
  - **Retrieve a Self Employment Business Source Adjustable Summary (BSAS)**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/3.0)

</details>

<details closed>
<summary>
<b>10 February 2022</b>

- self-assessment-bsas-api
</summary>

#### self-assessment-bsas-api

:book: **Endpoint with only documentation available in Sandbox** `v3.0` `Documentation only`
  - **List Business Source Adjustable Summaries**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/3.0)

</details>

<details closed>

<summary>
<b>8 February 2022</b>

- self-assessment-bsas-api
- individual-calculations-api
</summary>

#### self-assessment-bsas-api

:wrench: **Removed rentReceived field** `v3.0` `Deployed to Sandbox`
  - **Retrieve a UK Property Business Source Adjustable Summary**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/3.0)

#### individual-calculations-api

:wrench: **Response Updates** `Retrieve Self Assessment Tax Calculation Allowances, Deductions and Reliefs` `v2.0` `Deployed to Sandbox and Production`
  * The following updates were made to Retrieve Self Assessment Tax Calculation Allowances, Deductions and Reliefs response:
    * The 404 NO_ALLOWANCES_DEDUCTIONS_RELIEFS_EXIST error will no longer be returned
    * A 200 success response with empty details will now be returned in the event that no data exists for allowances, deductions and reliefs
    *  Gov-Test-Scenario NO_ALLOWANCES_DEDUCTIONS_RELIEFS_EXIST updated to return a success with a note added in the scenario section of the documentation.

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)
</details>

<details closed>

<summary>
<b>4 February 2022</b>

- self-assessment-bsas-api
</summary>

:wrench: **Updated HATEOAS links** `v3.0` `Deployed to Sandbox`
  - **Retrieve a Self-Employment Business Source Adjustable Summary**
  - **Retrieve a UK Property Business Source Adjustable Summary**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/3.0)
</details>

<details closed>

<summary>
<b>2 February 2022</b>

- property-business-api
</summary>

:wrench: **New error RULE_TYPE_OF_BUSINESS_INCORRECT and corresponding Gov-Test-Scenario** `v2.0` `Deployed to Sandbox`
  - **Create a Foreign Property Income & Expenses Period Summary [test only]**
  - **Create a UK Property Income & Expenses Period Summary [test only]**

The documentation for these new resources can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0)

</details>


<details closed>

<summary>
<b>28 January 2022</b>

- self-assessment-bsas-api
</summary>

#### self-assessment-bsas-api

:book: **Endpoints with only documentation available in Sandbox** `v3.0` `Documentation only`
  - **Retrieve a Self-Employment Business Source Adjustable Summary**
  - **Retrieve a UK Property Business Source Adjustable Summary**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/3.0)

</details>

<details closed>

<summary>
<b>21 January 2022</b>

- self-assessment-biss-api
</summary>

#### self-assessment-biss-api

:book: **Endpoints with only documentation available in Sandbox** `v2.0` `Documentation only`
  - **Retrieve a Business Income Source Summary**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-biss-api/2.0)

</details>

<details closed>

<summary>
<b>18 January 2022</b>

- individual-losses-api
</summary>

#### individual-losses-api

:book: **Endpoints with only documentation available in Sandbox** `v3.0` `Documentation only`
  - **Amend Loss Claims Order**
  - **Delete a Loss Claim**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-losses-api/3.0)

</details>

<details closed>

<summary>
<b>13 January 2022</b>

- individual-losses-api
</summary>

#### individual-losses-api

:wrench: **New Fields and Gov-Test-Scenarios Added**  
* The following mandatory fields have been added to List Brought Forward Losses response:
  * **businessId**
  * **typeOfLoss**
  * **lossAmount**
  * **taxYearBroughtForwardFrom**
  * **lastModified**

* The following Gov-Test-Scenarios have been added to List Brought Forward Losses:
  * **SELF_EMPLOYMENT**
  * **UK_PROPERTY**
  * **FOREIGN_PROPERTY**

:book: **Endpoint with only documentation available in Sandbox** `v3.0` `Documentation only`
  - **Delete a Brought Forward Loss**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-losses-api/3.0)

</details>

<details closed>

<summary>
<b>10 January 2022</b>

- individual-losses-api
</summary>

#### individual-losses-api

:book: **Endpoints with only documentation available in Sandbox** `v3.0` `Documentation only`
  - **List Loss Claims**
  - **Create Loss Claims**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-losses-api/3.0)

</details>

<details closed>

<summary>
<b>7 January 2022</b>

- individual-losses-api
</summary>

#### individual-losses-api

:book: **Endpoints with only documentation available in Sandbox** `v3.0` `Documentation only`
  - **Amend a Loss Claim Type**
  - **Retrieve a Loss Claim**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-losses-api/3.0)

</details>

<details closed>

<summary>
<b>4 January 2022</b>

- individual-losses-api
</summary>

#### individual-losses-api

:book: **Endpoints with only documentation available in Sandbox** `v3.0` `Documentation only`
  - **Create a Brought Forward Loss**
  - **Amend a Brought Forward Loss Amount**
  - **Retrieve a Brought Forward Loss**
  - **List Brought Forward Losses**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-losses-api/3.0)

</details>

<details closed>

<summary>
<b>17 December 2021</b>

- income-tax-mtd-end-to-end-service-guide
</summary>

#### income-tax-mtd-end-to-end-service-guide
**:wrench: Service Guide Content Updates** `Content Updates` `Deployed to Production`

The updates in the service guide include:
  * `Set up` heading replaced by `Sign up` with the menu tree updated to only have three sections; `Agent`, `Individual` and `Link software to HMRC`. 
  * Updated content in the `Minimum functionality standards` section with two other sections added; `Bridging software` and `Non-MTD products`
  * Updated content in `The Declaration` and `Declaration for Agents` sections of `Final Declaration (Crystallisation)`

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/guides/income-tax-mtd-end-to-end-service-guide/)

</details>

<details closed>

<summary>
<b>16 December 2021</b>

- property-business-api
</summary>

#### property-business-api
:wrench: Added consistency in the naming of the field `zeroEmissionsGoodsVehicleAllowance` to four `Property Annual Submission endpoints` `v2.0` `Deployed to Sandbox` `Documentation and Code Updates`:
 - Create and Amend a Foreign Property Annual Submission [test only]
 - Retrieve a Foreign Property Annual Submission [test only]
 - Create and Amend a UK Property Business Annual Submission [test only]
 - Retrieve a UK Property Business Annual Submission [test only]

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0)

</details>

<details closed>

<summary>
<b>15 December 2021</b>

- property-business-api
</summary>

#### property-business-api
:confetti_ball: **Endpoint available for testing in Sandbox** `v2.0` `Documentation + Testable in Sandbox`
  - **Retrieve a Foreign Property Annual Submission [test only]**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0)

</details>

<details closed>

<summary>
<b>14 December 2021</b>

- property-business-api
</summary>

#### property-business-api
:confetti_ball: **Endpoint available for testing in Sandbox** `v2.0` `Documentation + Testable in Sandbox`
  - **Create or Amend a Foreign Property Annual Submission [test only]**

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0)

</details>

<details closed>

<summary>
<b>13 December 2021</b>

- property-business-api
</summary>

#### property-business-api
:wrench: Documentation and validation updates for `Create and Amend a UK Property Business Annual Submission` `v2.0` `Deployed to Sandbox`:
 - New error `RULE_PROPERTY_INCOME_ALLOWANCE` added to prevent submissions where both `propertyIncomeAllowance` and `privateUseAdjustment` are supplied.
 - Maximum value for `propertyIncomeAllowance` updated to **1000.00** in code and documentation

The updates can be found in the documentation on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0)

</details>

<details closed>

<summary>
<b>9 December 2021</b>

- property-business-api
</summary>

#### property-business-api
:confetti_ball: **Endpoint available for testing in Sandbox** `v2.0` `Documentation + Testable in Sandbox`
  - **Retrieve a Foreign Property Income & Expenditure Period Summary [test only]**

The documentation for these new resources can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0)

</details>

<details closed>


<summary>
<b>8 December 2021</b>

- individuals-state-benefits-api
- property-business-api
</summary>

#### individuals-state-benefits-api
 - Added new description for List State Benefits

#### property-business-api
:confetti_ball: **Endpoint available for testing in Sandbox** `v2.0` `Documentation + Testable in Sandbox`
  - **List Property Income & Expenses Period Summaries [test only]**

The documentation for these new resources can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0)

</details>

<details closed>

<summary>
<b>6 December 2021</b>

- property-business-api
</summary>

:book: **Endpoint with only documentation available in Sandbox** `v2.0` `Documentation only`
  - **Create and Amend a Foreign Property Annual Submission [test only]**

:confetti_ball: **Endpoint available for testing in Sandbox** `v2.0` `Documentation + Testable in Sandbox`
  - **Create a Foreign Property Income & Expenses Period Summary [test only]**

The documentation for these new resources can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0)

</details>

<details closed>

 <summary>
 <b>3 December 2021</b>

 - property-business-api
 </summary>

:confetti_ball: **Endpoint available for testing in Sandbox** `v2.0` `Documentation + Testable in Sandbox`
  - **Amend a Foreign Property Income & Expenses Period Summary [test only]**

The documentation for these new resources can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0)

</details>

<details closed>

 <summary>
 <b>30 November 2021</b>

 - property-business-api
 - self-assessment-api
 - individual-losses-api
 - individual-calculations-api
 - self-assessment-bsas-api
 </summary>

#### property-business-api
- Changed ‘foreignTaxPaidOrDeducted’, ‘specialWithholdingTaxOrUkTaxPaid’ and ’residentialFinancialCost' field descriptions for Create, Amend & Retrieve a Foreign Property Income & Expenses Period Summary
- Changed ‘residentialFinancialCost’ field description for Create & Retrieve a UK Property Income & Expenses Period Summary

:book: **Endpoint with only documentation available in Sandbox** `v2.0` `Documentation only`

- **Create a Foreign Property Income & Expenditure Period Summary [test only]**

#### self-assessment-api
**⛔️ Deprecation of six endpoints** `Endpoint Deprecation` `v2.0` `No Longer Available in Sandbox and Production`
* The following endpoints have been deprecated and are no longer available in Sandbox and Production:
  * **Submit Self-Employment End-of-Period Statement** - replaced by the Submit End of Period Statement for a Business endpoint in the [individuals-business-eops-api](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-business-eops-api/1.0)
  * **Submit UK Property End-of-Period Statement** - replaced by the Submit End of Period Statement for a Business endpoint in the [individuals-business-eops-api](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-business-eops-api/1.0)
  * **Retrieve all UK property business obligations** - replaced by the Retrieve Income Tax (Self Assessment) Income and Expenditure Obligations endpoint in the [obligations-api](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/obligations-api/1.0)
  * **Retrieve End of Period Statement Obligations for a UK Property Business** - replaced by the Retrieve Income Tax (Self Assessment) End of Period Statement Obligations endpoint in the [obligations-api](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/obligations-api/1.0)
  * **Intent to Crystallise** - replaced by the Intent to Crystallise endpoint in the [individual-calculations-api](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)
  * **Crystallisation** - replaced by the Crystallisation endpoint in the [individual-calculations-api](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)
* The above endpoints now return 410 Gone.

#### individual-losses-api, individual-calculations-api and self-assessment-bsas-api
**⛔️ Retirement of API versions** `API version retirement` `v1.0` `No Longer Available in Sandbox and Production`
* The following API versions have been retired and are no longer available in Sandbox and Production:

  #### individual-losses-api
   * **Individual Losses API V1.0**

  #### individual-calculations-api
   * **Individual Calculations API V1.0**

  #### self-assessment-bsas-api
   * **Business Source Adjustable Summary V1.0**

</details>

<details closed>

 <summary>
 <b>25 November 2021</b>

 - property-business-api
 </summary>

:confetti_ball: **Endpoints available for testing in Sandbox** `v2.0` `Documentation + Testable in Sandbox`
  - **Create a UK Property Income & Expenses Period Summary [test only]**
  - **Amend a UK Property Income & Expenses Period Summary [test only]**

:book: **Endpoint with only documentation available in Sandbox** `v2.0` `Documentation only`
  - **Amend a Foreign Property Income & Expenses Period Summary [test only]**

The documentation for these new resources can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0)

</details>

<details closed>

 <summary>
 <b>24 November 2021</b>

 - property-business-api
 </summary>

:confetti_ball: **Endpoints available for testing in Sandbox** `v2.0` `Documentation + Testable in Sandbox`
  - **Create and Amend a UK Property Business Annual Submission [test only]**

:confetti_ball: **Endpoints available for testing in Sandbox** `v2.0` `Documentation + Testable in Sandbox`
  - **Retrieve a UK Property Income & Expenses Period Summary [test only]**

:book: Updated endpoint and field descriptions for Create a UK Property Income & Expenses Period Summary

The documentation for these new resources can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0)

</details>

<details closed>

 <summary>
 <b>15 November 2021</b>

 - individuals-income-received-api
 - individuals-disclosures-api
 - individual-calculations-api
 - individuals-state-benefits-api
 - individuals-charges-api
 </summary>

🎉 **Release 6 `Now Live`**

 #### individuals-income-received-api
 -  New Endpoints for `Capital Gains Tax`
 -  New Endpoints for `Foreign Income`
 -  New Endpoints for `Non-PAYE Income`
 - :wrench: Non-user impact technical alignments implemented

#### individuals-disclosures-api
 -  New Endpoints for `Marriage Allowance`

#### individual-calculations-api
 - New Fields `totalTaxDeductedBeforeCodingOut` & `saUnderpaymentsCodedOut` added to Retrieve self assessment tax calculation end of year estimate
 - New Field `tipsIncome` added to Retrieve Self Assessment Tax Calculation Taxable Income
 - New Field `topSlicingReliefs.amount` added to Retrieve self assessment tax calculation allowances, deductions and reliefs
 - :wrench: Non-user impact technical alignments implemented

#### individuals-state-benefits-api
 - :wrench: Non-user impact technical alignments implemented

#### individuals-charges-api
 - :wrench: Non-user impact technical alignments implemented

</details>

<details closed>

 <summary>
 <b>10 November 2021</b>

 - individuals-income-received-api
 - property-business-api
 </summary>

 #### individuals-income-received-api
:wrench: Enhanced validation for `Create and Amend 'Report and Pay Capital Gains Tax on Property' Overrides (PPD)` `v1.0` `Deployed to Sandbox`:

 - `RULE_DUPLICATED_PPD_SUBMISSION_ID` now includes details of duplicated `ppdSubmissionId`s along with their paths. 

#### property-business-api
🎉 **New API Version - `v2.0` `Now Available in Sandbox`**

:confetti_ball: **Endpoints available for testing in Sandbox** `v2.0` `Documentation + Testable in Sandbox`
  - **Retrieve a UK property Business Annual Submission [test only]**
  - **Delete a Property Annual Submission [test only]**  

:book: **Endpoint with only documentation available in Sandbox** `v2.0` `Documentation only`
  - **Create a UK Property Income & Expenses Period Summary [test only]**

The documentation for these new resources can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0)

</details>

<details closed>
<summary>
<b>2 November 2021</b>

- property-business-api

</summary>

#### property-business-api `v2`

🔧 Retrieve a UK property business annual submission code added, not yet available to hit in Sandbox

📖 Retrieve a UK property business annual submission documentation added to [Developer Hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/property-business-api/2.0#Retrieve%20a%20UK%20property%20business%20annual%20submission%20[test%20only])

</details>

<details closed>
<summary>
<b>28 October 2021</b>

- individuals-income-received-api

</summary>

#### individuals-income-received-api
:wrench: 404 error removed from `Create and Amend Foreign Income` Documentation

</details>

<details closed>
<summary>
<b>27 October 2021</b>

- property-business-api

</summary>

#### property-business-api
📦  New field `structureAndBuildingAllowance` added to `Retrieve Foreign Property Annual Submission` response body and `Create or Amend a Foreign Property Annual Summary` request body

</details>

<details closed>
<summary>
<b>22 October 2021</b>

- vat-api

</summary>

#### vat-api
📦  Change to logging levels

</details>

<details closed>

<summary>
<b>21 October 2021</b>

- individuals-income-received-api
</summary>

#### Create and Amend 'Report and Pay Capital Gains Tax on Property' Overrides

:wrench: Added 2 additional validation errors to the request body.

</details>

<details closed>

<summary>
<b>12 October 2021</b>

- mtd-itsa-vendors-roadmap
</summary>

#### mtd-itsa-vendors-roadmap

:wrench: Updated `ITSA Future Deliverables - Date due: End of April 2022` section of roadmap.

</details>

<details closed>

<summary>
<b>07 October 2021</b>

- business-details-api
- individual-losses-api
- obligations-api
- self-assessment-bsas-api
- individuals-reliefs-api

</summary>

#### business-details-api

📦 `businessId` within response body canned data updated to include more consistent data and match against the `typeOfBusiness` in the following endpoints:

- List All Businesses
- Retrieve business details

#### individual-losses-api

📦 `businessId` within response body canned data updated to include more consistent data and match against the `typeOfBusiness` in the following endpoints:

- Retrieve a Brought Forward Loss
- Retrieve a Loss Claim

#### obligations-api

📦 `businessId` within response body canned data updated to include more consistent data and match against the `typeOfBusiness` in the following endpoints:

- Retrieve Income Tax Income and Expenditure Obligations
- Retrieve Income Tax End of Period Statement Obligations

#### self-assessment-bsas-api

📦 `businessId` within response body canned data updated to include more consistent data and match against the `typeOfBusiness` in the following endpoints:

- List Business Source Adjustable Summaries
- Retrieve a Self-Employment Business Source Adjustable Summary
- Retrieve a Self-Employment Business' Summary Adjustments
- Retrieve a UK Property Business Source Adjustable Summary
- Retrieve a UK Property Business' Summary Adjustments
- Retrieve a Foreign Property Business Source Adjustable Summary
- Retrieve a Foreign Property Business' Summary Adjustments

#### individuals-reliefs-api

📦 Remapped RULE_SUBMISSION_FAILED error and added INVALID_CORRELATIONID error in the following endpoints:

- Amend Other Reliefs

</details>

***

<details closed>

<summary>
<b>05 October 2021</b>

- individual-calculations-api
</summary>

#### individual-calculations-api

📦 Retrieve Self Assessment Tax Calculation Metadata now returns a `taxYear` of `2018-19` within the response body.

</details>

***

<details closed>

<summary>
<b>04 October 2021</b>

- individuals-income-received-api
- individuals-state-benefits-api
- individuals-charges-api
- self-assessment-api
</summary>

#### individuals-income-received-api

📦 Update to integration tests

#### individuals-state-benefits-api

📦 Update to integration tests

#### individuals-charges-api

📦 Update to integration tests

#### self-assessment-api
:wrench: **Fix to Sandbox**
* `Amend a self-employment periodic update` endpoint now returns 404 (and not 500) when called for an unknown `selfEmploymentId`
* `Get a self-employment periodic update` endpoint now returns 404 (and not 500) when called for an unknown `selfEmploymentId`

The documentation for this service can be found on the [developer hub](https://developer.qa.tax.service.gov.uk/api-documentation/docs/api/service/self-assessment-api/2.0)

</details>

***
<details closed>

<summary>
<b>29 September 2021</b>

- individuals-income-received-api
</summary>

#### individuals-income-received-api

:wrench: Internal auditing change for `v1.0` `Deployed to Sandbox`

</details>


***
<details closed>

<summary>
<b>14 September 2021</b>

- individuals-income-received-api
</summary>

#### individuals-income-received-api

:wrench: The rules for field `disposals.completionDate` have been relaxed for previous tax years. See endpoint description and field description for details. `v1.0` `Deployed to Sandbox`
- Create and Amend CGT Residential Property Disposals (Non-PPD)


</details>


***
<details closed>

<summary>
<b>7 September 2021</b>

- individuals-income-received-api
- individuals-state-benefits-api
</summary>

#### individuals-income-received-api

:wrench: The field `singlePropertyDisposals.acquisitionDate` is now optional for the endpoints: `v1.0` `Deployed to Sandbox`<br>
- Create and Amend 'Report and Pay Capital Gains Tax on residential property' Overrides (PPD)
- Retrieve All CGT Residential Property Disposals and Overrides (PPD and Non-PPD)

#### individuals-state-benefits-api

:wrench: A couple of changes have been made to the following endpoint `v1.0` `Deployed to Sandbox`

**Create State Benefit**
* New error **RULE_BENEFIT_TYPE_EXISTS** added
* New Gov-Test-Scenario value **BENEFIT_TYPE_EXISTS** added

The documentation for these changes can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-state-benefits-api/1.0)

</details>

***
<details closed>

<summary>
<b>6 September 2021</b>

- individual-calculations-api
</summary>

#### individual-calculations-api

:wrench: A number of changes have been made to the following endpoints `v2.0` `Deployed to Sandbox & Production`

**Declare Crystallisation**
* INVALID_INCOME_SOURCES, INCOME_SUBMISSIONS_NOT_EXIST, and BUSINESS_VALIDATION error codes added

The documentation for these changes can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)

</details>

***
<details closed>

<summary>
<b>2 September 2021</b>

- individuals-charges-api
- individual-calculations-api
</summary>

#### individuals-charges-api

:wrench: Release 6 Pensions alignments to IF specifications

**Create and Amend pension charges**
* Changed the **MATCHING_RESOURCE_NOT_FOUND** to **FORMAT_NINO** error

The documentation for these changes can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-charges-api/1.0)


#### individual-calculations-api

:wrench: A number of changes have been made to the following endpoints `v2.0` `Deployed to Sandbox & Production`

**Retrieve Self Assessment Tax Calculation Taxable Income**
* The returned **detail.savingsAndGains.totalOfAllGains** is now optional

The documentation for these changes can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)

</details>

***
<details closed>
<summary>
<b>28 August 2021</b>

- individuals-income-received-api
</summary>

:wrench: A number of changes have been made to the following endpoints `v1.0` `Deployed to Sandbox`

**Retrieve an Employment and its Financial Details**
* The returned **employment.pay.taxablePayToDate** is now optional
* The returned **employment.pay.totalTaxToDate** is now optional

**Amend a Custom Employment**
* New error **RULE_UPDATE_FORBIDDEN** added
* New Gov-Test-Scenario value **HMRC_HELD** added

**Create and amend Employment Financial Details**
* **RULE_INCORRECT_OR_EMPTY_BODY_SUBMITTED** error returned if 
  * **employment.deductions.studentLoans** is included but empty
  * **employment.deductions** is included but empty
  * **employment.benefitsInKind** is included but empty

**Retrieve an Employment**
* The returned **startDate** is now optional

**All endpoints where used**
* Regex for employmentId loosened
* Regex for payrollId loosened

The documentation for these changes can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-income-received-api/1.0)

</details>

***

<details closed>
<summary>
<b> 24 August 2021</b>

- self-assessment-accounts-api

</summary>

#### self-assessment-accounts-api
:wrench: **submittedOn Field Format Updated**

*The following fields have had a format update in the Retrieve Coding Out endpoint:

  * **taxCodeComponents.selfAssessmentUnderpayment[].submittedOn**
  * **taxCodeComponents.payeUnderpayment[].submittedOn**
  * **taxCodeComponents.debt[].submittedOn**
  * **taxCodeComponents.inYearAdjustment.submittedOn**
  * **unmatchedCustomerSubmissions.selfAssessmentUnderpayment[].submittedOn**
  * **unmatchedCustomerSubmissions.payeUnderpayment[].submittedOn**
  * **unmatchedCustomerSubmissions.debt[].submittedOn**
  * **unmatchedCustomerSubmissions.inYearAdjustment.submittedOn**

The documentation for these changes can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-accounts-api/1.0)

</details>

***

<details closed>
<summary>
<b> 19 August 2021</b>

- self-assessment-api

</summary>

#### self-assessment-api
:wrench: **Cleaning up redundant code and routes**
* The following changes has made to clean up SA-API-LEGACY:

  * **Removed FOA (File-Only-Agents) authentication logic**
  * **Removed unused endpoints/routes**
  * **Removed redundant feature switch logic**

:wrench: **Fix to Sandbox**
* `List all self-employment update periods` endpoint now returns only those periods for the specified `selfEmploymentId`

The documentation for this service can be found on the [developer hub](https://developer.qa.tax.service.gov.uk/api-documentation/docs/api/service/self-assessment-api/2.0)
</details>

***

<details closed>
<summary>
<b> 17 August 2021</b>

- self-assessment-accounts-api

</summary>

#### self-assessment-accounts-api
:wrench: **Id Field Updated Added** `v2.0` `Deployed to Sandbox`
* The following mandatory fields have been updated to optional in the Retrieve Coding Out Underpayments And debt Amounts Response:

  * **taxCodeComponents.selfAssessmentUnderpayment[].id**
  * **taxCodeComponents.payeUnderpayment[].id**
  * **taxCodeComponents.debt[].id**
  * **taxCodeComponents.inYearAdjustment.id**

  * **unmatchedCustomerSubmissions.selfAssessmentUnderpayment[].id**
  * **unmatchedCustomerSubmissions.payeUnderpayment[].id**
  * **unmatchedCustomerSubmissions.debt[].id**
  * **unmatchedCustomerSubmissions.inYearAdjustment.id**

The documentation for these changes can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-accounts-api/1.0)

</details>

***

<details closed>
<summary>
<b> 16 August 2021</b>

- individual-calculations-api


</summary>

#### individual-calculations-api
:wrench: **New Object and Fields Added** `v2.0` `Deployed to Sandbox`
* The following optional object has been added to Retrieve Self Assessment tax calculation income tax NICs calculated response:
  * **calculation.marriageAllowanceTransferredIn**
* The following optional fields have been added to Retrieve Self Assessment tax calculation income tax NICs calculated response:
  * **detail.marriageAllowanceTransferredIn.amount**
  * **detail.marriageAllowanceTransferredIn.rate**

The documentation for these changes can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)

</details>

***

<details closed>
<summary>
<b> 12 August 2021</b>

- individuals-disclosures-api
- individual-calculations-api

</summary>

#### individuals-disclosures-api
🎉 **New Endpoint Added** `Create Marriage Allowance` `v1.0` `Now Available in Sandbox`
* The following endpoint has been added and is now available to use in Sandbox:
  * **Create Marriage Allowance**  
The documentation for these new resources can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-disclosures-api/1.0)

#### individual-calculations-api
:wrench: **New Object and Fields Added** `v2.0` `Deployed to Sandbox`
* The following optional object has been added to Retrieve Self Assessment Tax Calculation Allowances, Deductions and Reliefs response:
  * **details.allowancesAndDeductions.marriageAllowanceTransferOut**

* The following mandatory fields have been added to Retrieve Self Assessment Tax Calculation Allowances, Deductions and Reliefs response:
  * **details.allowancesAndDeductions.marriageAllowanceTransferOut.personalAllowanceBeforeTransferOut**
  * **details.allowancesAndDeductions.marriageAllowanceTransferOut.transferredOutAmount**

The documentation for these changes can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)

</details>

 ***

<details closed>
<summary>
<b>11 August 2021</b>

- individual-calculations-api

</summary>

#### individual-calculations-api
:wrench: **New Fields Added** `v2.0` `Deployed to Sandbox`
* The following optional fields have been added to Retrieve Self Assessment Tax Calculation Income Tax and Nics response:
  * **summary.capitalGainsTax.totalCapitalGainsIncome**
  * **summary.capitalGainsTax.annualExemptionAmount**
  * **summary.capitalGainsTax.totalTaxableGains**
  * **summary.capitalGainsTax.capitalGainsTaxAmount**
  * **summary.capitalGainsTax.adjustments**
  * **summary.capitalGainsTax.adjustedCapitalGainsTax**
  * **summary.capitalGainsTax.foreignTaxCreditRelief**
  * **summary.capitalGainsTax.capitalGainsTaxAfterFTCR**
  * **summary.capitalGainsTax.taxOnGainsAlreadyPaid**
  * **summary.capitalGainsTax.capitalGainsTaxDue**
  * **summary.capitalGainsTax.capitalGainsOverpaid**

  * **details.capitalGainsTax.businessAssetsDisposalsAndInvestorsRel.gainsIncome**
  * **details.capitalGainsTax.businessAssetsDisposalsAndInvestorsRel.lossesBroughtForward**
  * **details.capitalGainsTax.businessAssetsDisposalsAndInvestorsRel.lossesArisingThisYear**
  * **details.capitalGainsTax.businessAssetsDisposalsAndInvestorsRel.gainsAfterLosses**
  * **details.capitalGainsTax.businessAssetsDisposalsAndInvestorsRel.annualExemptionAmount**
  * **details.capitalGainsTax.businessAssetsDisposalsAndInvestorsRel.taxableGains**
  * **details.capitalGainsTax.businessAssetsDisposalsAndInvestorsRel.rate**
  * **details.capitalGainsTax.businessAssetsDisposalsAndInvestorsRel.taxAmount**

  * **details.capitalGainsTax.residentialPropertyAndCarriedInterest.gainsIncome**
  * **details.capitalGainsTax.residentialPropertyAndCarriedInterest.lossesBroughtForward**
  * **details.capitalGainsTax.residentialPropertyAndCarriedInterest.lossesArisingThisYear**
  * **details.capitalGainsTax.residentialPropertyAndCarriedInterest.gainsAfterLosses**
  * **details.capitalGainsTax.residentialPropertyAndCarriedInterest.annualExemptionAmount**
  * **details.capitalGainsTax.residentialPropertyAndCarriedInterest.taxableGains**
  * **details.capitalGainsTax.residentialPropertyAndCarriedInterest.cgtTaxBands.name**
  * **details.capitalGainsTax.residentialPropertyAndCarriedInterest.cgtTaxBands.rate**
  * **details.capitalGainsTax.residentialPropertyAndCarriedInterest.cgtTaxBands.income**
  * **details.capitalGainsTax.residentialPropertyAndCarriedInterest.cgtTaxBands.taxAmount**
  * **details.capitalGainsTax.residentialPropertyAndCarriedInterest.cgtTaxBands.name**
  * **details.capitalGainsTax.residentialPropertyAndCarriedInterest.totalTaxBands**

  * **details.capitalGainsTax.otherGains.gainsIncome**
  * **details.capitalGainsTax.otherGains.lossesBroughtForward**
  * **details.capitalGainsTax.otherGains.lossesArisingThisYear**
  * **details.capitalGainsTax.otherGains.gainsAfterLosses**
  * **details.capitalGainsTax.otherGains.attributedGains**
  * **details.capitalGainsTax.otherGains.netGains**
  * **details.capitalGainsTax.otherGains.annualExemptionAmount**
  * **details.capitalGainsTax.otherGains.taxableGains**
  * **details.capitalGainsTax.otherGains.cgtTaxBands.name**
  * **details.capitalGainsTax.otherGains.cgtTaxBands.rate**
  * **details.capitalGainsTax.otherGains.cgtTaxBands.income**
  * **details.capitalGainsTax.otherGains.cgtTaxBands.taxAmount**
  * **details.capitalGainsTax.otherGains.totalTaxAmount**

The documentation for these changes can be found on the [developer hub](https://developer.staging.tax.service.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)

</details>

***

<details closed>

<summary>
<b>10 August 2021</b>

- self-assessment-accounts-api

</summary>

#### self-assessment-accounts-api
:wrench: **New Fields Added** `v1.0` `Deployed to Sandbox`
* The following optional fields have been added to List self assessment transactions response:
  * **transactions.accruingInterestAmount**
  * **transactions.interestRate**
  * **transactions.interestFromDate**
  * **transactions.interestEndDate**
  * **transactions.latePaymentInterestAmount**
  * **transactions.interestOutstandingAmount**

The documentation for these changes can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-accounts-api/1.0)

</details>

***

<details closed>
<summary>
<b>5 August 2021</b>

- individual-calculations-api

</summary>

#### individual-calculations-api
:wrench: **New Field Added** `v2.0` `Deployed to Sandbox`
* The following optional field has been added to Retrieve Self Assessment Tax Calculation Allowances, Deductions and Reliefs response:
  * **detail.reliefs.topSlicingRelief**

The documentation for this change can be found on the [developer hub](https://developer.staging.tax.service.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)

</details>

***

<details closed>
<summary>
<b>4 August 2021</b>

- individual-calculations-api

</summary>

#### individual-calculations-api
:wrench: **New Fields Added** `v2.0` `Deployed to Sandbox`
* The following optional fields have been added to Retrieve Self Assessment Tax Calculation End Of Year Estimate response:
  * **summary.cgtAmount**
  * **summary.incomeTaxNicAndCgtAmount**
* The following optional field has been added to Retrieve Self Assessment Tax Calculation Allowances, Deductions and Reliefs response:
  * **detail.cgtLossSetAgainstInYearGeneralIncome**

The documentation for these changes can be found on the [developer hub](https://developer.staging.tax.service.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)

</details>

***

<details closed>
<summary>
<b>2 August 2021</b>

- self-assessment-api
- individuals-income-received-api

</summary>

#### self-assessment-api
📖 Documentation updated for `id` response field, for following endpoints. There is no change in behaviour. `v2.0` [Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-api/2.0)
* List all self-employment update periods
* List all non-FHL UK property update periods
* List all FHL UK property update periods

#### individuals-income-received-api
🎉 **New Endpoints Added** `Non-PAYE` `v1.0` `Now Available in Sandbox`
* The following endpoints have been added and are now available to use in Sandbox:
  * **Delete non-PAYE employment income [test-only]**
  * **Create and Amend non-PAYE employment income [test-only]**  
The documentation for these new resources can be found on the [developer hub](https://developer.staging.tax.service.gov.uk/api-documentation/docs/api/service/individuals-income-received-api/1.0)

</details>

***

<details closed>
<summary>
<b>30 July 2021</b>

- individuals-income-received-api

</summary>

#### individuals-income-received-api
🎉 **New Endpoint Added** `Non-PAYE` `v1.0` `Now Available in Sandbox`
* The following endpoint has been added and is now available to use in Sandbox:
  * **Retrieve Non-PAYE employment income [test only]**
The documentation for these new resources can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-income-received-api/1.0)
</details>

***

<details closed>
<summary>
<b>29 July 2021</b>

- self-assessment-bsas-api

</summary>

#### self-assessment-bsas-api
📦 Upgraded API to Play! Framework version 2.8
</details>

***
<details closed>
<summary>
<b>28 July 2021</b>

- individuals-income-received-api

</summary>

#### individuals-income-received-api
🎉 **New Endpoint Added** `CGT` `v1.0` `Now Available in Sandbox`
* The following endpoint has been added and is now available to use in Sandbox:
  * **Create and Amend CGT Residential Property Disposals (non-PPD) [test only]**
The documentation for these new resources can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-income-received-api/1.0)
</details>

***
<details closed>
<summary>
<b>28 July 2021</b>

- mtd-self-employment

</summary>

#### mtd-self-employment
📦 Upgraded API to Play! Framework version 2.8
</details>

***
<details closed>
<summary>
<b>23 July 2021</b>

- vat-api

</summary>

#### vat-api
📦 Upgraded API to Play! Framework version 2.8
</details>

***
<details closed>
<summary>
<b>23 July 2021</b>

- individuals-income-received-api

</summary>

#### individuals-income-received-api
🎉 **New Endpoint Added** `CGT` `v1.0` `Now Available in Sandbox`
* The following endpoint has been added and is now available to use in Sandbox:
  * **Delete CGT Residential Property Disposals (non-PPD) [test only]**
The documentation for these new resources can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-income-received-api/1.0)
</details>

***
<details closed>
<summary>
<b>22 July 2021</b>

- vat-service-guide
- income-tax-mtd-end-to-end-service-guide
- individuals-income-received-api

</summary>

#### vat-service-guide
📦 Upgraded API to Play! Framework version 2.8
#### income-tax-mtd-end-to-end-service-guide
📦 Upgraded API to Play! Framework version 2.8
#### individuals-income-received-api
🎉 **New Endpoint Added** `CGT` `v1.0` `Now Available in Sandbox`
* The following endpoint has been added and is now available to use in Sandbox:
  * **Retrieve all CGT Residential Property Disposal Submissions (non-PPD and PPD) [test only]**

The documentation for these new resources can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-income-received-api/1.0)
</details>

***

<details closed>
<summary>
<b>21 July 2021</b>

- individual-calculations-api

</summary>

#### individual-calculations-api
:wrench: **New Fields Added** `v2.0` `Deployed to Sandbox`
* The following fields have been added to Retrieve Self Assessment Tax Calculation End Of Year Estimate:
  * **summary.totalTaxDeductedBeforeCodingOut**
  * **summary.saUnderpaymentsCodedOut**

* The following fields have been added to Retrieve Self Assessment Tax Calculation Income Tax and NICs Calculated:
  * **summary.incomeTax.payeUnderpaymentsCodedOut**
  * **summary.totalTaxDeductedBeforeCodingOut**
  * **summary.saUnderpaymentsCodedOut**

* The following field has been added to Retrieve Self Assessment Tax Calculation Taxable Income:
  * **detail.payPensionsProfit.tipsIncome**

The documentation for these new fields can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)
</details>

***

<details closed>
<summary>
<b>20 July 2021</b>

- individuals-income-received-api

</summary>

#### individuals-income-received-api
🎉 **New Endpoints Added** `CGT` `v1.0` `Now Available in Sandbox`
* The following endpoints have been added and are now available to use in Sandbox:
  * **Create and Amend 'Report and Pay Capital Gains Tax on Property' Overrides [test only]**
  * **Delete 'Report and Pay Capital Gains Tax on residential property' Overrides [test only]**
  * **Retrieve Other Capital Gains and Disposals [test only]**
  * **Create and Amend Other Capital Gains and Disposals [test only]**
  * **Delete Other Capital Gains and Disposals [test only]**

The documentation for these new resources can be found on the [developer hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-income-received-api/1.0)
</details>

***

<details closed>

<summary>
<b>8 July 2021</b>

- self-assessment-api

</summary>

#### self-assessment-api
**⛔️ Deprecation of endpoint** `Endpoint Deprecation` `v2.0` `No Longer Available in Sandbox and Production`
* The following endpoints have been deprecated and are no longer available in Sandbox and Production:
  * **Retrieve crystallisation obligations** - replaced by the [obligations-api](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/obligations-api/1.0)
</details>

***

<details closed>
<summary>
<b>6 July 2021</b>

- self-assessment-api

</summary>

#### self-assessment-api
**⛔️ Deprecation of four endpoints** `Endpoint Deprecation` `v2.0` `No Longer Available in Sandbox and Production`
* The following endpoints have been deprecated and are no longer available in Sandbox and Production:
  * **List all self-employment businesses** - replaced by the [business-details-api](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/business-details-api/1.0)
  * **Get a self-employment business** - replaced by the [business-details-api](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/business-details-api/1.0)
  * **Retrieve self-employment business obligations** - replaced by the [obligations-api](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/obligations-api/1.0)
  * **Retrieve End of Period Statement Obligations for a Self-Employment Business** - replaced by the [obligations-api](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/obligations-api/1.0)
* The above endpoints now return 410 Gone.

</details>

<hr />

<details closed>
<summary>
<b>2 July 2021</b>

- self-assessment-biss-api

</summary>

#### self-assessment-biss-api
📦 Upgraded API to Play! Framework version 2.8

</details>

<hr />

<details closed>
<summary>
<b>29 June 2021</b>

- mtd-savings-accounts
- mtd-crystallisation

</summary>

#### mtd-savings-accounts
📦 Upgraded API to Play! Framework version 2.8


#### mtd-crystallisation
📦 Upgraded API to Play! Framework version 2.8

</details>

<hr />

<details closed>
<summary>
<b>28 June 2021</b>

- mtd-charitable-giving
- mtd-property
- obligations-api
- mtd-dividends-income

</summary>

#### mtd-charitable-giving
📦 Upgraded API to Play! Framework version 2.8
#### mtd-property
📦 Upgraded API to Play! Framework version 2.8
#### obligations-api
📦 Upgraded API to Play! Framework version 2.8
#### mtd-dividends-income
📦 Upgraded API to Play! Framework version 2.8

</details>

<hr />

<details closed>
<summary>
<b>23 June 2021</b>

- self-assessment-api
- self-assessment-api-legacy
</summary>

#### self-assessment-api `v2.0`
📦 Upgraded API to Play! Framework version 2.8
#### self-assessment-api-legacy `v2.0`
📦 Upgraded API to Play! Framework version 2.8
</details>

<hr />

<details closed>
<summary>
<b>21 June 2021</b>

- self-assessment-api
- individual-calculations-api
- individual-losses-api
- self-assessment-bsas-api
- business-details-api
- obligations-api
- self-employment-business-api
- individuals-business-eops-api
</summary>

#### self-assessment-api `v2.0`
📖 Added new text to the selfEmploymentId field description to account for the change from selfEmploymentId to businessId
#### individual-calculations-api `v1.0 and v2.0`
📖 Added new text to the selfEmploymentId field description to account for the change from selfEmploymentId to businessId
#### individual-losses-api `v2.0`
📖 Removed duplication of Regex in businessId field description
#### self-assessment-bsas-api `v2.0`
📖 Adjusted formatting for Regex in businessId field descriptions
#### business-details-api `v1.0`
📖 Added new text to the businessId field description to account for the change from selfEmploymentId to businessId
#### obligations-api `v1.0`
📖 Adjusted formatting for Regex in businessId query parameter description. Added Regex to businessId response field description
#### self-employment-business-api `v1.0`
📖 Adjusted formatting for the businessId field description
#### individuals-business-eops-api `v1.0`
📖 Adjusted formatting for Regex in the businessId request field
</details>

<hr />

[Archive of changelog updates prior to 16th June 2021](https://github.com/hmrc/income-tax-mtd-changelog/wiki/Archive-of-changelog-updates-prior-to-16th-June-2021)
***
