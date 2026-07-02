# Vulseek CVE Candidate Reports

This repository stores Vulseek verification reports for RuoYi security findings.

Source review date: 2026-07-02

## RuoYi reports

The current batch contains the first five CVE-likely categories selected from the RuoYi `vulfind` review:

1. `reports/ruoyi/01-druid-console-default-exposure/`
   - Druid console enabled by default with no IP allowlist and default credentials.
2. `reports/ruoyi/02-department-create-parent-scope-bypass/`
   - Department create flow does not revalidate submitted parent department data scope.
3. `reports/ruoyi/03-role-user-revoke-data-scope-bypass/`
   - Role-user revoke endpoints skip role data-scope validation.
4. `reports/ruoyi/04-menu-icon-stored-xss/`
   - Menu icon is rendered into an HTML attribute without attribute-safe encoding.
5. `reports/ruoyi/04-dictionary-tree-stored-xss/`
   - Dictionary tree labels render persisted dictionary content as HTML.
6. `reports/ruoyi/05-public-registration-mass-assignment/`
   - Public registration binds and persists extra `SysUser` fields without a server-side allowlist.

Each report directory contains:

- `01_verify_report.md`: the full Vulseek verification report.
- `candidate.json`: the original candidate input.
- `output.json`: the verification output summary.
