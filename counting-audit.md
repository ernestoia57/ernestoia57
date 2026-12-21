# When a correct count hides a missed part

**Object detection · Synthetic example · Ernesto Isidro**

A camera sees five parts. The detector reports five. Would that be enough to pass inspection?

| Frame 04 | Part 1 | Part 2 | Part 3 | Part 4 | Part 5 | Total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Labeled parts | 1 | 1 | 1 | 1 | 1 | 5 |
| Detections | 1 | **2** | 1 | **0** | 1 | 5 |

The detector counts the second part twice and misses the fourth. A check on totals alone would pass this frame. Matching boxes to individual parts reveals both errors.

## Should we raise the confidence threshold?

I compared two settings on the same 20 synthetic frames containing 100 labeled parts. At 0.50, four of the six extra boxes are duplicates. The other two do not match any part.

| Metric | Confidence ≥ 0.50 | Confidence ≥ 0.70 |
| --- | ---: | ---: |
| Predicted boxes | 96 | 90 |
| Correctly matched parts | 90 | 90 |
| Extra boxes | 6 | 0 |
| Missed parts | 10 | 10 |
| Precision | 93.75% | 100% |
| Recall | 90% | 90% |
| Mean absolute count error per frame | 0.70 | 0.50 |
| Shortfall across all frames | 4 parts | 10 parts |

**Raising the threshold removes all six extra boxes in this example. It recovers none of the ten missed parts.** The average error per frame drops, yet the overall shortfall grows because the extra boxes had offset some of the misses.

For an inspection system where a missed part is costly, I would review the ten misses by object size, visibility and image quality. I would then test any changes on a separate set of representative labeled images.

## How the audit works

For each frame, I process predictions from highest to lowest confidence. Each prediction can match one available label with an intersection over union of at least 0.50. I choose the highest overlap. A prediction that only qualifies for a label already matched counts as a duplicate. Unmatched labels count as misses.

The labels and predictions are simulated for one object class. These results illustrate the analysis and cannot establish the performance of a deployed model.

[Ernesto Isidro](https://github.com/ernestoia57) · [Contact on LinkedIn](https://www.linkedin.com/in/eisidro/)
