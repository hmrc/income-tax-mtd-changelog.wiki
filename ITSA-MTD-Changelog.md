## Archive of changelog updates prior to 16th June 2021:

<details closed>
<summary>individuals-charges-api</summary>

### 07th June 2021

:book: Documentation available in Sandbox for endpoints: v1.0 Documentation

    Create and Amend Pension Charges
    Delete Pension Charges
    Retrieve Pension Charges

Dependencies Updated (PLAY 28, SBT 1.5.0) 🛠️
</details>

<details closed>
<summary>cis-deductions-api</summary>

## 7th June 2021

🔧 Dependency updates & Play 28 migration - No functional changes.

## 3rd June 2021
**Testing changes**:

New error scenario added `DATE_RANGE_OUT_OF_DATE` - [v1.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/1.0)<br>

Behaviour of API responses in Sandbox changed from stateful to stateless.
</details>

<details closed>
<summary>individuals-expenses-api</summary>

## 7th June 2021

🔧 Dependency updates & Play 28 migration - No functional changes.
</details>

<details closed>
<summary>individuals-business-eops-api</summary>

## 7th June 2021

🔧 Dependency updates & Play 28 migration - No functional changes.
</details>

<details closed>
<summary>property-business-api</summary>

## 7th June 2021

:book: Documentation available in Sandbox for endpoints: v1.0 Documentation

    Create or Amend a Foreign Property Annual Summary
    Delete a Foreign Property Annual Summary
    Retrieve a Foreign Property Annual Submission
    Amend a Foreign Property Income & Expenditure Period Summary
    Create a Foreign Property Income & Expenditure Period Summary
    List Foreign Property Income & Expenses Period Summaries
    Retrieve a Foreign Property Income & Expenditure Period Summary

🔧 Dependency updates & Play 28 migration - No functional changes.

</details>

<details closed>
<summary>other-deductions-api</summary>

### 07th June 2021

:book: Documentation available in Sandbox for endpoints: v1.0 Documentation

   Create and Amend deductions
   Delete deductions
   Retrieve deductions

Dependencies Updated (PLAY 28, SBT 1.5.0) 🛠️
</details>

<details closed>
<summary>individuals-reliefs-api</summary>

### 07th June 2021

:book: Documentation available in Sandbox for endpoints: v1.0 Documentation

    Create and Amend Foreign Reliefs
    Delete Foreign Reliefs
    Retrieve Foreign Reliefs

    Create and Amend Relief Investments
    Delete Relief Investments
    Retrieve Relief Investments

    Create and Amend Other Reliefs
    Delete Other Reliefs
    Retrieve Other Reliefs

    Create and Amend Pensions Reliefs
    Delete Pensions Reliefs
    Retrieve Pensions Reliefs

Dependencies Updated (PLAY 28, SBT 1.5.2) 🛠️ 
</details>

<details closed>
<summary>business-details-api</summary>

## 28th May 2021
🔧 Dependency updates & Play 28 migration - No functional changes.

## 19th April 2021
🎉 **v1.0 endpoints released into Production** - [v1.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/business-details-api/1.0)
<br>Includes support for self-employment, UK property and foreign property

## 1 April 2021
**🔧 Sandbox test data added for Foreign Property** `v1.0` `Available in Sandbox`
  * List All Businesses
  * Retrieve Business Details
</details>

<details closed>
<summary>individuals-income-received-api</summary>

## 11th June 2021

Dependencies Updated (PLAY 28, SBT 1.5.2) 🛠️ - No Functional Changes


