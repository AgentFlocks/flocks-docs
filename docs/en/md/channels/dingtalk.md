# DingTalk Integration

This document explains how to create an internal enterprise app and bot in the DingTalk developer console, then connect and verify the DingTalk integration in Flocks.

## Prerequisites

Before you begin, confirm that the following requirements are met:

- You already have a DingTalk enterprise organization
- The current account is an administrator or sub-administrator of the enterprise
- You already have DingTalk developer access
- If the bot uses `HTTP` receive mode, prepare a publicly accessible `HTTPS` address
- If the app needs to call server-side APIs, prepare the server egress IP in advance

## 1. Create an Internal Enterprise App

### Step 1: Create the App

1. Log in to the [DingTalk developer console](https://open-dev.dingtalk.com/).
2. Click **Application Development** > **Internal Enterprise Apps** > **DingTalk App** > **Create App**.
3. Fill in the app information.

   | Configuration Item | Required | Description |
   | --- | --- | --- |
   | App name | Yes | Enter the app name. The minimum length is 2 characters. |
   | App description | Yes | Briefly describe the product or service provided by the app. The minimum length is 4 characters. |
   | App icon | No | Upload the app icon. The icon must be JPG/PNG, at least 240 px x 240 px, 1:1, no rounded corners, and within 2 MB. |

4. Click **Save** to enter the app details page.

After creation, click **Basic Information** > **Credentials and Basic Information** to view the app credentials and basic information.

If you created the app earlier and need to find it, search by app name, creator, or similar information.

### Step 2: Obtain Basic App Credentials

After creation, the app details page shows:

- `AppKey`
- `AppSecret`

These two parameters are typically used for server-side DingTalk API calls, password-free login, or other Open Platform integrations.

## 2. Create a Bot in the Internal Enterprise App

1. Log in to the [developer console](https://open-dev.dingtalk.com/#/), click the target app, and enter the app details page.
2. Click **App Capabilities** > **Bot** and enable bot configuration.
3. Configure the bot information.
4. Click publish (save) for the bot.

![DingTalk bot configuration page](../../../md/img/channels/dingtalk-robot-config.png)

## 3. Publish the App

After the bot is published, you must also publish the app it belongs to. Otherwise, employees cannot search for or use it normally.

Go to: `Deployment and Release` -> `Version Management and Release`

Click: `Confirm Release`

Notes:

- If no usable scope is configured, usually only the app creator can see it by default
- Configure the app visibility scope clearly before release
- The bot visibility scope stays consistent with the app visibility scope

## 4. Add the Bot to an Internal Enterprise Group

### Step 1: Prepare an Internal Group

Create or select an existing group chat in the DingTalk client, and make sure:

- The group scenario is `Internal Group`
- The enterprise that owns the group is the same as the enterprise that owns the app

### Step 2: Add the Bot

In the target group, click:

`Group Settings` -> `Group Management` -> `Bots` -> `Add Bot`

Find the bot you just published in the enterprise bot list and add it.

## 5. Configure and Verify the Flocks DingTalk Channel

![Flocks DingTalk integration](../../../md/img/channels/dingtalk-flocks-config.png)

- Enter the `Client ID` (that is, `AppKey`) and `Client Secret` (that is, `AppSecret`) obtained when creating the internal enterprise app into the DingTalk integration in Flocks, then save.
- In the group chat, `@` the bot, or send one direct message to the bot. Receiving a reply means the connection was established successfully.

## 6. Official References

This document mainly references the following official DingTalk documentation:

- [Development process overview](https://developers.dingtalk.com/document/app/orgapp-development-process)
- [Create and publish your first H5 micro app](https://developers.dingtalk.com/document/org/microapplication-creation-and-release-process)
- [Configure an enterprise bot](https://developers.dingtalk.com/document/dingstart/configure-the-robot-application)
- [Add a bot to a group](https://developers.dingtalk.com/document/dingstart/add-robot-to-group)
- [Enterprise-created chatbot development](https://developers.dingtalk.com/document/robots/enterprise-created-chatbot)

---

**Related Resources:** [Messaging and alerting integrations overview](/en/md/communication-channels) | [Feishu integration](/en/md/channels/feishu) | [WeCom integration](/en/md/channels/wecom) | [Slack integration](/en/md/channels/slack) | [Telegram integration](/en/md/channels/telegram) | [WeChat integration](/en/md/channels/weixin) | [WhatsApp integration](/en/md/channels/whatsapp) | [Email integration configuration](/en/md/channels/email)
