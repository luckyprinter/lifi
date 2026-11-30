# Canonical Academy publishing

The Academy's authoritative source is now proposed to live at https://github.com/luckyprinter/OpenVLC-Public/tree/main/docs/academy. This repository retains its historical website source; the replacement workflow builds the canonical checkout instead.

Production publication is intentionally manual: after the canonical implementation passes its review and is merged into main, run **Build and publish canonical OpenVLC Academy** from the main branch and supply the full approved commit SHA. The workflow requires that commit to be an ancestor of the canonical main branch and reruns source, unit, bundle, dependency, browser, accessibility, and performance checks. It assembles the existing `gh-pages` root in an ephemeral directory, replaces only `academy/`, compares checksums for all other files, and publishes the complete preserved site. The existing `gh-pages` branch is not rewritten.

The deployed Academy contains `academy/build-info.json`, which records the exact canonical commit. Check this after publication. GitHub Pages must be configured to use GitHub Actions, and the github-pages deployment environment must authorize the main branch. If the repository is still configured to deploy from a branch, do not change settings or publish until that is reviewed.

Pull requests only build and assemble a candidate; they never deploy. The hosted ChatGPT preview is separate and must be synchronized or clearly labeled. This PR does not publish or alter the live website.

## Updated production gates

The canonical Academy now requires `test:release` (guide, verified source reader, local progress, hardware and practice), plus existing browser, performance and two-theme accessibility gates. Publication verifies the generated `academy-release.json` commit matches the actual canonical checkout. The candidate PR builds the exact immutable review revision below and runs the full release suite; it never publishes the audit branch. Production dispatch separately requires an approved commit that is an ancestor of canonical main. GitHub Pages configuration and post-deploy production verification are separate release gates.

## Final review handoff — 2026-11-30

- Reviewed website: https://openvlc-academy-review.vercel.app/
- Exact hosted source: `1775566f329c671e2eedfa0578bd0e1f6def5435` (https://github.com/luckyprinter/OpenVLC-Public/commit/1775566f329c671e2eedfa0578bd0e1f6def5435).
- Canonical draft PR: https://github.com/luckyprinter/OpenVLC-Public/pull/20; verified branch head `fa99fb1af39620392a7275410b807376d6e151a2` adds hosted audit tests to that source.
- Candidate publisher PR: https://github.com/luckyprinter/lifi/pull/17. Both PRs remain drafts pending approval.
- Build evidence: https://github.com/luckyprinter/OpenVLC-Public/actions/runs/46357967184 (35 unit tests, 148 axe states with zero violations, 299 source references, 40 annotated excerpts, 139 revision comparison entries, 31 generated files).
- Latest branch build: https://github.com/luckyprinter/OpenVLC-Public/actions/runs/46358523173 (same source counts and passing gates).
- Hosted review: https://github.com/luckyprinter/OpenVLC-Public/actions/runs/46358523279 (91/91 checks, 14 accessibility scans, no reported browser/network errors or clipped controls; all 31 manifest-listed files verified).
- Controlled lab measurements for reviewed source: desktop/mobile LCP 128/1400 ms, CLS 0, scripted pointer-to-render median 30.3/25.8 ms. These are not field Core Web Vitals.
- Original public `gh-pages` revision observed unchanged: `38d804d0cd0113cc9fe309aa3958252b730e6df8`.

The canonical build inventory is verified immediately after copying it into the assembled site. The publisher adds `academy/build-info.json` separately as deployment metadata after that check; it is not a canonical build-manifest entry. Check both commit fields after publication. The inventory is not a cryptographic signature.

### Approval and publication sequence

1. Review the hosted website and evidence. Obtain independent learner and real assistive-technology results using the canonical `docs/academy/docs/INDEPENDENT-REVIEW.md` worksheet. Record field performance and complete newer-source teaching review; do not mislabel modeled signals as measured hardware data.
2. Approve and merge canonical PR #20 and publisher PR #17. Record the actual merged canonical main SHA; do not assume the review SHA is the merge SHA.
3. Verify GitHub Pages is configured for Actions and the deployment environment authorizes main. From publisher main, manually dispatch the workflow with the approved canonical main SHA. Publication must not proceed on a failed gate.
4. Verify the public `/lifi/academy/` site, its two provenance manifests, every inventory-listed asset, navigation and static guide, and preserved unrelated root files. Record actual results before claiming production acceptance.

Provisional project assessment: 98/100, not a certification. The existing automated suites pass; independent learner testing, manual screen-reader/browser zoom testing, field performance, complete newer-source pedagogical review and actual approved production publication are not evidenced as complete. Agency Agents definitions were used as review criteria, not claimed as separately executed agents. No production release was performed during this handoff.
