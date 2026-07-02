# Sanity Check

Result: `true`

The candidate’s core facts are present in the repository:

- `ruoyi-admin/src/main/resources/application.yml:62` activates the `druid` profile by default.
- `ruoyi-admin/src/main/resources/application-druid.yml:44-51` enables `statViewServlet`, leaves `allow` blank, maps it to `/druid/*`, and checks in `ruoyi` / `123456` console credentials.
- `ruoyi-admin/src/main/resources/application-druid.yml:59-61` sets `wall.config.multi-statement-allow: true`.
- `ruoyi-framework/src/main/java/com/ruoyi/framework/config/ShiroConfig.java:342` applies the authenticated catch-all filter chain without a `/druid/*` exception.

This is enough to support the analysis summary about a repository-default Druid console exposure path. I did not verify any external deployment overrides.
