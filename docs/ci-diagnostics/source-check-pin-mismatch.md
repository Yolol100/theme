# CI diagnostic: source check action pin mismatch

- Observed workflow run: https://github.com/Yolol100/theme/actions/runs/50239880385
- Failed job: `source` (job 154949660767).
- Failed step: Static and security regression tests.
- Failed test: `test_ci_actions_use_pinned_node24_versions`.
- Assertion expected `actions/setup-python@83679a892e2d95755f2dac6acb0bfd1e9ac5d548`.
- The failing run used `actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0` in the tested workflow.
- The current default-branch workflow files `.github/workflows/ci.yml` and `.github/workflows/wordpress-runtime.yml` both use the expected `83679a...` pin.

## Decision required

The failing check is associated with the open Dependabot update PR #14. Review the exact action version and commit SHA proposed by that PR, then update the pin assertion and all workflow references together if the new pin is approved. Do not weaken the pin test or change the default branch merely to make the old PR pass. No workflow or test source was changed in this diagnostic PR.
