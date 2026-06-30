# DingTalk MCP

<p align="right">
    <b>English</b> | <a href="./README_zh.md">简体中文</a>
</p>

[![GitHub last commit](https://img.shields.io/github/last-commit/fishwww-ww/dingtalk-mcp)](https://github.com/fishwww-ww/dingtalk-mcp/commits/main/)
[![GitHub License](https://img.shields.io/github/license/fishwww-ww/dingtalk-mcp)](https://github.com/fishwww-ww/dingtalk-mcp/blob/main/LICENSE)
[![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/fishwww-ww/dingtalk-mcp/total)](https://github.com/fishwww-ww/dingtalk-mcp/releases)

This project integrates the official DingTalk MCP service into Gemini CLI.
You can use natural language or custom commands in the terminal to manage schedules, check tasks, manage people, and publish notices directly.

## Features

- **Calendar Management**: Query personal primary calendars and schedules.
- **Task Statistics**: Check personal todo items and tasks.
- **People Management**: Look up employee information, departments, and contact details.
- **Notice Publishing**: Send notices and files to departments.

## Prerequisites

- **Node.js**: Ensure Node.js is installed.
- **Gemini CLI**: Ensure Gemini CLI is installed and up to date.
- **DingTalk App**: You need an internal enterprise app with DingTalk Open Platform access.

## Installation Steps

- Create a directory for the project (for example, `dingtalk-mcp`) and place the extension files inside.
- Open your terminal and navigate to this directory.

## Configuration (Important)

Before using the extension, you **must** configure your credentials in `gemini-extension.json`.
This is required for the MCP server to connect to the DingTalk API.

- Open `gemini-extension.json`.
- Locate the `settings` array and confirm the required DingTalk credential variables.
- Gemini CLI stores these values during extension configuration and passes them to the MCP server.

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

**Environment variables:**

- `DINGTALK_Client_ID`: DingTalk app Client ID
- `DINGTALK_Client_Secret`: DingTalk app Client Secret
- `ACTIVE_PROFILES`: Official DingTalk MCP profiles to enable

You can update saved credentials later with:

```bash
gemini extensions config dingtalk-mcp
```

If you only need basic scenarios, it is recommended to enable at least:

```text
dingtalk-contacts,dingtalk-calendar
```

If you want to use more commands added by this repository directly, add the following profiles to `ACTIVE_PROFILES` as needed:

- `dingtalk-calendar` provides official calendar tools such as `getCalendarView` and `createEvent`
- `dingtalk-department` provides department search and department detail capabilities
- `dingtalk-tasks` provides task query, creation, update, and deletion
- `dingtalk-notice` provides work notice sending, progress and result queries, and recall

> For more custom commands and profile details, see [open-dingtalk/dingtalk-mcp](https://github.com/open-dingtalk/dingtalk-mcp)

If you want to use all features directly, you can set:

```text
all
```

## Enable the Extension

After updating the configuration file, run the following command to link the extension to Gemini CLI:

```bash
gemini extensions link .
```

Or install the extension from GitHub:

```bash
gemini extensions install https://github.com/fishwww-ww/dingtalk-mcp
```

After running the command, restart your Gemini CLI session.

## Permissions

Permission names in the DingTalk console may vary by app type and version, but at minimum you need to enable the permissions required by the official profiles you turned on:

- Calendar read/write permissions for calendar commands
- Contacts and organization permissions for people and department lookup commands
- Task permissions for todo commands
- Message permissions and additional environment variables for work notices, robot messages, and DING

## Usage

### Natural Language

- "Show me Zhang San's DingTalk schedule for tomorrow."
- "Create a release review meeting for Li Si tomorrow at 3 PM."
- "Move my Weekly Sync tomorrow from 2 PM to 4 PM."
- "Delete Wang Wu's 1:00 PM schedule tomorrow."

### Custom Commands

- `/dingtalk:searchUser "Zhang San"`
- `/dingtalk:getUserDetailByUserId "manager123"`
- `/dingtalk:getUserIdByMobile "13800138000"`
- `/dingtalk:searchDepartment "Engineering"`
- `/dingtalk:getDepartmentDetail "Platform Engineering"`
- `/dingtalk:listSubDepartments "R&D Center"`
- `/dingtalk:getCalendarView "tomorrow"`
- `/dingtalk:getEvent "View the schedule whose eventId is xxx"`
- `/dingtalk:createEvent "Create a release review for Li Si tomorrow at 3 PM"`
- `/dingtalk:updateEvent "Move Zhang San's weekly meeting tomorrow from 2 PM to 4 PM"`
- `/dingtalk:deleteEvent "Delete Li Si's release review tomorrow at 3 PM"`
- `/dingtalk:addAttendee "Add Wang Wu to the review meeting whose eventId is xxx"`
- `/dingtalk:removeAttendee "Remove Zhao Liu from the review meeting whose eventId is xxx"`
- `/dingtalk:getAttendees "View the attendees of the event whose eventId is xxx"`
- `/dingtalk:queryTasks "View Zhang San's unfinished tasks today"`
- `/dingtalk:createTask "Create a task for Li Si to finish API integration before this Friday"`
- `/dingtalk:updateTask "Mark the task whose taskId is xxx as completed"`
- `/dingtalk:deleteTask "Delete the task whose taskId is xxx"`
- `/dingtalk:updateExecutorsTaskStatus "Mark Wang Wu's executor status as completed in taskId xxx"`
- `/dingtalk:sendNotice "Send tonight's release notice to Platform Engineering"`
- `/dingtalk:getSendProgress "task_id 123456"`
- `/dingtalk:getSendResult "task_id 123456"`
- `/dingtalk:recallNotice "msg_task_id 123456"`
- `/dingtalk:sendMessageToGroupByRobot "Send a release reminder to the group whose openConversationId is xxx"`
- `/dingtalk:batchSendMessageToUsersByRobot "Send direct release reminders to Zhang San and Li Si"`
- `/dingtalk:sendDINGMessageByRobot "Send a DING to Wang Wu to remind him about the meeting in 10 minutes"`

## Troubleshooting

If the extension does not respond or returns errors, check the following first:

- **Check Credentials**: Ensure `DINGTALK_Client_ID` and `DINGTALK_Client_Secret` are correct in `gemini-extension.json`.
- **Check Profiles**: Ensure `ACTIVE_PROFILES` includes the official profiles required by the current command.
- **Check Permissions**: Ensure your DingTalk app has the necessary Open Platform permissions enabled.
- **Re-link**: If the extension directory was moved, run `gemini extensions link .` again.

---

_Based on the [Gemini CLI Extensions Guide](https://geminicli.com/docs/extensions/) and [open-dingtalk/dingtalk-mcp](https://github.com/open-dingtalk/dingtalk-mcp)._
