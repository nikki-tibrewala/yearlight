# Yearlight

A cozy Christmas circle for looking back on the year with people you love. It runs in a web browser, with no app or login.

## How to play

1. One person taps **Host a circle** and shares the token or invite link.
2. Everyone answers the questions on their own phone, then shares their answers or keeps them private.
3. The host picks someone at random to tell the room about their year.
4. The host marks them as done, and they choose who goes next.
5. Keep going until every bauble on the wreath is lit.

## Tips for hosts

- Show your QR code so people can scan it and join. It's on the host's circle page.
- The same Wi-Fi works best, so use it if you can.
- Keep the page open and your screen on, at least until everyone has joined. Everyone connects through your device, so if it locks later, the circle pauses until you unlock it and come back.
- Plug in and turn off battery saver. A laptop works well.
- A circle can have up to 24 people.

## Where answers go

There is no database. Private answers stay on the phone they were typed on. Shared answers go to the host's device and then to everyone in that circle. Anyone with the token can join, so only send it to people you want there.

Phones find each other through the free public PeerJS service, so an internet connection is needed.

## Put it online

The whole app is `index.html`. Any static web host can serve it, with no build step.

Includes [PeerJS](https://peerjs.com) and qrcode-generator (both MIT License) and the Young Serif and Figtree fonts (SIL Open Font License).
