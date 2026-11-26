# OMG — starter project

A responsive random video + text chat website starter built with Express, Socket.IO and WebRTC.

## Run locally

1. Install Node.js 18 or newer.
2. Extract this folder and open a terminal inside it.
3. Run `npm install`
4. Run `npm start`
5. Open `http://localhost:3000` in two separate browser sessions to test matching.

Camera/microphone access works on `localhost` or on a deployed HTTPS website. For testing with two people, use two devices or separate browser profiles.

## Deploy

Deploy the project to a Node.js host that supports persistent WebSocket connections (for example, Render, Railway, or a VPS). Set the start command to `npm start`. Add a domain and enable HTTPS.

## Important before public launch

This is a starter, not a production-ready anonymous chat service.

- The included Google STUN server helps peers discover network routes. Many networks require TURN relay servers for reliable video; configure a reputable TURN provider and add its credentials to `rtcConfig` in `public/app.js`.
- Add persistent moderation/report review, abuse prevention, rate limits, spam controls, account/session protections, logging retention policies, and an operational response process.
- Current reports are logged to the server console only. The block behavior lasts only for the current connection/session.
- The country selector is a basic matching preference, not verified geolocation.
- The service is marked 18+ and asks users to confirm age, but this is not age verification. Add a legally appropriate age-assurance and privacy process before public launch.
- Do not claim end-to-end encryption. WebRTC media is encrypted in transit, but the app has not undergone a security audit.
- Add Terms of Service, Privacy Policy, community guidelines, contact details, and moderation workflows before opening the site publicly.
- This starter does not record video or audio. Text messages are relayed through the server.
- Do not use Omegle's branding, logo, or protected assets. “OMG” is the requested project name; check trademark availability before commercial launch.

## Included features

- Random 1:1 matching
- WebRTC video and audio
- Text chat
- Next-person control
- Mic and camera toggles
- India / any-country matching preference
- Report current partner
- Responsive mobile and desktop layout
