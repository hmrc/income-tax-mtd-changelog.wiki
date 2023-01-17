# Income Tax (Making Tax Digital) Changelog

***

## 17th January 2023

The changelog is now being maintained at [this page](https://github.com/hmrc/income-tax-mtd-changelog), where all future updates will appear.

This wiki page will be kept here for reference.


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

## 10th January 2023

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