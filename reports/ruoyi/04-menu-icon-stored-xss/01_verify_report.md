# Sanity Check

Checked files:
- `ruoyi-admin/src/main/resources/templates/system/menu/menu.html`
- `ruoyi-admin/src/main/resources/static/ajax/libs/bootstrap-table/extensions/tree/bootstrap-table-tree.js`
- `ruoyi-admin/src/main/java/com/ruoyi/web/controller/system/SysMenuController.java`
- `ruoyi-common/src/main/java/com/ruoyi/common/core/domain/entity/SysMenu.java`
- `ruoyi-common/src/main/java/com/ruoyi/common/xss/XssFilter.java`
- `ruoyi-common/src/main/java/com/ruoyi/common/xss/XssHttpServletRequestWrapper.java`
- `ruoyi-common/src/main/java/com/ruoyi/common/utils/html/EscapeUtil.java`

Confirmed facts:
- `menu.html` builds the tree-label HTML with `'<i class="' + row.icon + '"></i> ...'`.
- The tree-table renderer injects formatter output with `.html(...)`, so the formatter string is parsed as HTML.
- `SysMenuController.addSave(...)` and `editSave(...)` persist `SysMenu` objects directly after validation and a name-uniqueness check.
- `SysMenu` stores `icon` as a normal field with no validation annotation or allowlist.
- The XSS request wrapper cleans values by stripping HTML tags, but it does not perform context-aware HTML-attribute encoding.

Trigger / precondition assessment:
- Authenticated menu editors can store a crafted `icon` value through the menu CRUD path.
- The stored value is later rendered into an HTML attribute in the menu tree UI without output encoding.

Residual uncertainty:
- The menu icon picker may encourage normal icon values, but the server-side path still accepts arbitrary `icon` strings and the render sink remains present.
