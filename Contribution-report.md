# Team Contribution Report

**Project Name:** Data-Scraper-and-CRM-Updater
**Team Name:** [Your Team Name]
**Date:** November 24, 2025

---

## 📊 Executive Summary

Total hours contributed by each team member across all four iterations.

| Team Member | Iteration 1 | Iteration 2 | Iteration 3 | Iteration 4 | **Grand Total** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Smaragda Luchia Sarana** | 17h | 41.5h | 51.5h | 0h | **0h** |
| **Karl Prink** | 22h | 50.5h | 40h | 0h | **0h** |
| **Armin Liiv** | 13h | 30h | 27.5h | 0h | **0h** |
| **Tuudur Jürgen Utt** | 17h | 21h | 57h | 0h | **0h** |
| **TOTAL** | **63h** | **143h** | **176h** | **0h** | **0h** |

---

## 🗓 Iteration 1: Requirements & Prototyping
**Focus:** Requirement elicitation, defining architecture, and initial setup.

| Team Member | Task / Activity | Hours |
| :--- | :--- | :---: |
| **Smaragda Luchia Sarana** | Interview with the client, requirements gathering | 3 |
| | Documenting User Stories | 3 |
| | Creating initial project scope | 3 |
| | Researching Notion API & limitations | 2 |
| | Team meetings & Discussion | 6 |
| **Karl Prink** | Interview with the client, requirements gathering  | 3 |
| | Setup GitHub repository & project structure  | 3 |
| | Setting up Issue Tracker | 2 |
| | Researching Notion API & limitations | 2 |
| | Notion api initial integration | 6 |
| | Team meetings & Discussion | 6 |
| **Armin Liiv** | Creating initial Project Plan | 3 |
| | Researching Business Register CSV format | 2 |
| | Defining Non-Functional Requirements | 2 |
| | Team meetings & Discussion | 6 |
| **Tuudur Jürgen Utt** | Interview with the client, requirements gathering  | 3 |
| | Defining Non-Functional Requirements | 2 |
| | Researching Business Register CSV format | 2 |
| | Creating use cases | 4 |
| | Team meetings & Discussion | 6 |
| **TOTAL** | | **63h** |

---

## 🗓 Iteration 2: Core Autofill Implementation
**Focus:** Backend scraping logic, CSV parsing, and Notion API integration.

| Team Member | Task / Activity | Hours |
| :--- | :--- | :---: |
| **Smaragda Luchia Sarana** | refactored autofill | 9 |
| | Frontend/Link trigger implementation | 4 |
| | Researching different possibilities for hosting our serverless function | 4 |
| | Integrated our codebase to vercel | 8 |
| | Wrote E2E test cases and instructions to manually test the integration | 2 |
| | Conducted manual E2E testing | 4 |
| | Wrote notes for iteration 2 | 1.5 |
| | Introduced new format for release notes (CHANGELOG.md) | 1 |
| | Team meetings & Discussion | 8 |
| **Karl Prink** | Develop Notion Page Update Logic | 13,5 |
| | Handling API errors & edge cases | 5 |
| | Building `find_company_by_regcode` function | 4 |
| | CI integration | 4 |
| | Collaboration Infrastructure | 2 |
| | Develop Automatic Company Categorization | 8 |
| | Read data from json file | 6 |
| | Team meetings & Discussion | 8 |
| **Armin Liiv** | Writing release notes | 2 |
| | Team meetings & Discussion | 8 |
| **Tuudur Jürgen Utt** | Fixing use cases | 3 |
| | Researching Testing frameworks | 10 |
| | Team meetings & Discussion | 8 |
| **TOTAL** | | **143h** |

---

## 🗓 Iteration 3: AI Scraper & Enhancements
**Focus:** Gemini integration, Google Search API, EMTAK mapping, and Contacts DB.

| Team Member | Task / Activity | Hours |
| :--- | :--- | :---: |
| **Smaragda Luchia Sarana** | Created issues regarding what needs to be iterated | 4 |
| | Meeting with client | 3 |
| | Rewrote use cases 2-6 | 5 |
| | Researched Gemini API integration | 3 |
| | Introduced Gemini API to the codebase | 6 |
| | Prompt Engineering for Staff JSON extraction | 6 |
| | Created seperate contacts database in notion | 3 |
| | Implementing Staff Sync functionality | 20 |
| | Wrote release notes | 1.5 |
| **Karl Prink** | Broader categorization for "Tegevusvaldkond" field | 7 |
| | Meeting with client | 3 |
| | Implementing EMTAK dictionary mapping | 5 |
| | Notion API integration (Write to DB) | 10 |
| | Research for faster alternatives than Vercel | 5 |
| | Bugs and fixes | 7 |
| | Reformat | 3 |
| **Armin Liiv** | Refactored the autofill feedback logic | 4 |
| | Integrating Google Custom Search API | 6 |
| **Tuudur Jürgen Utt** | Meeting with client | 3 |
| | Install and configure a testing framework | 3 |
| | Set up mocks for third-party services (Notion, Gemini, Google Search) | 15h |
| | Configure GitHub actions to run all relevant test suites on every push to main | 2h |
| | Write E2E tests for Use Cases related to '/api/autofill' | 20h |
| | Refactor client classes | 5h |
| | Rewite E2E tests for Use Cases related to '/api/autofill' based on changed use cases | 9h |
| **TOTAL** | | **176h** |