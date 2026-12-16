# Paper Recommender • Discovery dashboard

This React prototype explores an onboarding flow for discovering papers. A reader chooses keywords, considers a sample upload and lands in a dashboard for inspecting results.

## How it works

Start with [the onboarding stepper](src/layouts/HorizontalLinearStepper.js), follow [the route definitions](src/routes.js) and inspect [the paper table](src/views/TableList/TableList.js) alongside [the dashboard](src/views/Dashboard/Dashboard.js).

Use a compatible legacy Node environment. The checkout has a package manifest without a lockfile, so dependency resolution can vary. Inspect the sample paper rows before configuring a separate recommendation service.

## Local setup

```sh
npm install && npm start
```

## What you can inspect

The table demonstrates the intended reading interface using example content. Ranking quality and keyword attribution require a connected service and evaluation data. The UI builds on the Creative Tim dashboard under the [included license](LICENSE.md).

Local verification covered syntax in 51 JavaScript or TypeScript files. The command above is a setup path. A complete application build remains unverified.
