# Paper Recommender · Discovery dashboard

This React prototype explores an onboarding flow for discovering papers. A reader chooses keywords, considers a sample upload and lands in a dashboard for inspecting results.

## A reader looking for one paper

Imagine a student who wants to learn how feedback affects programming practice. They select “feedback” and “programming,” then arrive at a list of papers. What should help them decide which result to open first?

| Screen | Question to ask |
|---|---|
| Onboarding | Are the reader's interests expressed in their own terms? |
| Upload step | Can they tell what would happen to a document? |
| Dashboard | Can they identify a useful paper and understand why it appears? |

The final question exposes a limitation of a static example. A paper that looks relevant might be present regardless of the keywords. Try two unrelated sets of interests and inspect the source of the rows before interpreting a change in layout as a ranking decision.

## Implementation

Start with [the onboarding stepper](src/layouts/HorizontalLinearStepper.js), follow [the route definitions](src/routes.js) and inspect [the paper table](src/views/TableList/TableList.js) alongside [the dashboard](src/views/Dashboard/Dashboard.js).

Use a compatible legacy Node environment. The checkout has a package manifest without a lockfile, so dependency resolution can vary. Inspect the sample paper rows before configuring a separate recommendation service.

## Run locally

```sh
npm install && npm start
```

## Prototype scope

The table demonstrates the intended reading interface using example content. Ranking quality and keyword attribution require a connected service and evaluation data. The UI builds on the Creative Tim dashboard under the [included license](LICENSE.md).

## What would justify a recommendation claim?

Use a fixed paper collection and a set of independently judged reading tasks. Compare a keyword baseline with any proposed ranking method using the same candidate set. Keep relevance judgments separate from interface feedback, such as whether readers can locate an abstract.
