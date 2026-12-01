# M2A2 Kilig Compatibility Checker rubric

These drafts describe how to award the rubric points already listed in the Canvas briefs. Use the source at the same revision used for the test grade. Record a short piece of evidence for each judgment and keep the test score as calculated. Add the raw test points and rubric points, then round the combined grade to the nearest whole point. Round an exact half point up. A failing test can help locate a part of the submission to inspect. The rubric judgment comes from the design or organization visible in that part.

## Rubric points

Read the compatibility functions and the submitted entry point. Look for three design choices covered by the brief.

1. The pair loop organizes the input, evaluation and match tally so the flow of one pair is easy to follow.
2. The overlap calculation has a recognizable place for case normalization and comparison, so the relation between the two lists is clear.
3. The scoring and match decisions have identifiable responsibilities. The driver uses the scoring and matching functions, or an equivalent separation, without maintaining a second copy of the same rules.

## Scoring levels
Apply the same published 10/7/4/1 scale to each activity. Count a design choice when the submitted code makes its responsibility and data flow clear enough to trace. Equivalent loops, collection operations and helper layouts qualify. A typo or isolated output error does not erase a design choice that is visible in the code.

| Points | Evidence |
| ---: | --- |
| 10 | All three design choices are clear in the submitted implementation. |
| 7 | Two choices are clear. The third is missing, duplicated across responsibilities, or difficult to trace. |
| 4 | One choice is clear. The other two responsibilities are incomplete or difficult to trace. |
| 1 | The submitted work provides no clear evidence of the three choices. This includes starter placeholders with no implemented design. |

A missing or inaccessible source remains held.
