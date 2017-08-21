#### Use Case
You track some frames in a project. As you scroll through the results, you take note of frames where the tracker performs poorly. You would like to add these "bad frames" to the training data, with manually corrected labels, so that the tracker can learn and improve its performance on similar frames.

A related use case occurs when it is not CPR, but some external tracker that generates the tracking results. In this case, the only difference is that i) the tracking results have been generated externally and imported to your project, and ii) any labels you create will be exported back to the tracker for retraining. Otherwise, the main browse-and-correct workflow is the same.

#### Functional Spec
1. Frames are tracked in a project (or tracking results are imported).
2. When browsing the results, poor tracking performance is noted and you decide to augment the training data near/at some of these bad frames.
3. Switch into "Error Correction Mode". 
4. In this mode, when scrolling frames:
   * foo
