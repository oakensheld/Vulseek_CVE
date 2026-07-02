# Sanity Check

Checked files:
- `ruoyi-system/src/main/java/com/ruoyi/system/service/impl/SysDictTypeServiceImpl.java`
- `ruoyi-admin/src/main/java/com/ruoyi/web/controller/system/SysDictTypeController.java`
- `ruoyi-common/src/main/java/com/ruoyi/common/core/domain/entity/SysDictType.java`
- `ruoyi-admin/src/main/resources/static/ruoyi/js/ry-ui.js`

Confirmed facts:
- `SysDictTypeServiceImpl.selectDictTree(...)` builds `Ztree` nodes from persisted dictionary rows and assigns `transDictName(dict)` to the node name.
- `transDictName(...)` concatenates `dictName` and `dictType` directly into a string containing `&nbsp;` markup with no escaping.
- `SysDictTypeController.treeData()` returns the tree list from `selectDictTree(new SysDictType())` to the browser.
- The shared tree wrapper sets `view.nameIsHTML = true`, so node names are treated as HTML by the zTree consumer.
- `SysDictType` constrains `dictType` with a regex pattern, while `dictName` is only length-checked, making `dictName` the practical injection source.

Trigger / precondition assessment:
- The end-to-end flow exists: authenticated dict-type data is stored in the database, returned by `/system/dict/treeData`, and rendered by the client tree widget as HTML.
- No server-side escaping or encoding appears in the helper or controller path.

Residual uncertainty:
- None material for the factual check; security impact is outside this stage.
