Using `rainly` to repost webhooks from AppVeyor to Discord is as easy as creating a webhook on the AppVeyor website (or using the `appveyor.yml` and sending it to rainly).

Steps:

1. Navigate to your AppVeyor project and click on the Settings icon.
2. Navigate to the Notifications tab and add a new Notification with the type `Webhook`.
3. Leave the method on `POST` and add as URL `https://rainly.herokuapp.com/<Unique ID>/<Secret>`
4. Replace the Unique ID with the first part after the `discordapp.com/api/webhooks/` ID (before the next /).
5. Replace the Secret with the last part in the Webhook URL after the last `/`.
6. Trigger a build and check if a message has been posted in your Discord channel.