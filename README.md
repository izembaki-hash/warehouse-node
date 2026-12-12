# Warehouse shift login (Node liveness, JavaScript)

Signs a picker into a shared terminal with their face. Written in JavaScript, targeting Node liveness.

The worker captures at the station, the match runs against the roster, and the shift starts.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Build and run

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Worth knowing

There is no auth on this endpoint. Put it behind something before you expose it.

## Full pipeline

For the full pipeline there's a reference agent at https://github.com/faceonlive/idv-agent that does document, face and liveness together.

Rough edges are mine; let me know and I'll patch them.
