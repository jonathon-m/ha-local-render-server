# Invisible Local Render: Home Assistant add-on

This repo is a Home Assistant add-on repository. The add-on lives in
`invisible_local_render/`.

Invisible Computers displays can be pointed at a **local render server** instead of the
cloud backend. During device setup in the app, choose "Set up a local device" and enter
the base URL of your server (for example `http://192.168.1.50:8080`). From then on the
display fetches its pre-rendered frames exclusively from that URL — it never contacts
the backend, receives no over-the-air firmware updates, and needs no account.

To switch a device back to cloud mode, power-cycle it and run the normal setup again.

## Install from GitHub

1. In Home Assistant: **Settings → Add-ons → Add-on Store → ⋮ → Repositories**.
2. Paste `https://github.com/jonathon-m/ha-local-render-server` and add it.
3. Refresh the store, install **Invisible Local Render**, then start it.

Home Assistant builds the container on the machine (first install takes a few
minutes).

## Configure

- **Image URL** — an HTTP endpoint that returns PNG/JPEG, for example
  `http://homeassistant:8123/local/display.png` for a file in `/config/www/`
- **Display size** — matching your panel
- **Rotate 180°** — turn this on if the picture appears upside down (some displays
  with a USB connector hang the other way up)
- **Bearer token** — only if the URL requires auth. Home Assistant `/api/` URLs
  (use `http://supervisor/core/api/...`) pick up the supervisor token automatically

Keep port **8080** published, and point the display at
`http://<home-assistant-lan-ip>:8080`.

## Show a Home Assistant dashboard

The add-on displays an image; it does not render dashboards itself. To put a
dashboard on the display, use an add-on that turns a dashboard into a picture and
give its URL as the **Image URL**. For example
[Puppet](https://github.com/balloob/home-assistant-addons/tree/main/puppet):

1. Install Puppet from `https://github.com/balloob/home-assistant-addons`, give it a
   long-lived access token, and start it.
2. Make a dashboard view for the panel: 800 × 480 (7.5 inch) or 960 × 640 (10.2 inch),
   with large black text on white. Thin lines, greys and small icons do not survive the
   conversion to black and white.
3. Set the **Image URL** to Puppet's screenshot of that view, at the panel size:
   `http://homeassistant.local:10000/dashboard-epaper/0?viewport=800x480`

Puppet runs a headless browser for each screenshot, which needs a reasonably
powerful Home Assistant machine; small machines such as a Raspberry Pi 3 may struggle.

## Hosting your own fork

The repository must be **public**. Home Assistant clones it with no GitHub login.

Push this repo to GitHub. Change the `url` fields in `repository.yaml` and
`invisible_local_render/config.yaml` to your repo if you want. Bump `version` in
`invisible_local_render/config.yaml` whenever you want the store to offer an update.

Private GitHub repos will not work unless you copy the `invisible_local_render`
folder onto the HAOS **addons** share instead.

# Local render server

Protocol documentation and reference implementation for serving Invisible Computers
displays from your own machine.

## Firmware requirement

Local mode is not supported by older firmware versions. Firmware upgrades are rolled out gradually, 
contact info@invisible-computers.com for an expedited upgrade. 

## Protocol

The device wakes roughly every minute, connects to Wi-Fi, and makes one or two HTTP
GET requests against the configured base URL. **Use plain `http://`.** 
(The device uses HTTPS when in non-local cloud mode.)

### `GET <base>/render`

Some displays additionally include `?measured-temperature=<float>`.

Respond with either:

- **The full display buffer** (`width * height / 8` bytes, see below) — the device
  draws it, then calls `/ack`.
- **An empty body** — meaning "unchanged since the last confirmed render"; the device
  goes back to sleep without redrawing. 
  
Serving the buffer on every request works, but causes a visible full-screen refresh every wake cycle. 

To maximise long-term image quality of e-paper displays and prevent burn-in, 
make sure that a refresh is performed at least once a day.


If the display included a measured temperature in the url arguments, 
you may set the response header `Temperature-To-Assume`
(integer °C). E-Paper displays have temperature-dependent refresh protocols, 
the temperature you submit is the temperature that display refresh driver will assume. 
*By default, you can just mirror back the measured-temperature that the device submitted.*

A local device sends no authentication headers.

### `GET <base>/ack?software-version=<v>&device-type=<t>`

The two query parameters describe the device's firmware version and panel hardware
model. They are informational — you can ignore them.

Called after a successful draw. **Implement this** — it is what tells your server the
render actually reached the panel, so it can treat that render as confirmed and start
returning empty bodies. A server that ignores acks keeps serving a full buffer on every
request, and the display does a visible full refresh every wake cycle.

It is a two-phase commit: if the device downloads a buffer but fails to draw it, it
never acks, and your server should serve the same buffer again.

This endpoint has an additional optional response header: 
`Reset-Device: true` makes the device erase its configuration (factory reset). 
Serve an all-white render first so the screen ends up
blank.


## Reference server

`server.py` converts an image to the panel buffer. Pass a PNG on disk, or a URL that
returns an image (re-fetched on every `/render`).

```bash
pip install pillow numpy
python server.py image.png --display 7_5_inch --port 8080
python server.py --url http://192.168.1.10:8123/local/display.png --display 7_5_inch
```

`--display` accepts `7_5_inch` or `10_2_inch`. `--token` sends a Bearer token when
fetching `--url`. `--rotate-180` turns the picture upside down. Images that are
not the exact panel size are resized.

The image is converted to 1-bit with dithering.

## Buffer format

The body of a `/render` response is the raw e-paper buffer:

| Display           | Resolution | Buffer size |
|-------------------|------------|-------------|
| 7.5 inch display  | 800 × 480  | 48000 bytes |
| 10.2 inch display | 960 × 640  | 76800 bytes |

Starting from a 1-bit black/white image (white = 1):

1. **10.2 inch display only:** flip the image top-to-bottom. (A display that hangs
   the other way up needs the image turned 180° before this.)
2. Flatten to a pixel sequence in row-major order, then **reverse the whole sequence**.
3. Pack 8 pixels per byte, most significant bit first.

In Python: `numpy.packbits(numpy.flip(pixels) > 0).tobytes()` — see `server.py`.
The device rejects (and reboots on) any body whose size is neither 0 nor exactly the
buffer size.
