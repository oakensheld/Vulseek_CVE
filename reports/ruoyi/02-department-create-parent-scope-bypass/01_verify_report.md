# Sanity Check

Result: `true`

The analysis is supported by the repository code:

- `ruoyi-admin/src/main/java/com/ruoyi/web/controller/system/SysDeptController.java:62-66` rewrites `parentId` to the caller's own department for non-admins in the GET add flow.
- `ruoyi-admin/src/main/java/com/ruoyi/web/controller/system/SysDeptController.java:77-84` handles `POST /system/dept/add` without calling `checkDeptDataScope`, then forwards the submitted `SysDept` to `deptService.insertDept(dept)`.
- `ruoyi-system/src/main/java/com/ruoyi/system/service/impl/SysDeptServiceImpl.java:193-202` trusts `dept.getParentId()` to load the parent record and derive `ancestors` before insert.
- `ruoyi-admin/src/main/java/com/ruoyi/web/controller/system/SysDeptController.java:94,114,161` shows `checkDeptDataScope` is used for edit and remove, so the create path is the inconsistent branch.

The core code-level claim and the data flow from request `parentId` into persisted department lineage are both present.
