# Release the artifact that passed the checks

Trace one recent release from source revision through required checks, artifact storage, approvals and deployment. Identify which jobs can read secrets or change production. Keep untrusted pull request jobs separate from privileged deployment jobs. Reuse the project's release process rather than adding a second pipeline.

**Example.** Release 42 adds a nullable delivery-note field. Run the order tests and a migration check against an isolated database. Check that release 41 can still read and write orders after the migration. Build 42 once from the approved revision, record its artifact digest and promote that exact artifact through staging and production. Give each environment its own credentials and endpoints.

In staging, save a note on order 1001, reload it and read an older order with no note. A healthy process alone wouldn't catch a missing column. Block promotion if either check fails.

**Plan the return path before rollout.** Suppose the team's stop rule is more than 1% failed saves over five minutes. At 18 failures in 1,000 saves, halt rollout and restore the previous compatible artifact and settings under the team's approval policy. Keep the added column and existing notes. Verify save success and reconcile failed requests before replaying anything. If old code can't read new data, resolve that incompatibility before release; redeploying an old binary won't undo writes.
