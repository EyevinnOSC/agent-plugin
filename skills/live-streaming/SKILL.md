---
name: live-streaming
description: Set up a live RTMP-to-HLS streaming stack on Liivo Cloud. Use this skill when the user wants to stream from OBS or any RTMP encoder and serve HLS to viewers.
---

# Live Streaming Stack (RTMP to HLS)

This skill deploys the `eyevinn-live-encoding` service on Liivo Cloud, starts its encoder, and gives the user an RTMP
address to stream to and an HLS address for viewers.

## Before you begin

**The encoder does not start by itself.** A new or restarted instance reports `running` while its encoder is still
idle. Until step 5 is done, a stream is refused with an error such as `Cannot read RTMP handshake response`. Waiting does not help.

**TLS certificate delay.** A new instance can report ready before its TLS certificate is issued. If the first HTTPS
request returns a certificate or connection error, wait about 60 seconds and retry the same request unchanged.

**Token cost and plans.** `eyevinn-live-encoding` costs up to 50 tokens a day per running instance.

- Basic: 100 tokens once, no daily refill. One instance runs for about 2 days.
- Personal: refills 40 tokens a day, which does not cover an instance that runs around the clock.
- Professional: refills 300 tokens a day. The least expensive plan for continuous use.

If a call returns `card_required`, nothing was created. Give the user the console link from the result, tell them that
adding a card costs nothing, and retry once they have added it. A plan change does not clear this error.

If a call fails on plan or token grounds, tell the user which plan covers the cost and stop. Do not retry the call.

## Calling the tools

Use `osc_call_tool` for read-only tools (`get-service-schema`, `wait-for-service-ready`, `describe-service-instance`,
`get-instance-status`, `get-logs-for-instance`) and `osc_write_tool` for the others (`create-service-instance`,
`call-service-endpoint`). `call-service-endpoint` goes through `osc_write_tool` also when the method is `GET`.

If a create call times out or gives no answer, it may still have worked. Check with `get-instance-status` before you
create anything again.

## Steps

1. Call `get-service-schema` with `serviceId: "eyevinn-live-encoding"`. Only `name` is required. `StreamKey` is
   optional and defaults to `stream`. Settings cannot be changed after creation.
2. Call `create-service-instance`. The settings go inside `config`, not next to `serviceId`:

   ```json
   {
     "serviceId": "eyevinn-live-encoding",
     "config": { "name": "mystream" }
   }
   ```

   The name may contain lowercase letters and digits only, at most 20 characters.
3. The first call returns a cost estimate and creates nothing. Show the cost to the user. When they agree, make the
   same call again with `"costConfirmed": true`.
4. Call `wait-for-service-ready`. Repeat it only while it returns `checkAgain: true`.
5. **Start the encoder.** Call `call-service-endpoint`:

   ```json
   {
     "serviceId": "eyevinn-live-encoding",
     "instanceName": "mystream",
     "endpoint": "/api/encoder",
     "method": "POST",
     "body": "{}"
   }
   ```

   The response holds `status`, `streamKey` and `playlist`.
6. Call `describe-service-instance`. It returns the instance URL and a port mapping of the form
   `<ip>:<port> => 1935`. Build the two addresses from them:
   - OBS, Settings, Stream, Custom. Server: `rtmp://<ip>:<port>/live`. Stream key: the `streamKey` from step 5.
   - Viewers: the instance URL followed by `/origin/hls/index.m3u8`.
7. Give the user both addresses and ask them to start streaming. Then call `call-service-endpoint` with `GET` on
   `/api/encoder`. `starting` means that it is waiting for the stream or preparing the first segments: repeat the `GET`
   every 5 seconds or so. It normally takes less than half a minute from when the stream starts. When `status` is `running`, the HLS address plays. Do not send the `POST` again while
   `status` is `starting` or `running`, because that starts a second encoder.

If `status` is `error`, read `get-logs-for-instance`, report the literal error, and start the encoder again with step 5.

## Expected outcome

- An RTMP address and stream key that accept a stream from OBS
- An HLS address in 1280x720 and 640x360 once the stream has started. It opens directly in Safari. In other browsers,
  use a page with an HLS player
