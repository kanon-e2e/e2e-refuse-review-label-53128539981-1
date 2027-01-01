# refuse-review-label

A scenario repository of the Kanon e2e harness: a gate refusal (Kanon plan 0012 step E12), at
Kanon `candidate-v0.46.0`, in `kanon-e2e/e2e-refuse-review-label-53128539981-1`. The harness installed Kanon's `review` feature here,
labelled a pull request `review:please` as an App outside the App register, checked that the
review lane started nothing, and deletes the repository.
