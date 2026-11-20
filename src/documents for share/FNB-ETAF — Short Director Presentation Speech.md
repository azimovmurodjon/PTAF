# FNB-ETAF — Short Director Presentation Speech

**Presenter:** Murodjon Azimov  
**Presentation:** 2026 Delivery Review and 2027 Roadmap  
**Length:** Approximately 4 minutes at a relaxed pace.

Read the paragraphs aloud. The headings are slide-change cues, not part of the speech. Pause briefly between slides.

## Slide 1 — Introduction

Good morning, and thank you for your time.

FNB-ETAF is our shared test automation framework. It helps teams reuse tests, reduce manual work, and produce consistent evidence.

I’ll explain what we completed in 2026, our current coverage, and our priorities for 2027.

## Slide 2 — How the framework works

The process starts with a business requirement.

Our QA team turns that requirement into a clear test, using shared steps, approved data, and application settings.

The framework runs the test and creates reports. This gives teams a consistent process without rebuilding everything for each project.

## Slide 3 — Mobile automation

Our Android automation connection is complete.

We’re ready to start building banking-app tests once we receive an approved test APK, which is the Android application file.

Next, we plan to connect iOS through Xcode simulators by the end of Q1 2027.

## Slide 4 — Service performance testing

We’ve added service-level performance testing.

It sends multiple requests to application services without opening a browser.

We can measure response times, errors, and throughput under an approved workload. This helps us identify performance issues before release.

## Slide 5 — UI performance testing

UI performance testing checks the customer journey through real browsers.

Multiple users run the same journey together, rather than one after another.

We measure journey times and errors. The number of users depends on our machine capacity and the approved test environment.

## Slide 6 — AI-assisted test generation

GitHub Copilot now supports UI test generation on the tester’s laptop.

The tester describes a journey. Copilot uses existing framework steps and settings to draft a test.

The tester reviews and runs it. This is governed draft generation, not permission to change the protected core framework.

## Slide 7 — Coverage and estimated savings

Across seven projects, we’ve automated 9,793 of 11,243 test cases. That gives us 87.1 percent coverage.

We estimate about 734 hours saved per regression cycle, a 67.2 percent effort reduction.

Oppiq’s timing uses a weighted estimate from existing projects. These are estimates, not measured savings, and exclude framework build and maintenance.

## Slide 8 — Progress against the original plan

In 2026, we added service performance, UI performance, the Android connection, and UI-focused AI test generation.

UI test generation arrived two quarters ahead of the original plan.

Android still needs the test application. iOS and ADO integration remain part of our next phase.

## Slide 9 — Our next priorities

Our next priorities are to extend mobile coverage, expand AI test generation, and connect tests to business requirements.

The ADO plan replaces the earlier Jira Xray proposal.

The goal is a clearer connection between each requirement, its tests, and the resulting evidence.

## Slide 10 — 2027 roadmap and closing

Our 2027 roadmap has four stages: iOS in Q1; AI generation for API, performance, and PDF tests in Q2; ADO story links in Q3; and traceability in Q4.

Q2 through Q4 remain proposals requiring approval.

Our focus is practical progress, with human review and clear evidence. Thank you. I’m happy to take questions.
