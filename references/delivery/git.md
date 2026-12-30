# Keep commits and pull requests focused

Check the intended base branch, contribution guide, recent subjects and pull request template. Distinguish work already staged, unstaged edits and new files before changing anything. Permission to edit isn't permission to commit, push or rewrite history.

**Example.** Issue 184 says cancelled lines inflate invoice totals. The same file contains someone's unfinished change to tax rounding. Keep the cancellation rule and its regression case together. Select only the relevant hunks and review the entire staged difference, including new files. If someone else's work is already staged, don't commit it or unstage it for them. Use the project's isolated workflow or stop before committing if the changes can't be separated safely.

A useful subject is **Exclude cancelled lines from invoice totals**. Explain in the pull request that order 1001 with Rp20,000 active and Rp5,000 cancelled previously showed Rp25,000 and should show Rp20,000. State whether previously issued invoices are affected. Don't mix in formatting or a historical data correction.

**Check what reviewers will get.** Compare the proposed change against the target branch. A passing local test may depend on an untracked fixture. Confirm that the proposed snapshot includes every required fixture but no local settings or secrets. Report which checks ran on that snapshot and which remain unverified.
