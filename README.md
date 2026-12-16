# ci-fixture-shell

Persistent CI fixture of BehindTheMusicTree/github-config (issue #216): CI profile `shell`, merge profile `single`.

Used by the rule and CI-policy tests. Its contents stay inert: no workflow, ruleset, secret or dependency is added here.
Tests may push a branch or open a pull request, and must delete them afterwards. No organization rule may target this
repository outside those tests. The fixture is renewed or deleted through its owning issue (`fixture-repos.json`).
