# Political Ad Transparency Desk

## One-sentence benefit

Helps organisations publish clear information about political advertisements, sponsors and targeting.

## Live demo

[Watch the product demo](docs/demo.webm)

## Screenshots

![Political advertising workspace](docs/screenshot.png)

## Main features

- See political advertising notices in one place.
- Search by campaign, sponsor, owner or status.
- Add a transparency notice.
- Move notices through review and approval.
- Open a simple guidance page.

## Technology used

Vue runs the screens and Spring Boot runs the shared service. The project uses TypeScript and Java.

## Installation instructions

Install Java 21, Maven and Node.js. Run `cd backend && mvn spring-boot:run` in one terminal. Run `npm ci && npm run dev` in another.

## Commercial licensing/contact

For commercial use or collaboration, contact Amitesh2022 through the GitHub profile.

## Business problem and users

People need to know who paid for political advertising and why they received it. This product helps campaign teams, platforms and public reviewers prepare clear notices.

## Key workflows

Review notices, search for a campaign, add sponsor information, assign a responsible team and approve a notice for publication.

## Vue highlights

Vue provides smooth page changes, shared information, quick search and clear status updates. Automated checks cover the main information store.

## Java backend highlights

The Java service lists, searches, creates and updates notices. It checks incoming information, returns clear errors and provides a health check.

## Architecture and state flow

The browser asks the Java service for notice information. After a user adds or updates a notice, the service saves it and the screen refreshes.

## Accessibility and responsive behaviour

Navigation, fields and buttons work with a keyboard. Status is also shown in words, and the layout adapts to phones and tablets.

## Verification commands

`npm test`, `npm run build`, and `cd backend && mvn test package`.

## Project structure

`src` contains the Vue product, `backend` contains the Java service, and `docs` contains the screenshot and demo.

## Tradeoffs

The project uses example campaigns and in-memory information. A live product would connect to official notice and identity services.

## Roadmap

Add public notice pages, translations, sponsor verification and an export for oversight teams.
