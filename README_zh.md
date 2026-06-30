# DingTalk MCP

<p align="right">
    <a href="./README.md">English</a> | <b>简体中文</b>
</p>

[![GitHub last commit](https://img.shields.io/github/last-commit/fishwww-ww/dingtalk-mcp)](https://github.com/fishwww-ww/dingtalk-mcp/commits/main/)
[![GitHub License](https://img.shields.io/github/license/fishwww-ww/dingtalk-mcp)](https://github.com/fishwww-ww/dingtalk-mcp/blob/main/LICENSE)
[![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/fishwww-ww/dingtalk-mcp/total)](https://github.com/fishwww-ww/dingtalk-mcp/releases)

本项目将官方 DingTalk MCP 服务集成到 Gemini CLI 中。
您可以通过自然语言或自定义命令在终端中直接管理日程、统计待办、管理人员以及发布通知。

## 功能特性

- **日程管理**：查询个人主日历和日程安排。
- **待办统计**：统计个人待办事项及任务。
- **人员管理**：查找员工信息、部门及联系方式。
- **通知发布**：发布通知及文件到部门。

## 前置要求

- **Node.js**：请确保已安装 Node.js。
- **Gemini CLI**：请确保已安装并更新 Gemini CLI。
- **钉钉应用**：需要一个已开通钉钉开放平台能力的企业内部应用。

## 安装步骤

- 创建一个目录（例如 `dingtalk-mcp`），并将本项目文件放入其中。
- 在终端中进入该目录。

## 配置说明（重要）

在使用扩展之前，您**必须**先在 `gemini-extension.json` 中配置凭证。
这是 MCP 服务器连接钉钉 API 的必要条件。

- 打开 `gemini-extension.json`。
- 找到 `settings` 数组，并确认需要配置的钉钉凭证变量。
- Gemini CLI 会在扩展配置阶段保存这些值，并传递给 MCP 服务器。

```json
{
  "name": "dingtalk-mcp",
  "version": "1.0.1",
  "description": "A Gemini CLI extension for DingTalk's MCP server.",
  "contextFileName": "GEMINI.md",
  "settings": [
    {
      "name": "DingTalk Client ID",
      "description": "Client ID for your DingTalk internal enterprise app.",
      "envVar": "DINGTALK_Client_ID",
      "sensitive": false
    },
    {
      "name": "DingTalk Client Secret",
      "description": "Client Secret for your DingTalk internal enterprise app.",
      "envVar": "DINGTALK_Client_Secret",
      "sensitive": true
    }
  ],
  "mcpServers": {
    "dingtalk-mcp": {
      "command": "npx",
      "args": ["-y", "dingtalk-mcp@latest"],
      "env": {
        "ACTIVE_PROFILES": "dingtalk-contacts,dingtalk-calendar"
      }
    }
  }
}
```

**环境变量说明：**

- `DINGTALK_Client_ID`：钉钉应用 Client ID
- `DINGTALK_Client_Secret`：钉钉应用 Client Secret
- `ACTIVE_PROFILES`：启用的官方 DingTalk MCP profile

如果后续需要更新已保存的凭证，可以运行：

```bash
gemini extensions config dingtalk-mcp
```

如果您只需要使用基础场景，建议至少启用：

```text
dingtalk-contacts,dingtalk-calendar
```

如果您希望直接使用本仓库新增的更多命令，建议按需把下面这些 profile 加进 `ACTIVE_PROFILES`：

- `dingtalk-calendar` 提供官方日历工具，例如 `getCalendarView`、`createEvent`
- `dingtalk-department` 提供部门搜索和部门详情能力
- `dingtalk-tasks` 提供待办查询、创建、更新、删除能力
- `dingtalk-notice` 提供工作通知发送、进度和结果查询、撤回能力

> 更多自定义命令与 profile 说明，请参考：[open-dingtalk/dingtalk-mcp](https://github.com/open-dingtalk/dingtalk-mcp)

如果您的想直接使用全部功能，可以直接使用：

```text
all
```

## 启用扩展

完成配置文件修改后，运行以下命令将扩展链接到 Gemini CLI：

```bash
gemini extensions link .
```

也可以直接从 GitHub 安装扩展：

```bash
gemini extensions install https://github.com/fishwww-ww/dingtalk-mcp
```

运行完成后，请重启 Gemini CLI 会话。

## 权限说明

钉钉控制台中的权限名称可能会随应用类型和版本变化，但至少需要开通您启用的官方 profile 所依赖的权限：

- 日历命令依赖的日历读写权限
- 查人和查部门命令依赖的通讯录/组织权限
- 待办命令依赖的待办权限
- 工作通知、机器人消息、DING 依赖的消息权限和额外环境变量

## 使用方式

### 自然语言

- “帮我看一下张三明天的钉钉日程。”
- “帮李四创建一个明天下午 3 点的发布评审会议。”
- “把我明天下午 2 点的 Weekly Sync 改到 4 点。”
- “删除王五明天的 13:00 日程。”

### 自定义命令

- `/dingtalk:searchUser "张三"`
- `/dingtalk:getUserDetailByUserId "manager123"`
- `/dingtalk:getUserIdByMobile "13800138000"`
- `/dingtalk:searchDepartment "研发"`
- `/dingtalk:getDepartmentDetail "研发一部"`
- `/dingtalk:listSubDepartments "研发中心"`
- `/dingtalk:getCalendarView "明天"`
- `/dingtalk:getEvent "查看 eventId 为 xxx 的日程"`
- `/dingtalk:createEvent "给李四创建明天下午 3 点的发布评审"`
- `/dingtalk:updateEvent "把张三明天的周会从 14 点改到 16 点"`
- `/dingtalk:deleteEvent "删除李四明天下午 3 点的发布评审"`
- `/dingtalk:addAttendee "把王五加到 eventId 为 xxx 的评审会"`
- `/dingtalk:removeAttendee "把赵六从 eventId 为 xxx 的评审会移除"`
- `/dingtalk:getAttendees "查看 eventId 为 xxx 的参与人"`
- `/dingtalk:queryTasks "查看张三今天未完成的待办"`
- `/dingtalk:createTask "给李四创建一个本周五前完成的接口联调待办"`
- `/dingtalk:updateTask "把 taskId 为 xxx 的待办标记完成"`
- `/dingtalk:deleteTask "删除 taskId 为 xxx 的待办"`
- `/dingtalk:updateExecutorsTaskStatus "把 taskId 为 xxx 中王五的执行状态改为完成"`
- `/dingtalk:sendNotice "给研发一部发送今晚发布通知"`
- `/dingtalk:getSendProgress "task_id 123456"`
- `/dingtalk:getSendResult "task_id 123456"`
- `/dingtalk:recallNotice "msg_task_id 123456"`
- `/dingtalk:sendMessageToGroupByRobot "向 openConversationId 为 xxx 的群发送发布提醒"`
- `/dingtalk:batchSendMessageToUsersByRobot "给张三和李四单聊发送发布提醒"`
- `/dingtalk:sendDINGMessageByRobot "钉一下王五，提醒他 10 分钟后开会"`

## 故障排除

如果扩展没有响应或返回错误，请优先检查以下几项：

- **凭证检查**：确认 `gemini-extension.json` 中的 `DINGTALK_Client_ID` 和 `DINGTALK_Client_Secret` 配置正确。
- **Profile 检查**：确认 `ACTIVE_PROFILES` 已包含当前命令所依赖的官方 profile。
- **权限检查**：确认钉钉应用已开通相应的开放平台权限。
- **重新链接**：如果扩展目录发生过移动，请重新执行 `gemini extensions link .`。

---

_基于 [Gemini CLI 扩展指南](https://geminicli.com/docs/extensions/) 与 [open-dingtalk/dingtalk-mcp](https://github.com/open-dingtalk/dingtalk-mcp) 整理。_
