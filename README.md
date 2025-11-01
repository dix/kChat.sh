# kChat.sh

Sending notifications to kChat with incoming webhooks.

[![Notification example](https://raw.githubusercontent.com/dix/mattermost.sh/refs/heads/main/static/notification_example.png#center "Notification example")](./static/notification_example.png)

[kChat by Infomaniak](https://www.infomaniak.com/fr/ksuite/kchat "Infomaniak") is based on [Mattermost](https://mattermost.com/ "Mattermost").

As the [kChat documentation on webhooks](https://www.infomaniak.com/en/support/faq/2001/connect-external-applications-to-kchat "Infomaniak") can attest, it follows the same principles as [the Mattermost documentation on webhooks](https://developers.mattermost.com/integrate/webhooks/incoming/ "Mattermost").

To send notifications to kChat with a webhook, you can use the [mattermost.sh](https://github.com/dix/mattermost.sh "dix/mattermost.sh") script with the webhook URL provided by kChat through the `Integrations` screen.