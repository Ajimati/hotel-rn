# Hotel guest check (React Native)

Confirms the guest at the front desk against their ID photo. This is the React Native version, written in TypeScript.

Front desk takes a selfie, the match runs against the document photo from check-in.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## How to run it

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Things to know

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

Fixes and questions are welcome. Open an issue if something breaks.
