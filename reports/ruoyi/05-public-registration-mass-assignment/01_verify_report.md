# Sanity Check

Checked files:
- `ruoyi-admin/src/main/java/com/ruoyi/web/controller/system/SysRegisterController.java`
- `ruoyi-common/src/main/java/com/ruoyi/common/core/controller/BaseController.java`
- `ruoyi-framework/src/main/java/com/ruoyi/framework/shiro/service/SysRegisterService.java`
- `ruoyi-system/src/main/java/com/ruoyi/system/service/impl/SysUserServiceImpl.java`
- `ruoyi-system/src/main/resources/mapper/system/SysUserMapper.xml`
- `ruoyi-admin/src/main/resources/static/ruoyi/register.js`

Confirmed facts:
- `POST /register` accepts a bound `SysUser user` and forwards it to `SysRegisterService.register(...)` after only checking the registration config flag.
- `BaseController` only registers a `Date` binder; it does not define any field allowlist or binding restrictions for `SysUser`.
- `SysRegisterService.register(...)` validates captcha, username, password, uniqueness, then overwrites only `pwdUpdateDate`, `userName`, `salt`, and `password` before calling `registerUser(...)`.
- `SysUserServiceImpl.registerUser(...)` only forces `userType` and then inserts the same object.
- `SysUserMapper.xml` conditionally persists optional columns including `deptId`, `userType`, `email`, `avatar`, `phonenumber`, `sex`, `status`, and `remark`.
- The browser registration script submits only `loginName`, `password`, and `validateCode`, so the extra fields are backend-bound rather than UI-exposed.

Trigger / precondition assessment:
- The public registration endpoint and object binding path exist as described.
- The persistence path for additional `SysUser` attributes exists as described.
- The analysis’s “no server-side allowlist” claim is supported by the checked code.

Residual uncertainty:
- None material for the factual check; the remaining question is impact, which is outside verification scope.