## 14th May 2021
:wrench: **Update to endpoints with `employerName` field, improving the regex validation** `v1.0`
* Add a Custom Employment
* Amend a Custom Employment
* List Employments
* Retrieve an Employment
* Retrieve an Employment and its Financial Details
```
^[0-9a-zA-Z{À-˿’}\\- _&`():.'^]{1,74}$
```
* Create and Amend Other Employment Income
* Retrieve Other Employment Income
```
^[0-9a-zA-Z{À-˿’}\\- _&`():.'^]{1,105}$
```


## 19th April 2021
🎉 Endpoints released into Production `v1.0` [Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individuals-income-received-api/1.0)

### Employments resources
*  List Employments
*  Add a Custom Employment
*  Retrieve an Employment
*  Amend a Custom Employment
*  Delete a Custom Employment
*  Ignore an Employment
*  Unignore an Employment
*  Retrieve an Employment and its Financial Details
*  Create and amend Employment Financial Details
*  Delete Employment Financial Details

### Income resources
(Retrieve, Create and Amend, Delete)
*  Other Employment Income
*  Dividends Income
*  Insurance Policies Income
*  Pensions Income
*  Other Income
*  Savings Income
</details>

<details closed>
<summary>individuals-state-benefits-api</summary>

## 7th June 2021
🔧 Dependency updates & Play 28 migration - No functional changes.

## 13th October 2020
**Endpoints released to Sandbox** `v1.0` `Testable in Sandbox`
* List State Benefits
* Create State Benefit
* Amend State Benefit
* Delete State Benefit
* Create and Amend State Benefit Amounts
* Delete State Benefit Amounts
* Ignore State Benefit

</details>

<details closed>
<summary>self-assessment-accounts-api</summary>

## 16th June 2021
**:wrench: Modified Coding Out Underpayment Endpoints** `v1.0` `Testable in Sandbox`
 * New data item added **id**
 * Data now structured into arrays and objects
 * New arrays **payUnderpayment**, **selfAssessmentUnderpayment** & **debt** added
 * New objects **taxCodeComponents** & **inYearAdjustment** added
 * New object **unmatchedCustomerSubmissions** added (Create or Amend Coding Out only)
 * Affected Endpoints:
   * Retrieve Coded Out underpayments and debt amounts
   * Create or Amend Coded Out underpayment and debt amounts

# June 2021
Dependencies Updated (PLAY 28, SBT 1.5.0) 🛠️

# May 2021
**🎉 Accounts API endpoints released to Sandbox** `v1.0`
* Retrieve a Self Assessment Balance
* List Self Assessment Transactions
* Retrieve a Self Assessment Transaction's Detail
* List Self Assessment Charges
* Retrieve a Self Assessment Charge's History
* List Self Assessment Payments
* Retrieve a Self Assessment Payment's Allocation Details


</details>

<details closed>
<summary>self-assessment-bsas-api</summary>

## 19th April 2021
🎉 **v2.0 endpoints released into Production** - [v2.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/2.0)

## 11th March 2021
🎉 **New API Version - `v2.0` endpoints available in Sandbox** - [v2.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-bsas-api/2.0)<br>
**:wrench: Alignments with backend services:** `v2.0` `Testable in Sandbox`
* Retrieve a Foreign Property Business' Summary Adjustments
* Retrieve a Foreign Property Business Source Adjustable Summary (BSAS)
* Submit a Foreign Property Business' Accounting Adjustments

## 3rd February 2020
**:wrench: Alignments with backend services:** `v1.0` `Testable in Sandbox`
* List Business Source Adjustable Summaries (BSAS)
* Trigger a Business Source Adjustable Summary (BSAS)
* Retrieve a Self-Employment Business Source Adjustable Summary (BSAS)
* Retrieve a Self-Employment Business' Summary Adjustments
* Submit an Adjustment to a Self-Employment Business Summary
* Retrieve a UK Property Business Source Adjustable Summary (BSAS)
* Retrieve a UK Property Business' Summary Adjustments
* Submit an Adjustment to a UK Property Business Summary

## 30th January 2020
**🎉 Endpoints available in Sandbox:** `v1.0` `Testable in Sandbox`
* List Business Source Adjustable Summaries (BSAS)
* Trigger a Business Source Adjustable Summary (BSAS)
* Retrieve a Self-Employment Business Source Adjustable Summary (BSAS)
* Retrieve a Self-Employment Business' Summary Adjustments
* Submit an Adjustment to a Self-Employment Business Summary
* Retrieve a UK Property Business Source Adjustable Summary (BSAS)
* Retrieve a UK Property Business' Summary Adjustments
* Submit an Adjustment to a UK Property Business Summary

## 21st January 2020
**:wrench: Additional error and error adjustments** `v1.0` `Documentation`
* RULE_BOTH_EXPENSES_SUPPLIED - New Error in Submit Self-Employment Adjustments
* RULE_NO_ADJUSTMENTS_MADE - Error changed to 403 in Retrieve UK Property BSAS
* RULE_TYPE_OF_BUSINESS_INCORRECT - Error changed to 403 in Submit UK Property Adjustments

## 13th January 2020
**:book: Documentation available in Sandbox for endpoints:** `v1.0` `Documentation`
* List Business Source Adjustable Summaries (BSAS)
* Trigger a Business Source Adjustable Summary (BSAS)
* Retrieve a Self-Employment Business Source Adjustable Summary (BSAS)
* Retrieve a Self-Employment Business' Summary Adjustments
* Submit an Adjustment to a Self-Employment Business Summary
* Retrieve a UK Property Business Source Adjustable Summary (BSAS)
* Retrieve a UK Property Business' Summary Adjustments
* Submit an Adjustment to a UK Property Business Summary

</details>

<details closed>
<summary>self-assessment-biss-api</summary>

## 19th April 2021
🎉 **New endpoint available in Production** - [v1.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-biss-api/1.0)<br>
* Retrieve a Foreign Property Business Income Source Summary (BISS)

## 12th March 2021
🎉 **New endpoint available in Sandbox** - [v1.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-biss-api/1.0)<br>
* Retrieve a Foreign Property Business Income Source Summary (BISS)

## 30th January 2020
**🎉 Endpoints available in Sandbox:** `v1.0` `Testable in Sandbox`
* Retrieve a Self-Employment Business Income Source Summary (BISS)
* Retrieve a UK Property Business Income Source Summary (BISS)

## 13th January 2020
**:book: Documentation available in Sandbox for endpoints:** `v1.0` `Documentation`
* Retrieve a Self-Employment Business Income Source Summary (BISS)
* Retrieve a UK Property Business Income Source Summary (BISS)

</details>

<details closed>
<summary>individual-losses-api</summary>

## 7th June 2021

🔧 Dependency updates & Play 28 migration - No functional changes.

## 19th April 2021
🎉 **v2.0 endpoints released into Production** - [v2.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-losses-api/2.0)
<br>Includes support for foreign property

## 9th April 2020
**:wrench: Modified List Loss Claims Endpoint** `v1.0` `Testable in Sandbox`
 * Added new Query Parameter claimType
 * Added new Error FORMAT_CLAIM_TYPE
 * Added new Field sequence to Response

## 16th December 2019
**🎉 Released v1.0 to Production** `v1.0` `Deployed to Production`

## 10th October 2019
**:wrench: Modified RULE_TAX_YEAR error** `v1.0` `Testable in Sandbox`
 * Error RULE_TAX_YEAR_EXCEEDED updated to RULE_TAX_YEAR_INVALID to better explain the scenario
 * Affected endpoints:
   * List Brought Forward Loss
   * Create Brought Forward Loss
   * List Loss Claims
   * Create Loss Claims

## 24th October 2019
**🎣 Alignment - Create a Loss Claim** `v1.0` `Testable in Sandbox`
 * Error RULE_TYPE_OF_CLAIM_INVALID used when `carry-forward` claims are made against `uk-property-non-fhl` losses

## 16th October 2019
**📦 Internal updates to:**
* Create, Delete, Amend Brought Forward Loss: add auditing 
* Create, Delete, Amend Loss Claim: add auditing 

## 14th October 2019
**📦Updates to all endpoints** `v1.0` `Documentation and Testable in Sandbox`
 * Implemented HATEOAS links on responses from all endpoints (except Delete) for Brought Forward Losses and Loss Claims

## 19th September 2019
**🎣 Alignment - Create a Loss Claim** `v1.0` `Testable in Sandbox`
 * Error RULE_NO_ACTIVE_ACCOUNTING_PERIOD changed to RULE_ NO_ACCOUNTING_PERIOD

## 15th August 2019
**📦 Internal updates to:**
* All endpoints.

**🎣 Alignment - all endpoints** `v1.0` `Testable in Sandbox`
 * Reword MATCHING_RESOURCE_NOT_FOUND error documentation 

**🎣 Alignment - Delete a Brought Forward Loss** `v1.0` `Testable in Sandbox`
 * Reword RULE_DELETE_AFTER_CRYSTALLISATION error documentation for Delete

## 31st July 2019
**🎉 Released 1 endpoint to Sandbox** `v1.0` `Testable in Sandbox`
  * List Loss Claims

**🎣 Alignment - Create a Loss Claim** `v1.0` `Testable in Sandbox`
 * Reword RULE_TYPE_OF_CLAIM_INVALID error message.
 * Reword FORMAT_TAX_YEAR error documentation.
 * Added new rule 'RULE_PERIOD_NOT_ENDED'.

## 30th July 2019
**🎉 Released 1 endpoint to Sandbox** `v1.0` `Testable in Sandbox`
  * Amend a Loss Claim

**🎣 Alignment - Amend a Brought Forward Loss** `v1.0` `Testable in Sandbox`
  * Increased minimum tax year to 2018-19, change is reflected in the documentation.
  * 'lastModified' is now surfaced in the response.
  * Added new rule 'RULE_NO_CHANGE'.


## 26th July 2019
**🎣 Alignment - Create a Brought Forward Loss** `v1.0` `Testable in Sandbox`
  * Increased minimum tax year to 2018-19, change is reflected in the documentation.

## 

## 22nd July 2019
**🎉 Released 1 endpoint to Sandbox** `v1.0` `Testable in Sandbox`
  * Delete a Loss Claim

**🎣 Alignment**
  * List Brought Forward Losses

## 

## 16th July 2019
**🎉 Released 1 endpoint to Sandbox** `v1.0` `Testable in Sandbox`
  * Retrieve a Loss Claim

## 

## 12th July 2019
**🎉 Released 1 endpoint to Sandbox** `v1.0` `Testable in Sandbox`
  * Create a Loss Claim

## 

## 10th July 2019
**🎉 Released 1 endpoint to Sandbox** `v1.0` `Testable in Sandbox`
  * List All Brought Forward Losses

## 

## 9th July 2019
**🎉 Released 1 endpoint to Sandbox** `v1.0` `Testable in Sandbox`
  * Retrieve a Brought Forward Loss

## 

## 4th July 2019 :us: 
**🎉 Released 3 endpoints to Sandbox** `v1.0` `Testable in Sandbox`
  * Create a Brought Forward Loss
  * Amend a Brought Forward Loss
  * Delete a Brought Forward Loss

## June 2019 

**:book: Published early Documentation for Losses endpoints** `v1.0` 
  * Create a Brought Forward Loss
  * Amend a Brought Forward Loss
  * Delete a Brought Forward 
  * Retrieve a Brought Forward Loss
  * List all Brought Forward Losses  
  * Create a Loss Claim
  * Amend a Loss Claim
  * Delete a Loss Claim
  * Retrieve a Loss Claim
  * List all Loss Claims
</details>

<details closed>
<summary>self-assessment-api</summary>

## 19 April 2021
**🔧 Get a UK property business** no longer available. Please use [Business Details API](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/business-details-api/1.0) to retrieve UK properties in Production.
<br>Note: in sandbox the Business Details API is stateless and will not return the stateful Property added in the Self-assessment API.

## 05 August 2020
**🔧 Multiple business now supported** `v2.0` `Documentation changes` `Releases to Sandbox`
  * Self Employment Add a business [test support] - Now supports multiple businesses
  * Self Employment Periodic endpoints
  * Self Employment Obligations endpoints
  * Self Employment EOPS Declaration endpoints
  * Self Employment Annuals endpoints

## 25 May 2020
**🔧 Non matching period errors added to endpoints** `v2.0` `Documentation changes` `Releases to Sandbox` `Released to Production`
  * Self-employment End of Period Statement Declaration
  * UK Property End of Period Statement Declaration

## 02 March 2020
**⛔️ Get Self-Employment BISS, Get UK property BISS** `Endpoint Removal` `v2.0` `No Longer Available`
* Endpoints removed:
  * **GET** Self-Employment Business Income Source Summary
  * **GET** UK Property Business Income Source Summary
* The above endpoints have been replaced by the [self-assessment-biss-api](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/self-assessment-biss-api).

## 16 December 2019
**🔧 Retrieve Crystallisation Obligations** `New Endpoint` `v2.0` `Released to Production` 
* Updated field descriptions / error scenarios / Gov-Test-Scenarios

## 22 November 2019
**🔧 Updated badDebt fields to accept negatives on endpoints:** `v2.0` `Testable in Sandbox` `Released to Production` 
  * Create a self-employment periodic update
  * Amend a self-employment periodic update
  * Get a self-employment periodic update


## 30th October 2019
**🔧 Optional _to_ and _from_ query parameters added to endpoints:** `v2.0` `Released to Production` 
  * Retrieve self-employment business obligations
  * Retrieve all UK property business obligations

## 29th October 2019
**🔧 Optional _to_ and _from_ query parameters added to endpoints:** `v2.0` `Testable in Sandbox` 
  * Retrieve self-employment business obligations
  * Retrieve all UK property business obligations

***

## 17th October 2019
**📦 Internal updates to:**
* Tax calculation endpoints - Dependency updates

***

## 12th June 2019
**📦 Internal updates to:**
* Removed redundant 'Retrieve a tax calculation' code (pre-release 2)

***

## 5th June 2019
**🔧 Not found errors added to endpoints** `v2.0` `Documentation changes`
  * Self-employment endpoints - get/list business, periodics, annual summaries
  * UK Property endpoints - get/list business, periodics, annual summaries

**📦 Internal updates to:**
* Removed redundant `v1.0` code

***

## 3rd June 2019
**🎉 Release 2 updated endpoints** `v2.0` `Released to Production`
  * Retrieve a tax calculation
  * See summary of impacted fields [here](https://github.com/hmrc/self-assessment-api/wiki/Attachments/Release%202%20Tax%20Calculation%20Changes%2003_06_2019.pdf)

***

## 21st May 2019
**🎉 Retrieve Crystallisation Obligations** `New Endpoint` `v2.0` `Testable in Sandbox` 
* Updated field descriptions / error scenarios / Gov-Test-Scenarios


***


## 13th May 2019
**🔧 Release 2 Endpoints - Validation fixed** `v2.0` `Released to Production`
  * Bug fix for monetary amount validation for the Release 2 endpoints released on 3rd May
  * See summary of impacted fields [here](https://github.com/hmrc/self-assessment-api-router/wiki/Attachments/Release%202%20Changes%2002_05_2019.pdf)


***


## 3rd May 2019
[Summary of Release 2 changes](https://github.com/hmrc/self-assessment-api-router/wiki/Release%202%20Changes%2002_05_2019.pdf)

**🎉 Release 2 new endpoints** `v2.0` `Released to Production`
  * Amend a UK dividends income annual summary
  * Retrieve a UK dividends income annual summary
  * Add a UK savings account
  * Retrieve a UK savings account
  * List all UK savings accounts
  * Amend a UK savings account annual summary
  * Retrieve a UK savings account annual summary
  * Amend charitable giving tax relief
  * Retrieve charitable giving tax relief
  * Intent to crystallise
  * Crystallisation

**🎉 Release 2 additional fields** `v2.0` `Released to Production`
  * Amend a self-employment annual summary
  * Get a self-employment annual summary
  * Create a non-FHL UK property update period
  * Get a non-FHL UK property update period
  * Amend a non-FHL UK property periodic update
  * Amend a non-FHL UK property business annual summary
  * Get a non-FHL UK property business annual summary
  * Create a FHL UK property update period
  * Get a FHL UK property update period
  * Amend a FHL UK property periodic update
  * Amend a FHL UK property business annual summary
  * Get a FHL UK property business annual summary


***


## 1st May 2019
**🔧 Amended message for error INVALID_PERIOD on create period endpoints** `v2.0` `Released to Production`
* `INVALID_PERIOD` message changed to "_The period 'to' date is before the period 'from' date or the submission period already exists_" for the following endpoints:
  * Create a self-employment periodic update
  * Create a non-FHL UK property update period
  * Create a FHL UK property update period
* Additionally the Sandbox has been improved to correctly return this error on duplicate submission.
 
**📦 Internal updates to:**
* UK Property `v2.0` - Extended EOPS Submission auditing 
* Self-employment `v2.0` - Extended EOPS Submission auditing
* All endpoints - Dependency updates


***


## 29th April 2019
**🎉 Addition of new error message for an invalid tax year range** `v2.0` `Testable in Sandbox`
* `RULE_TAX_YEAR_RANGE_EXCEEDED` error added to the following endpoints:
  * Amend a UK dividends income annual summary
  * Retrieve a UK dividends income annual summary
  * Amend a UK savings account annual summary
  * Retrieve a UK savings account annual summary
  * Intent to crystallise
  * Crystallisation
  * Amend charitable giving tax relief
  * Retrieve charitable giving tax relief
 

***


## 12th April 2019
**📖 Retrieve a tax calculation** `v2.0` `Documentation changes`
* Removed additional fields:
  * eoyEstimate.charitableGiving
  * eoyEstimate.charitableGiving.taxableIncome
  * eoyEstimate.charitableGiving.supplied


***


## 9th April 2019
**🔧 Retrieve a tax calculation** `v2.0` `Testable in Sandbox`
* New bandLimit and apportionedBandLimit fields in
  * incomeTax.payAndPensionsProfit.band[]
  * incomeTax.savingsAndGains.band[]
  * incomeTax.dividends.band[]

**🔧 Add a UK savings account** `v2.0` `Amendment` `Documentation changes` `Testable in Sandbox`
* Restricted certain characters from being submitted as 'accountName'
* Documentation updated to reflect the change

**🔧 Crystallisation** `v2.0` `Amendment` `Documentation changes` `Testable in Sandbox`
* Endpoint now returns status code of `201` instead of `204` to avoid breaking changes with `v1.0`

**🔧 All Endpoints** `v1.0` `v2.0` `Fix` `Released to Production`
* All endpoints now correctly return a `Content-Type` header


***


## 5th April 2019
**🔧 Retrieve a tax calculation** `v2.0` `Testable in Sandbox`
* Additional fields in following sections
  * taxableIncome.savings
  * taxableIncome.ukDividends
  * incomeTax.residentialFinanceCosts
  * taxDeducted
  * eoyEstimate.charitableGiving
  * eoyEstimate.savings
* Additional Gov-Test-Scenario for all fields


***


## 2nd April 2019
**📦 Internal updates to:**
* Submit Self-Employment End-of-Period Statement `v2.0` - Internal model improvements
* Intent to crystallise `v2.0` - Internal model improvements
* Crystallisation `v2.0` - Internal model improvements


***


## 1st April 2019
**📖 Retrieve a tax calculation** `v2.0` `Documentation changes`
* Additional fields added
* Improved descriptions to existing fields
* Updated example response to show all new fields


***


## 29th March 2019
**📦 Internal updates to:**
* Charitable giving tax relief `v2.0` - Fixed internal error handling
* UK dividends income annual summary `v2.0` - Fixed internal error handling


***


## 26th March 2019
**🎉 Intent to crystallise** `New Endpoint` `v2.0` `Testable in Sandbox`
* New request without body
* New errors and Gov-Test-Scenarios

**🎉 Crystallisation** `New Endpoint` `v2.0` `Testable in Sandbox`
* New errors and Gov-Test-Scenarios


***


## 25th March 2019
**📦 Internal updates to:**
* Retrieve charitable giving tax relief `v2.0` - Fixed internal error handling
* Retrieve a UK dividends income annual summary `v2.0` - Fixed internal error handling

**🔧 Add a UK Savings account** `v2.0` `Testable in Sandbox`

* Corrected `Location` header in response


***


## 21st March 2019
**🔧 Submit UK Property End-of-Period Statement** `v2.0` `Released to Production`

* Corrected status code (`403`) returned with errors RULE_EARLY_SUBMISSION and RULE_LATE_SUBMISSION


***


## 15th March 2019
**📦 Internal updates to:**

* Amend a UK savings account annual summary - Added auditing to endpoint `v2.0`


***


## 12th March 2019
**📦 Internal updates to:**

* UK Property Annuals endpoints - Internal model updates `v2.0`
* Self-Employment Annuals endpoints - Internal model updates `v2.0`
* All Self-Assessment endpoints - Improved consistency of `v2.0` error messages

**Amend charitable giving tax relief** `Amendment` `v2.0` `Testable in Sandbox`
* Updated empty body error message and corresponding documentation


***


## 8th March 2019
**🎉 Retrieve a UK savings account annual summary** `New Endpoint` `v2.0` `Testable in Sandbox` 
* Updated field descriptions / error scenarios / Gov-Test-Scenarios


***


## 7th March 2019
**📦 Internal updates to:**
* Add a UK savings account - Added auditing to endpoint  `v2.0` 
* Charitable Giving endpoints - Internal model updates  `v2.0` 
* Dividends Income endpoints - Internal model updates  `v2.0` 


***


## 6th March 2019
**🎉 Amend a UK savings account annual summary** `New Endpoint` `v2.0` `Testable in Sandbox` 
* Updated field descriptions / error scenarios / Gov-Test-Scenarios


***


## 1st March 2019
**📦 Amend charitable giving tax relief** `Internal Change` `v2.0`
* Added auditing to endpoint


***


## 26th February 2019
Corrected `taxYear` minimum date to be 2017-18 for following endpoints: 

**🔧 Amend a UK dividends income annual summary** `Amendment` `v2.0` `Testable in Sandbox`

**🔧 Retrieve a UK dividends income annual summary** `Amendment` `v2.0` `Testable in Sandbox`

**🔧 Amend charitable giving tax relief** `Amendment` `v2.0` `Testable in Sandbox`

**🔧 Retrieve charitable giving tax relief** `Amendment` `v2.0` `Testable in Sandbox`


***


## 25th February 2019
**⛔️ Update a savings account** `Endpoint Removal` `v2.0` `No Longer Available`

**🎉 Retrieve a UK savings account** `New Endpoint` `v2.0` `Testable in Sandbox`
* Updated field descriptions / error scenarios / Gov-Test-Scenarios

**🎉 List all UK savings accounts** `New Endpoint` `v2.0` `Testable in Sandbox`
* Updated field descriptions / error scenarios / Gov-Test-Scenarios

## Earlier Changes
They can be found here:
* [Production](https://github.com/hmrc/self-assessment-api/blob/master/CHANGELOG.md)
* [External Test / Sandbox](https://github.com/hmrc/self-assessment-api/blob/master/CHANGELOG-ET.md)

</details>

<details closed>
<summary>individual-calculations-api</summary>

## 12th May 2021
Removal of redundant fields from **Retrieve SA Tax Calculation Taxable Income** - `v1.0` and `v2.0` - **Released into Production**<br>
UK Securities do not return an ID or name, so have been removed.
```
      "ukSecurities": [
        {
          "ukSecuritiesAccountId": "000000000000001",
          "ukSecuritiesAccountName": "account name"
        }
      ]
```


## 19th April 2021
🎉 **`v1.0` endpoints released into Production** - [v1.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/1.0)<br>
🎉 **`v2.0` endpoints released into Production** - [v2.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)<br>

## 12th March 2021
:wrench: **Update to `v1.0` and `v2.0` endpoint - released to Sandbox** - [v1.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/1.0) | [v2.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)
- Retrieve SA Tax Calculation Income Tax and NICs Calculated
```
The following fields now return decimals - due for production release in April
    "taxDeductedAtSource": {
      "savings": 12500.99,
      "ukLandAndProperty": 12500.99
    }
```

## 26th February 2021
🎉 **New API Version - `v2.0` endpoints available in Sandbox** - [v2.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/2.0)<br>

*The following endpoints contain no changes:*
- List SA Tax Calculations<br>
- Trigger a SA Tax Calculation<br>
- Retrieve SA Tax Calculation Metadata<br>
- Retrieve SA Tax Calculation Messages<br>
- Intent to Crystallise<br>
- Crystallisation<br>

*The following endpoints have new objects and fields:*
- Retrieve SA Tax Calculation Taxable Income<br>
```
The following fields are new:
  "detail": {
    "payPensionsProfit": {
      "totalSeafarersDeduction":
      "totalForeignTaxOnForeignEmployment":
      "totalShareSchemesIncome":
      "totalOverseasPensionsStateBenefitsRoyalties":
      "totalAllOtherIncomeReceivedWhilstAbroad":
      "totalOverseasIncomeAndGains":
      "totalForeignBenefitsAndGifts":
    },
    "savingsAndGains": {
      "totalOfAllGains":
      "totalUkSavingsAndSecurities":
      "totalGainsWithNoTaxPaidAndVoidedIsa":
      "totalForeignGainsOnLifePoliciesNoTaxPaid":
      "totalForeignSavingsAndGainsIncome":
    },
    "dividends": {
      "totalUkDividends":
      "totalForeignDividends":
    },
    "gainsOnLifePolicies": {
      "totalUkGainsWithTaxPaid":
      "totalForeignGainsOnLifePoliciesWithTaxPaid":
    }
  }
```
- Retrieve SA Tax Calculation Income Tax and NICs Calculated<br>
```
The following fields and objects are new:
  "detail": {
    "incomeTax": {
      "giftAid": {
        "giftAidTaxReductions":
        "incomeTaxChargedAfterGiftAidTaxReductions":
        "giftAidCharge":
      }
    },
    "pensionSavingsTaxCharges": {
      "pensionSavingsTaxChargesDetail": {
        "excessOfLifetimeAllowance": {...}
        "pensionSchemeUnauthorisedPayments": {...}
      }
    },
    "nics": {
        "class2VoluntaryContributions":
      },
    "taxDeductedAtSource": {
      "specialWithholdingTaxOrUkTaxPaid":
    }
  }
```
- Retrieve SA Tax Calculation Allowances, Deductions and Reliefs<br>
```
The following objects are new and contain different fields and structure than found previously in v1.0:
    "reliefs": {
      "residentialFinanceCosts": {...}
      "foreignTaxCreditRelief": {...}
    }
```
- Retrieve SA Tax Calculation End Of Year Estimate<br>
```
The following objects are new:
  "detail": {
    "foreignCompanyDividends": {...},
    "eeaPropertyFhl": {...},
    "otherIncome": {...},
    "foreignPension": {...}
  }
```

## 24th February 2021
:wrench: **Updates to `v1.0` endpoints - released to Sandbox** - [v1.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/1.0)
- Retrieve SA Tax Calculation Taxable Income - *Internal updates only*<br>
- Retrieve SA Tax Calculation Income Tax and NICs Calculated - *Internal updates only*<br>
- Retrieve SA Tax Calculation Allowances, Deductions and Reliefs - *Removed fields (note: they will be available in `v2.0`)*<br>
```
The following items will no longer be returned after the next Production release in April 2021:
    "reliefs": {
       "residentialFinanceCosts": {...}, (removed)
       "foreignTaxCreditRelief": [...], (removed)
    }
```

🎉 **New `v1.0` endpoints - available in Sandbox** - [v1.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-calculations-api/1.0)
- Intent to Crystallise<br>
- Crystallisation


## 7th October 2020
:wrench: **Modified Retrieve self assessment tax calculation taxable income endpoint** `v1.0` `Testable in Sandbox`<br>
New optional fields and objects:<br>

> detail.payPensionsProfit.`totalForeignPropertyProfit`<br>
detail.payPensionsProfit.`totalEeaFhlProfit`<br>
detail.payPensionsProfit.`totalEmploymentIncome`<br>

> detail.`totalOccupationalPensionIncome`<br>
detail.`totalStateBenefitsIncome`<br>
detail.`totalBenefitsInKind`<br>
detail.`totalPayeEmploymentAndLumpSumIncome`<br>
detail.`totalEmploymentExpenses`<br>

> detail.payPensionsProfit.businessProfitAndLoss.`eeaPropertyFhl` _object_<br>
detail.payPensionsProfit.businessProfitAndLoss.eeaPropertyFhl.`bsas` _object_<br>
detail.payPensionsProfit.businessProfitAndLoss.eeaPropertyFhl.`lossClaimsSummary` _object_<br>
detail.payPensionsProfit.businessProfitAndLoss.eeaPropertyFhl.`lossClaimsDetail` _object_<br>

> detail.payPensionsProfit.businessProfitAndLoss.`foreignProperty` _object_<br>
detail.payPensionsProfit.businessProfitAndLoss.foreignProperty.`bsas` _object_<br>
detail.payPensionsProfit.businessProfitAndLoss.foreignProperty.`lossClaimsSummary` _object_<br>
detail.payPensionsProfit.businessProfitAndLoss.foreignProperty.`lossClaimsDetail` _object_<br>

> detail.`savingsAndGains.ukSecurities` _object_<br>
detail.`lumpSums` _object_<br>
detail.`gainsOnLifePolicies` _object_<br>

:wrench: **Modified Retrieve self assessment tax calculation income tax NICs calculated endpoint** `v1.0` `Testable in Sandbox`<br>
New optional fields and objects:<br>

> summary.incomeTax.`totalPensionSavingsTaxCharges`<br>
summary.incomeTax.`statePensionLumpSumCharges`<br>
summary.incomeTax.`incomeTaxDueAfterTaxReductions`<br>
summary.incomeTax.`totalIncomeTaxDue`<br>

> summary.`totalStudentLoansRepaymentAmount`<br>
summary.`totalAnnualPaymentsTaxCharged`<br>
summary.`totalRoyaltyPaymentsTaxCharged`<br>
summary.`totalTaxDeducted`<br>

> detail.incomeTax.`lumpSums` _object_<br>
detail.incomeTax.`gainsOnLifePolicies` _object_<br>
detail.`studentLoans` _object_<br>

> detail.pensionSavingsTaxCharges.`totalPensionCharges`<br>
detail.pensionSavingsTaxCharges.`totalTaxPaid`<br>
detail.pensionSavingsTaxCharges.`totalPensionChargesDue`<br>
> detail.pensionSavingsTaxCharges.`pensionSavingsTaxChargesDetail` _contains multiple objects_<br>

> detail.taxDeductedAtSource.`securities`<br>
detail.taxDeductedAtSource.`voidedIsa`<br>
detail.taxDeductedAtSource.`payeEmployments`<br>
detail.taxDeductedAtSource.`occupationalPensions`<br>
detail.taxDeductedAtSource.`stateBenefits`<br>

## 22nd September 2020
:wrench: **Modified Retrieve self assessment tax calculation end of year estimate endpoint** `v1.0` `Testable in Sandbox`<br>
New optional fields:<br>
> summary.`totalStudentLoansRepaymentAmount`<br>
summary.`totalAnnualPaymentsTaxCharged`<br>
summary.`totalRoyaltyPaymentsTaxCharged`<br>
summary.`totalTaxDeducted`<br>

> detail.otherDividends.`taxableIncome`<br>
detail.stateBenefits.`taxableIncome`<br>
detail.ukSecurities.`taxableIncome`<br>
detail.foreignProperty.`taxableIncome`<br>
detail.foreignProperty.`finalised`<br>
detail.foreignInterest.`taxableIncome`

:wrench: **Modified Retrieve self assessment tax calculation allowances, deductions and reliefs endpoint** `v1.0` `Testable in Sandbox`<br>
New optional fields and objects:<br>
> detail.allowancesAndDeductions.`qualifyingLoanInterestFromInvestments`<br>
detail.allowancesAndDeductions.`postCessationTradeReceipts`<br>
detail.allowancesAndDeductions.`paymentsToTradeUnionsForDeathBenefits`<br>
detail.allowancesAndDeductions.`annualPayments` _object_<br>
detail.allowancesAndDeductions.`pensionContributions` _object_<br>

> detail.reliefs.`foreignTaxCreditRelief` _object_<br>
detail.reliefs.`reliefsClaimed` _object_<br>
detail.reliefs.`pensionContributionReliefs` _object_<br>

## 5th May 2020
:wrench: **Modified Retrieve self assessment tax calculation income tax NICs calculated endpoint** `v1.0` `Deployed to Production`<br>
New optional field:<br>
..detail.taxDeductedAtSource.`cis`<br>

## 5th May 2020
:wrench: **Modified Retrieve self assessment tax calculation taxable income endpoint** `v1.0` `Deployed to Production`<br>
New optional field :<br>
..payPensionsProfit.businessProfitAndLoss.ukPropertyNonFhl.lossClaimsSummary.`broughtForwardCarrySidewaysIncomeTaxLossesUsed`<br>

## 24th January 2020
:wrench: **Modified Retrieve Self Assessment Tax Calculation Taxable Income endpoint** `v1.0` `Deployed to Production`<br>
New optional 'Business Source Adjustable Summary' object within each business source:<br>
..businessProfitAndLoss.selfEmployments[].`bsas`<br>
..payPensionsProfit.businessProfitAndLoss.ukPropertyFhl.`bsas`<br>
..payPensionsProfit.businessProfitAndLoss.ukPropertyNonFhl.`bsas`<br>

## 22nd January 2020
:wrench: **Modified Retrieve Self Assessment Tax Calculation Taxable Income endpoint** `v1.0` `Deployed to Production`<br>
**New Fields:**<br>
..selfEmployments[].lossesSummary.`carrySidewaysIncomeTaxLossesUsed`<br>
..ukPropertyNonFhl.lossesSummary.`carrySidewaysIncomeTaxLossesUsed`<br>
**Removed Field:**<br>
..selfEmployments[].lossClaimsDetail.unclaimedLosses.`expires`

## 20th January 2020
:wrench: **Modified Retrieve Self Assessment Tax Calculation Allowances, Deductions and Reliefs endpoint** `v1.0` `Deployed to Production`
* Retrieve Self Assessment Tax Calculation Allowances, Deductions and Reliefs fields
`summary.totalReliefs`, `detail.reliefs.residentialFinanceCosts.allowableAmount`, `detail.reliefs.residentialFinanceCosts.amountClaimed` and `detail.reliefs.residentialFinanceCosts.propertyFinanceRelief` now allow decimal places in response body

## 16th January 2020
:book: **Documentation improvements** `v1.0` `Documentation only`
* Retrieve Self Assessment Tax Calculation Taxable Income<br>
Field ...ukPropertyNonFhl.lossClaimsDetail.claimsNotApplied[].**claimType** updated to have correct enum values

## 13th January 2020
:book: **Documentation improvements** `v1.0` `Documentation only`
* Retrieve Self Assessment Tax Calculation Allowances, Deductions and Reliefs

## 16th December 2019
**🎉 Released v1.0 to Production** `v1.0` `Deployed to Production`

## 10th October 2019
**:wrench: Modified RULE_TAX_YEAR error** `v1.0` `Testable in Sandbox`
 * Error RULE_TAX_YEAR_EXCEEDED updated to RULE_TAX_YEAR_INVALID to better explain the scenario
 * Affected endpoints:
   * List Calculations
   * Trigger Calculation

## 15th November 2019
**📦Updates to endpoints:** `v1.0` `Documentation and Testable in Sandbox`
* Retrieve SA Tax Calculation Taxable Income - Business profit and loss field order changed (SE, UK Property FHL/Non-FHL)
* Retrieve SA Tax Calculation Taxable Income - Field descriptions adjusted for clarity
* Retrieve SA Tax Calculation Income Tax & Nics - New totalClass4LossesCarriedForward field added
* Retrieve SA Tax Calculation Income Tax & Nics - Class 4 NICs changed field order (readability clarity)
* Retrieve SA Tax Calculation Income Tax & Nics Calculated - Field descriptions adjusted for clarity

## 30th October 2019
**📦Updates to all endpoints** `v1.0` `Documentation and Testable in Sandbox`
 * Implemented HATEOAS links on responses from all endpoints

## 24th October 2019
:wrench: Updates to: `v1.0` `Testable in Sandbox`
* Retrieve Self Assessment Tax Calculation Taxable Income - 'savings' array renamed to 'ukSavings'


## 10th October 2019
🎉**Endpoints released for testing** `v1.0` `Testable in Sandbox`
* Retrieve Self Assessment Tax Calculation Allowances, Deductions and Reliefs
* Retrieve Self Assessment Tax Calculation End Of Year Estimate

:wrench: Updates to: `v1.0` `Testable in Sandbox`
* Retrieve Self Assessment Tax Calculation Metadata - new field added
* Retrieve Self Assessment Tax Calculation Income Tax and NICs Calculated - restructured some fields
* Retrieve Self Assessment Tax Calculation Messages - documentation update


## 30th September 2019

🎉**Endpoints released for testing** `v1.0` `Documentation + Testable in Sandbox`
* Trigger a Self Assessment Tax Calculation
* List Self Assessment Tax Calculations
* Retrieve Self Assessment Tax Calculation Metadata
* Retrieve Self Assessment Tax Calculation Income Tax and NICs Calculated
* Retrieve Self Assessment Tax Calculation Taxable Income
* Retrieve Self Assessment Tax Calculation Messages

:book: **Endpoints documentation available in Sandbox** `v1.0` `Documentation only`
* Retrieve Self Assessment Tax Calculation Allowances, Deductions and Reliefs
* Retrieve Self Assessment Tax Calculation End Of Year Estimate

</details>
