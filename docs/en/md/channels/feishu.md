# Feishu Integration

This document explains how to create a custom app and bot in the Feishu Open Platform, then connect and verify the Feishu integration in Flocks to build a dedicated AI bot.

## Prerequisites

- You have a Feishu enterprise account with access to the developer console
- Make sure the account logged in to the [Feishu Open Platform (developer console)](https://open.feishu.cn/app) is the same account used in the Feishu PC client / web version ([https://www.feishu.cn/](https://www.feishu.cn/))

## 1. Create a Feishu Custom App

1. Open the Feishu Open Platform: [https://open.feishu.cn/app](https://open.feishu.cn/app)
2. Log in to your Feishu account.
3. Click **Create Enterprise Custom App**.

   ![Create enterprise custom app entry](../../../md/img/channels/feishu/01-create-app.jpg)

4. Enter the **App Name** and **App Description**, then click **Create**.
5. In the **Add App Capability** sidebar, find "Bot" and click **+ Add**.

   After it is added, the app capability list shows a new "Bot" item.

   ![Add bot capability](../../../md/img/channels/feishu/02-add-bot.jpg)

## 2. Configure Permissions, Events, and Credentials

6. In the left menu, find **Permissions Management**, click **Enable Permissions**, then search for and select these three key permissions related to "Flocks and Feishu bot conversations":

   - Get and send direct and group messages
   - Send messages as the app
   - Receive message events

   > The exact permission names depend on the latest names in the Feishu Open Platform. Search keywords include "message" and "bot".

   ![Permissions management: enabled key permissions](../../../md/img/channels/feishu/03-permissions.jpg)

7. In the left menu, find **Events and Callbacks**, then subscribe to events such as bot message receipt as needed. This allows the bot to receive group or direct messages.
8. In the left menu, select **Credentials and Basic Information**, then obtain the app's `App ID` and `App Secret`.

   These two credentials are the "keys" Flocks uses to connect to the Feishu bot app. Store them securely.

   ![Credentials and basic information: App ID / App Secret](../../../md/img/channels/feishu/04-credentials.jpg)

## 3. Enable and Publish the Bot

9. Go to bot configuration, start the Bot, and set the bot name. It is recommended to keep it consistent with the app name.
10. Go to **Version Management and Release**, click **Save**, then click **Confirm Release** in the confirmation dialog. This completes the Feishu bot configuration.

   ![Version management and release](../../../md/img/channels/feishu/05-publish.jpg)

## 4. Connect the Feishu Channel in Flocks

1. Go to "Messaging Integrations -> Feishu" in the Flocks WebUI.
2. Enter the Feishu bot's `App ID` and `App Secret`.
3. Click **Enable**, then click **Save**.
4. When the Feishu channel status is normal, Flocks is ready to interact with this Feishu bot.

![Flocks Feishu integration settings: enter App ID / App Secret](../../../md/img/channels/feishu/06-flocks-config.jpg)

After completion, click **Open App** in the Feishu app or desktop client to start a conversation with the bot.

## 5. Additional Notes

- If the Feishu channel fails to connect in Flocks, common causes include missing permissions, unsubscribed events, incorrect `App ID` / `App Secret`, or an app that has not been officially published.
- The images in this document come from the included Feishu bot setup reference material. Use the screenshots below as the supported setup walkthrough.

---

Related: [Messaging and alerting integrations overview](/en/md/communication-channels) | [DingTalk integration](/en/md/channels/dingtalk) | [WeCom integration](/en/md/channels/wecom) | [Slack integration](/en/md/channels/slack) | [Telegram integration](/en/md/channels/telegram) | [WeChat integration](/en/md/channels/weixin) | [WhatsApp integration](/en/md/channels/whatsapp) | [Email integration configuration](/en/md/channels/email)
