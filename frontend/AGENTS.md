# Feedback website

This directory has no application scaffold yet. No framework, package manager, or build command has been selected. When setting up the frontend, document the chosen tooling and verified development, test, and build commands here and in the root README.

## Feedback flow

- Check the API's [development OpenAPI document](http://localhost:5182/openapi/v1.json) for routes and payloads. See [backend setup](../backend/AGENTS.md) to run it locally. Keep mock responses clearly separate from live submissions.
- Use visible labels, keyboard-accessible controls, and validation messages associated with their fields.
- Preserve the draft on submission failure, prevent duplicate submissions while waiting, and show success only after the API confirms it.
- Keep feedback text out of URLs, browser logs, and analytics.

When changing the form, check keyboard navigation and a narrow mobile viewport. Exercise validation, successful submission, and retry after a failed request.
