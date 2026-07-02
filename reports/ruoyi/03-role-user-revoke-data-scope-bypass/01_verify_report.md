# Sanity Check Report

## Checked files
- `ruoyi-admin/src/main/java/com/ruoyi/web/controller/system/SysRoleController.java`
- `ruoyi-system/src/main/java/com/ruoyi/system/service/impl/SysRoleServiceImpl.java`
- `ruoyi-system/src/main/resources/mapper/system/SysUserRoleMapper.xml`

## Confirmed facts
- `cancelAuthUser` and `cancelAuthUserAll` are exposed under `@RequiresPermissions("system:role:edit")` and forward their inputs directly to `roleService.deleteAuthUser(...)` and `roleService.deleteAuthUsers(...)`.
- Those revoke handlers do not call `roleService.checkRoleDataScope(...)`.
- The symmetric grant handler `selectAuthUserAll` does call `roleService.checkRoleDataScope(roleId)` before inserting role-user mappings.
- The service layer delete methods directly delete `sys_user_role` rows through `userRoleMapper.deleteUserRoleInfo(...)` and `userRoleMapper.deleteUserRoleInfos(...)`.

## Contradicted or missing facts
- I did not find any compensating scope check in the revoke controller methods or in the service delete methods.
- The code does not show who receives `system:role:edit`; that part is external to the code path being verified.

## Trigger / precondition assessment
- The relevant trigger is an authenticated caller with `system:role:edit` access invoking the revoke endpoints under `/system/role/authUser/cancel` or `/system/role/authUser/cancelAll`.
- The grant path’s scope check makes the omission on revoke materially supported by the code structure.

## Residual uncertainty
- Practical reach depends on permission assignment policy, which is not established by these source files alone.
