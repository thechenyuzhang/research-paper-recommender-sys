# Paper Recommender · Can I trust the match?

I wanted a reader scanning machine learning papers to understand why one might deserve a closer look. The React dashboard puts the keyword and abstract beside each title. Its two sample rows show how easily a convincing layout can hide a data error.

## Read across the rows

| Title in [the table](src/views/TableList/TableList.js#L57-L82) | Matched keyword | What the attached abstract describes |
|---|---|---|
| Imputer | Neural Network | Neural Additive Models and interpretability |
| Neural Additive Models | Neural Network | Imputer and sequence generation |

The abstracts are paired with the opposite titles. Both rows have the same broad keyword, so that label gives the reader little help catching the mismatch. I would tie each title, abstract and author list to one stable paper identifier before evaluating relevance.

The [onboarding flow](src/layouts/HorizontalLinearStepper.js) asks for keywords and a sample paper, then offers account creation. [The dashboard](src/views/Dashboard/Dashboard.js) links to `/admin/recommendation`. Its [route](src/routes.js) renders a hard-coded table. This version demonstrates the reading interface. A ranking study would require a fixed collection, judged queries and an actual scoring service.

<details>
<summary>Local setup and dashboard credit</summary>

```sh
npm install && npm start
```

Use a compatible legacy Node environment. This snapshot has a package manifest without a lockfile, so dependency resolution can vary. Inspect the sample rows without uploading private papers.

The UI builds on the Creative Tim dashboard under the [included license](LICENSE.md).

</details>
