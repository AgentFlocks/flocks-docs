# WeCom Integration

This document explains how to create an intelligent bot in the WeCom admin console and connect the WeCom integration in Flocks.

## Use Cases

- You need to create a bot in WeCom and connect it to Flocks for message sending and receiving.

## Prerequisites

- WeCom admin console access is enabled and available. The account must have permission to create bots.

## Procedure

### 1. Open the Bot Creation Entry

In the WeCom workspace, go to **Smart Office** -> **Intelligent Bot**.

![Smart Office -> Intelligent Bot entry](../../../md/img/channels/wecom/01-entry.jpg)

### 2. Create a Bot

Click **Create Bot**, then select **Manual Creation** in the dialog.

![Select manual creation](../../../md/img/channels/wecom/02-manual-create.jpg)

### 3. Select the Access Mode

- After entering the page, you can first change the bot name. Use a business-recognizable name, such as "Security Assistant".
- Scroll to the bottom of the page and find **Create in API Mode**.

![API mode creation entry at the bottom of the page](../../../md/img/channels/wecom/03-api-mode.jpg)

### 4. Generate and Save Credentials

- Select **Use Long Connection**.
- Obtain and copy the following information:
  - `Bot ID`
  - `Secret`

Store these two credentials securely. They are the "keys" Flocks uses to connect to the WeCom bot.

![API configuration: use long connection + Bot ID / Secret](../../../md/img/channels/wecom/04-credentials.jpg)

### 5. Configure Flocks

- In "Messaging Integrations -> WeCom" in the Flocks WebUI, enter the `Bot ID` and `Secret` obtained in the previous step.
- Save and enable the channel to complete the integration.

## Multiple Groups and Session ID

A common question in WeCom scenarios is: "I have multiple group chats. Where will the message be sent?"

- If you have only one bot and one channel, telling Flocks to "send to WeCom" is usually enough.
- If you have multiple groups or multiple conversations, explicitly specify the `Session ID`.

The `Session ID` tells the system exactly which conversation to deliver the message to. This is especially important for **scheduled tasks**: when a task runs automatically, the system needs a stable target location for sending analysis results.

How to get it:

1. Ask Rex in the target WeCom group or direct chat: `What is your session_id?`
2. Or send `/status` to view the currently bound Session, Agent, model, and IM conversation information.
3. Use this `Session ID` in the WebUI, another conversation, Task Center, or Workflow:

```text
Send to session_id: <session_id>: Today's inspection is complete. Two high-risk alerts were found.
```

Flocks automatically finds the bound WeCom conversation based on the `Session ID` and sends the message. Users only need to store and use the Flocks `Session ID`; they do not need to care how WeCom identifies groups or direct chats internally. If `/new` has been executed in that WeCom conversation, a new Session is rebound, and subsequent pushes should use the new `Session ID`.

## Additional Notes

- The images in this document come from the included WeCom bot setup reference material. Use the screenshots below as the supported setup walkthrough.

---

Related: [Messaging and alerting integrations overview](/en/md/communication-channels) | [DingTalk integration](/en/md/channels/dingtalk) | [Feishu integration](/en/md/channels/feishu) | [Slack integration](/en/md/channels/slack) | [Telegram integration](/en/md/channels/telegram) | [WeChat integration](/en/md/channels/weixin) | [WhatsApp integration](/en/md/channels/whatsapp) | [Email integration configuration](/en/md/channels/email)
