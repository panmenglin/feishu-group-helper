# 飞书群管理使用示例

## 群信息文件

每个 agent 的群信息存储在自己的 workspace 下：
- Main: `~/openclaw/workspace/feishu-groups.json`
- Maxwell: `~/openclaw/agents/maxwell/feishu-groups.json`

首次使用会自动创建 `feishu-groups.json`

```json
{
  "groups": {},
  "updated_at": "2026-03-17T00:00:00Z"
}
```

## 场景示例

### 场景1：记录新群

当 bot 被加入群时，调用：

```javascript
const { addGroup } = require('./scripts/groupManager.js');

const result = addGroup('oc_5055027af4b7fc05e071ae2893b1edb7', 'GoGoGo', 5);
// 返回: { success: true, group: { chat_id: ..., name: ..., status: 'active', ... } }
```

### 场景2：查找群发送消息

```javascript
const { findGroupByName, isInGroup } = require('./scripts/groupManager.js');

// 用户说"发送到 GoGoGo 群"
const group = findGroupByName('GoGoGo');

if (group) {
  if (isInGroup(group.chat_id)) {
    // 使用 feishu 发送消息到群
    // feishu_chat or message
  }
} else {
  // 告诉用户找不到这个群
}
```

### 场景3：用户没说群名

```javascript
const { getActiveGroups } = require('./scripts/groupManager.js');

const groups = getActiveGroups();
// 返回活跃群列表
// [
//   { chat_id: 'oc_xxx', name: 'GoGoGo' },
//   { chat_id: 'oc_yyy', name: 'Test群' }
// ]
```

### 场景4：移除群

```javascript
const { removeGroup } = require('./scripts/groupManager.js');

const result = removeGroup('oc_5055027af4b7fc05e071ae2893b1edb7');
// 返回: { success: true, group: { ..., status: 'removed', removed_at: ... } }
```

### 场景5：查看所有群

```javascript
const { listAllGroups } = require('./scripts/groupManager.js');

const all = listAllGroups();
// 返回: { active: [...], removed: [...], total: 5 }

// 活跃群
const active = all.active;

// 已移除群
const removed = all.removed;
```

### 场景6：从飞书同步群信息

```javascript
const { syncGroupsFromFeishu } = require('./scripts/groupManager.js');

// 先调用飞书 API 获取群列表（需要飞书支持）
// 然后同步到本地文件
const result = syncGroupsFromFeishu([
  { chat_id: 'oc_xxx', name: '群1', member_count: 10 },
  { chat_id: 'oc_yyy', name: '群2', member_count: 5 }
]);
```

### 场景7：清理旧记录

```javascript
const { cleanupOldGroups } = require('./scripts/groupManager.js');

const removedCount = cleanupOldGroups(30);
// 清理超过 30 天的已移除群记录
```

## 与飞书 API 配合

### 获取群信息

```javascript
feishu_chat({
  action: 'info',
  chat_id: 'oc_xxx'
})
// 返回: { chat_id, name, owner_id, ... }
```

### 获取群成员

```javascript
feishu_chat({
  action: 'members',
  chat_id: 'oc_xxx'
})
// 返回成员列表
```

### 发送群消息

```javascript
message({
  action: 'send',
  channel: 'feishu',
  target: 'chat:oc_xxx',
  message: '内容'
})
```
