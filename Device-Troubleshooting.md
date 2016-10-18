This is a draft for a guide to help users troubleshoot issues connecting, sending and receiving messages with The Things Network.

More here:

- https://github.com/TheThingsNetwork/ttn/issues/314#issuecomment-254434082
- https://github.com/TheThingsNetwork/ttn/issues/314#issuecomment-254441052

***

# Issues

## Messages my device sends don't arrive at my application

1. [Make sure your device is activated](#make-sure-your-device-is-activated)
2. Does the message appear in the data-view of the console? If it is, proceed to 4) else 3)
3. Do you have a payload function? Copy them for backup and then remove all 4 of them to see if that helps. If it does, then your payload functions have an issue. E.g. the validator might drop the message.
3. Are you using an application library or integration? Try [MQTT](https://www.thethingsnetwork.org/docs/current/mqtt/) to see if it's an issue with that library or integration.

## Message I send to my device don't arrive

1. [Make sure your device can send messages](#messages-my-device-sends-dont-arrive-at-my-application)

# Troubleshooting

## Make sure your device is activated