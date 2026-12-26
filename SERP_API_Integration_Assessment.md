# Lesson 5 Assessment

## SERP API Integration (Google Search & SEO Scraping)

## 1. Assessment Overview

This assessment evaluates your ability to design, build, test, document, and demonstrate a production-ready Google Search automation workflow using the SerpApi API together with Postman, n8n (or an equivalent workflow automation platform), and PostgreSQL (or an equivalent relational database).

You will implement an Automated SEO Ranking Tracker that authenticates with SerpApi, executes Google Search queries, retrieves search result data, processes different SERP result types, stores ranking information in a database, and demonstrates automated SEO monitoring.

The workflow should also support geo-targeted searches, extract relevant search result information, and log ranking data for future SEO analysis.

The assessment is based on the SERP API Requirement Document, Concept Guide, Implementation Plan, and Test Plan covered in this lesson.

## 2. Assessment Objective

Demonstrate your ability to build an automated SEO tracking workflow that:

- Authenticates securely using a SerpApi API Key.
- Verifies API connectivity using the Account endpoint.
- Executes Google Search queries through the Search API.
- Processes returned search result data.
- Performs geo-targeted searches using location parameters.
- Integrates SerpApi with n8n.
- Parses search result information using a Code node.
- Stores ranking data in PostgreSQL.
- Tests, validates, and documents the complete workflow.

## 3. Prerequisites

Before starting this assessment, ensure that you have:

- Reviewed the SERP API Requirement Document and Concept Guide.
- Completed the SERP API Implementation Plan.
- Created a SerpApi developer account.
- Generated and securely stored a SerpApi API Key.
- Installed Postman for API testing.
- Installed and configured n8n (or an equivalent workflow automation platform).
- Installed PostgreSQL (or an equivalent relational database).
- Created a public GitHub repository for project submission.

## 4. Assessment Tasks

### Exercise 1 – Configure the SerpApi Developer Environment

Configure the SerpApi environment required for the integration.

Verify that your solution includes:

- SerpApi Developer Account
- Valid SerpApi API Key
- Successful API authentication
- Verified account information

Confirm authentication by successfully executing a request to the SerpApi Account endpoint.

### Exercise 2 – Execute Google Search Queries

Verify API connectivity by performing Google Search requests.

Your implementation should:

- Create a GET request to the SerpApi Search endpoint.
- Authenticate using the SerpApi API Key.
- Configure the required query parameters.
- Execute a Google Search request.
- Verify that the API returns a successful response.
- Display the returned search metadata and search result sections.

### Exercise 3 – Extract Search Results

Process the returned search results.

Your implementation should:

- Inspect the JSON response.
- Identify the available search result sections.
- Parse the returned search listings.
- Extract the following information:
  - Ranking Position
  - Title
  - URL
  - Platform or Result Type
  - Additional metadata when available (for example, channel or domain)
- Demonstrate successful extraction using a Code node in n8n.

Note: Depending on the search query, Google may return different result sections such as organic_results, inline_videos, local_results, or other supported SERP elements. Your implementation should correctly process the returned data.

### Exercise 4 – Perform Geo-Targeted Search

Configure location-aware Google searches.

Your implementation should:

- Execute a search using the location parameter.
- Specify a valid canonical location.
- Verify that the returned response reflects the requested location.
- Display localized search results or local business listings returned by the API.

### Exercise 5 – Build an Automated SEO Ranking Tracker

Create an automated SEO tracking workflow using n8n.

Your implementation should:

- Add a Schedule Trigger node.
- Configure an HTTP Request node to call the SerpApi Search API.
- Add a Code node to transform the returned search results.
- Store the following information:
  - Keyword
  - Timestamp
  - Ranking Position
  - Title
  - URL
  - Platform
  - Additional metadata where available
- Insert the processed records into PostgreSQL.

Activate and successfully execute the workflow.

## 5. Practical Assessment Checklist

- [ ] Configured SerpApi developer account
- [ ] Generated and verified SerpApi API Key
- [ ] Successfully authenticated using the Account endpoint
- [ ] Successfully executed Google Search queries
- [ ] Verified returned search metadata
- [ ] Parsed search results successfully
- [ ] Configured geo-targeted search
- [ ] Built n8n automation workflow
- [ ] Successfully transformed search results using a Code node
- [ ] Stored ranking information in PostgreSQL
- [ ] Successfully tested complete workflow
- [ ] Documented workflow
- [ ] Prepared GitHub repository
- [ ] Recorded demonstration video

## 6. Assessment Success Criteria

To successfully complete this assessment, your solution must:

- Successfully authenticate with the SerpApi platform.
- Execute Google Search queries through the Search API.
- Retrieve valid search result data.
- Correctly process the returned search result structure.
- Successfully perform location-based searches.
- Transform search results into structured workflow data.
- Store ranking information in PostgreSQL.
- Successfully demonstrate the complete automated SEO tracking workflow through testing.
- Submit all required deliverables.

## 7. Required Deliverables

| Deliverable | Required |
|---|---|
| Loom/YouTube Demonstration Video | Mandatory |
| Public GitHub Repository | Mandatory |
| Workflow Documentation (README) | Mandatory |
| Description / Additional Comments | Recommended |
| Postman Collection | Recommended |
| n8n Workflow Export | Recommended |
| PostgreSQL Database Schema / SQL Script | Recommended |
| Supporting Documents (JSON/PDF if applicable) | Optional |

## 8. Submission Guidelines

After completing the assessment, submit the following through the LMS:

**A Loom or YouTube video demonstrating:**

- SerpApi account creation
- API Key configuration
- API authentication
- Google Search execution
- Search response inspection
- Geo-targeted search
- n8n workflow execution
- Code node processing
- PostgreSQL data insertion
- Verification of stored SEO ranking data

**A public GitHub repository containing:**

- n8n workflow export(s)
- Postman collection
- PostgreSQL schema or SQL scripts
- README with setup instructions
- Environment variable configuration
- Sample API requests
- Project documentation

**In the Description field, mention:**

- Challenges encountered
- How they were resolved
- Assumptions made
- Known limitations
- Additional features implemented

## 9. Final Submission Checklist

- [ ] Completed all assessment exercises
- [ ] Verified SerpApi authentication
- [ ] Verified Google Search execution
- [ ] Verified search result retrieval
- [ ] Verified geo-targeted search
- [ ] Verified Code node processing
- [ ] Verified PostgreSQL data insertion
- [ ] Verified workflow execution
- [ ] Successfully tested the complete solution
- [ ] Pushed latest project to GitHub
- [ ] Verified GitHub repository is public
- [ ] Uploaded Loom/YouTube demonstration video
- [ ] Added project documentation
- [ ] Reviewed all deliverables before submission

## 10. Important Note

Before clicking Submit in the LMS, ensure that you have provided:

- A Loom or YouTube video demonstrating the complete Automated SEO Ranking Tracker, including API authentication, Google Search execution, geo-targeted search, workflow execution, Code node processing, and PostgreSQL database logging.
- A public GitHub repository containing the n8n workflow export(s), Postman collection, PostgreSQL schema or SQL scripts, project documentation, setup instructions, environment variable configuration, and sample API requests.
- Additional comments describing any challenges encountered, how they were resolved, assumptions made, known limitations, or additional enhancements implemented.

Submissions without the required demonstration video or an accessible public GitHub repository may be considered incomplete and may not be evaluated.
