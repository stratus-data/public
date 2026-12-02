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

The inputs sit in their own block below the confusion matrix. The **Threshold** and **Plotted metrics** controls sit in two tabs below the inputs. On large screens, the charts fit the window and the left column scrolls on its own.

The **Threshold** tab suggests a threshold with one of five strategies from tutorial Part 5:

- **Lowest total cost.** Enter the cost of each error type. A small chart shows the total cost at every threshold. The ROC chart shows the equal-cost line.
- **Recall target.** Catch at least a set share of positives.
- **False negative rate limit.** Miss no more than a set share of positives.
- **False positive rate limit.** Flag no more than a set share of negatives.
- **Capacity limit.** Flag no more than a set number of cases.

A green dashed line marks the suggestion on each chart. Turn off **Show the suggestion on the charts** to hide these marks. Click **Apply** to move the threshold there.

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
