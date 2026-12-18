# Lessons from reviewed fixes

Each lesson came from fixes that reviewers closed, reverted or saw graded a loss. Apply them while you verify and fix rows. They are added and pruned automatically, one small change per week.
- **Re-verify the row and master right before pushing, and again if the PR stalls.** While you work, the same change can land on master or the row can be withdrawn; fetch the row and check current master and freshly merged PRs before pushing, and if the work is already done or the row is gone, close out as already_done or dismissed with that evidence instead of opening or leaving the PR.
- **Measure the expected gain before shipping, not only the defect.** For a snippet rewrite, compare the page's CTR with the expected CTR for its position and check whether its search visitors convert; for a speed change, compare production builds with and without the change. When the measured gain is nil or negative, dismiss the row or drop the change.
