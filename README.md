# feishu-group-helper

[English](#english) | [中文](#中文)

---

## English

### Description

Feishu (飞书) group management Skill for OpenClaw. Used to maintain group information, handle group events, and send group messages.

### Features

1. **Group Information Maintenance** - Store group info in JSON file
2. **Record New Groups** - Add groups when bot joins
3. **Update Group Info** - Mark groups as removed when bot leaves
4. **Send Group Messages** - Send messages to specified groups
5. **View Group Info** - List all active/removed groups

### Installation

```bash
# Copy to your OpenClaw skills directory
cp -r feishu-group-helper ~/openclaw/workspace/skills/
```

### Quick Start

```javascript
const { addGroup, removeGroup, getActiveGroups, findGroupByName, isInGroup, listAllGroups } = require('./scripts/groupManager.js');

// Set custom path (optional)
// setGroupsFilePath('/custom/path/feishu-groups.json');

// Add a group
addGroup('oc_xxx', 'Group Name', 10);

// Find group by name
const group = findGroupByName('Group Name');

// Check if in group
if (isInGroup('oc_xxx')) {
  // Send message via feishu
}

// Get all active groups
const activeGroups = getActiveGroups();

// List all groups
const all = listAllGroups();
// all.active - active groups
// all.removed - removed groups

// Remove a group
removeGroup('oc_xxx');
```

### Group Info File

Default path: `{workspace}/feishu-groups.json`

Format:
```json
{
  "groups": {
    "oc_xxx": {
      "chat_id": "oc_xxx",
      "name": "Group Name",
      "member_count": 10,
      "added_at": "2026-01-01T00:00:00Z",
      "removed_at": null,
      "status": "active"
    }
  }
}
```

### API Reference

| Function | Description | Parameters |
|----------|-------------|------------|
| `setGroupsFilePath(path)` | Set custom file path | path: string |
| `addGroup(chatId, name, memberCount)` | Add/update group | chatId, name, memberCount, customPath? |
| `removeGroup(chatId)` | Mark group as removed | chatId, customPath? |
| `findGroupByName(name)` | Find group by name | name, customPath? |
| `getActiveGroups()` | Get all active groups | customPath? |
| `isInGroup(chatId)` | Check if in group | chatId, customPath? |
| `listAllGroups()` | List all groups | customPath? |
| `cleanupOldGroups(days)` | Clean old removed groups | days, customPath? |

### Integration with Feishu

```javascript
// Get group info
feishu_chat({
  action: 'info',
  chat_id: 'oc_xxx'
});

// Send group message
message({
  action: 'send',
  channel: 'feishu',
  target: 'chat:oc_xxx',
  message: 'Hello!'
});
```

### Required Feishu Permissions

**Currently Available:**
| Permission | Description |
|------------|-------------|
| `im:chat` | Group chat management |
| `im:chat.members:bot_access` | Group member list |
| `im:message:send_as_bot` | Send messages |
| `im:message.group_msg` | Receive group messages |

**For Event Listening (Upgrade Required):**
| Permission | Description |
|------------|-------------|
| `im:chat.memberbot.created` | Bot added to group |
| `im:chat.memberbot.deleted` | Bot removed from group |

**Check permissions:**
```javascript
feishu_app_scopes()
```

---

## 中文

### 描述

飞书群管理 Skill，用于 OpenClaw。用于维护群信息、处理群事件、发送群消息。

### 功能

1. **群信息维护** - 在 JSON 文件中存储群信息
2. **记录新群** - 当 bot 加入群时添加
3. **更新群信息** - 当 bot 移出群时标记
4. **发送群消息** - 向指定群发送消息
5. **查看群信息** - 列出所有活跃/已移除的群

### 安装

```bash
# 复制到你的 OpenClaw skills 目录
cp -r feishu-group-helper ~/openclaw/workspace/skills/
```

### 快速开始

```javascript
const { addGroup, removeGroup, getActiveGroups, findGroupByName, isInGroup, listAllGroups } = require('./scripts/groupManager.js');

// 设置自定义路径（可选）
// setGroupsFilePath('/自定义路径/feishu-groups.json');

// 添加群
addGroup('oc_xxx', '群名称', 10);

// 根据名称查找群
const group = findGroupByName('群名称');

// 检查是否在群里
if (isInGroup('oc_xxx')) {
  // 通过飞书发送消息
}

// 获取所有活跃群
const activeGroups = getActiveGroups();

// 列出所有群
const all = listAllGroups();
// all.active - 活跃群
// all.removed - 已移除群

// 移除群
removeGroup('oc_xxx');
```

### 群信息文件

默认路径：`{workspace}/feishu-groups.json`

格式：
```json
{
  "groups": {
    "oc_xxx": {
      "chat_id": "oc_xxx",
      "name": "群名称",
      "member_count": 10,
      "added_at": "2026-01-01T00:00:00Z",
      "removed_at": null,
      "status": "active"
    }
  }
}
```

### API 参考

| 函数 | 说明 | 参数 |
|------|------|------|
| `setGroupsFilePath(path)` | 设置自定义文件路径 | path: 字符串 |
| `addGroup(chatId, name, memberCount)` | 添加/更新群 | chatId, name, memberCount, customPath? |
| `removeGroup(chatId)` | 标记群为已移除 | chatId, customPath? |
| `findGroupByName(name)` | 根据名称查找群 | name, customPath? |
| `getActiveGroups()` | 获取所有活跃群 | customPath? |
| `isInGroup(chatId)` | 检查是否在群里 | chatId, customPath? |
| `listAllGroups()` | 列出所有群 | customPath? |
| `cleanupOldGroups(days)` | 清理旧的已移除群 | days, customPath? |

### 与飞书集成

```javascript
// 获取群信息
feishu_chat({
  action: 'info',
  chat_id: 'oc_xxx'
});

// 发送群消息
message({
  action: 'send',
  channel: 'feishu',
  target: 'chat:oc_xxx',
  message: '你好！'
});
```

### 所需飞书权限

**当前已有权限：**
| 权限名称 | 说明 |
|----------|------|
| `im:chat` | 群聊管理 |
| `im:chat.members:bot_access` | 群成员列表 |
| `im:message:send_as_bot` | 发送消息 |
| `im:message.group_msg` | 接收群消息 |

**事件监听权限（需升级）：**
| 权限名称 | 说明 |
|----------|------|
| `im:chat.memberbot.created` | 机器人被添加到群 |
| `im:chat.memberbot.deleted` | 机器人被移出群 |

**检查权限：**
```javascript
feishu_app_scopes()
```

---

## License

MIT
