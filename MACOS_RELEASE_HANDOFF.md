# macOS release and feature integration

Snapshot: 2026-11-12. Recheck GitHub and App Store Connect before taking release action.

**Update 2026-11-29 — the red `macOS App Store` runs are stale.** The
`macOS App Store` workflow (`.github/workflows/macos-appstore.yml`) failed on
2026-11-20 (runs at 18:42, 19:46 and 21:03 UTC) with `The bundle version must
be higher than the previously uploaded version`. Those runs tried to upload
2.3.2 build 19 again; build 19 was already uploaded on 2026-11-12 (below), so
that rejection is expected. The iOS 2.3.2+19 release succeeded on 2026-11-22.
Next steps:

1. Read-only: check the macOS 2.3.2 review state in App Store Connect
   (approved, rejected or still waiting). Do not re-run the workflow for
   build 19.
2. Any further macOS upload needs a higher build number: bump
   `pubspec.yaml` from `2.3.2+19` to at least `+20`, or a new marketing
   version if 2.3.2 is already live. iOS shares the number, and its build 19
   is used too.
3. Uploading and submitting are owner decisions: get explicit approval first.

Apple rejected macOS 2.3.1 build 16 because the installed name was Runner. The corrected build 17 is now **READY_FOR_SALE**, confirmed by the read-only [App Store audit](https://github.com/CrispStrobe/CrispChess/actions/runs/43232579031). Preserve bundle ID `com.crispstrobe.crispchess`. Apple has closed the 2.3.1 build train.

[PR #24](https://github.com/CrispStrobe/CrispChess/pull/24) was merged after the [release job](https://github.com/CrispStrobe/CrispChess/actions/runs/43233782365) validated the signed 2.3.2 build 19 package, installed it, passed English and German native launch checks, and uploaded it. The job then failed to submit because English and German What's New text was absent. The missing text was added and the existing empty submission was completed without re-uploading. A read-only App Store query confirmed macOS 2.3.2 build 19 is **WAITING_FOR_REVIEW**. Screenshots of both native windows were inspected. Review approval remains pending; recheck live state rather than assuming it was approved.

[PR #25](https://github.com/CrispStrobe/CrispChess/pull/25) contains the integrated review, training, downloads and accessibility work. The PR #24 native gate has passed. Reconcile with current main before pushing, preserve the CI concurrency configuration from main, verify the PR head and focused checks, then complete its review and merge. Do not re-upload build 19. The original main worktree contains substantial uncommitted changes and untracked files; preserve them when reconciling. The feature worktree is `/tmp/crispchess-features`; recreate it from the remote branch if the environment removes it.

The GitHub account has a full free-tier queue: do not add `ci:full` labels, dispatch full CI, or create placeholder PRs. Reuse existing runs, cancel superseded jobs, avoid unnecessary pushes, and use Kaggle for compute-heavy work. A GitHub-hosted Mac remains necessary for native macOS validation.

Final-review validation: 519 offline Flutter tests passed with 14 fixture-dependent skips; three Chromium download/cache/cancellation tests and 49 release-tool tests passed; two JavaScript bridge tests passed; and Dart analysis of `lib` found no errors or warnings (334 informational lints). The daily-practice and native download concurrency fixes have targeted tests. Full native macOS package and launch validation remains pending. See PR #25 for current results.

CrispASR upgrade assessment: the Kaggle voice comparison notebook (`crispchess-voice-version-compare`, private) compared the current 0.8.38 native library with 0.8.53 using Whisper base, the app's English prompt and unprompted German. Their top-three rankings and confidence margins were identical on 26 synthetic Piper clips: top choice was correct for 12/13 English and 8/13 German; 2 of 20 moves exceeding the app's 0.5 automatic-play threshold were wrong. A separate four-clip Kokoro sample ranked 0/4 first for both versions. These small synthetic samples do not establish real-world accuracy or macOS/iOS compatibility. Keep the existing pin until broader voice and target-platform tests justify an upgrade.
