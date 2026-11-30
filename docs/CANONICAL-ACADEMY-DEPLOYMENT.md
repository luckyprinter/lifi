# Canonical Academy publishing

The Academy's authoritative source is now proposed to live at https://github.com/luckyprinter/OpenVLC-Public/tree/main/docs/academy. This repository retains its historical website source; the replacement workflow builds the canonical checkout instead.

Production publication is intentionally manual: after the canonical implementation passes its review and is merged into main, run **Build and publish canonical OpenVLC Academy** from the main branch and supply the full approved commit SHA. The workflow requires that commit to be an ancestor of the canonical main branch and reruns source, unit, bundle, dependency, browser, accessibility, and performance checks. It assembles the existing `gh-pages` root in an ephemeral directory, replaces only `academy/`, compares checksums for all other files, and publishes the complete preserved site. The existing `gh-pages` branch is not rewritten.

The deployed Academy contains `academy/build-info.json`, which records the exact canonical commit. Check this after publication. GitHub Pages must be configured to use GitHub Actions, and the github-pages deployment environment must authorize the main branch. If the repository is still configured to deploy from a branch, do not change settings or publish until that is reviewed.

Pull requests only build and assemble a candidate; they never deploy. The hosted ChatGPT preview is separate and must be synchronized or clearly labeled. This PR does not publish or alter the live website.

## Updated production gates

The canonical Academy now requires `test:release` (guide, verified source reader, local progress, hardware and practice), plus existing browser, performance and two-theme accessibility gates. Publication verifies the generated `academy-release.json` commit matches the actual canonical checkout. The candidate PR still builds approved main; it does not publish the audit branch. GitHub Pages configuration and post-deploy production verification are separate release gates.
