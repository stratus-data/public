# Binary Classification Metrics

An interactive app and tutorial about how classification metrics relate to model scores.

## Contents

| File | Description |
| --- | --- |
| [app.html](app.html) | Classification Metrics app. |
| [tutorial/](tutorial/) | Six-part tutorial and a capstone lab. |
| [test-data.csv](test-data.csv) | Sample file to try in the app's Upload data mode. |

## The app

The app has two modes:

- **Simulation.** Set the score distributions for each class with sliders.
- **Upload data.** Load a CSV file with a numeric score column and a two-value class column.

In both modes, drag the threshold line to see how the results change. The app shows:

- Confusion matrix
- Score distributions
- ROC curve
- Precision-recall curve
- Metrics by threshold

## The tutorial

Start at [tutorial/](tutorial/), which redirects to Part 1.

1. [Classification errors](tutorial/tutorial-part-1-errors.html)
2. [Metrics and the confusion matrix](tutorial/tutorial-part-2-metrics.html)
3. [Scores, thresholds, and the snapshot](tutorial/tutorial-part-3-thresholds.html)
4. [Curves: ROC and precision-recall](tutorial/tutorial-part-4-curves.html)
5. [Choosing a threshold](tutorial/tutorial-part-5-threshold.html)
6. [Building a better classifier](tutorial/tutorial-part-6-better-classifier.html)
7. [Capstone: Guided lab](tutorial/tutorial-capstone-lab.html)

Each part links to the app. Parts 1 to 5 and the capstone lab offer downloadable CSV files that load into the app.

## Running locally

Open [app.html](app.html) or any tutorial page directly in a browser.

A static file server also works. Serve the repo from its root. Then `tutorial/` loads Part 1 automatically.

## Notes

- All links are relative.
- Charts are drawn as inline SVG. Google Fonts load from a CDN.
- The tutorial's CSV downloads use the `sonar_score,animal` format that the app accepts.
