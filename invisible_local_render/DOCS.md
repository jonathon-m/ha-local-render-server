# Invisible Local Render

Points an Invisible Computers e-paper display at this add-on instead of the
cloud. The add-on fetches a PNG from a URL on your Home Assistant network,
converts it to the panel buffer, and serves `/render` and `/ack`.

## Configuration

- **Image URL** — HTTP endpoint that returns an image. Examples:
  - Local file in `/config/www`: `http://homeassistant:8123/local/display.png`
  - Camera snapshot: `http://supervisor/core/api/camera_proxy/camera.your_camera`
  - Any other LAN API that returns PNG/JPEG
- **Display size** — `7_5_inch` (800×480) or `10_2_inch` (960×640)
- **Rotate 180°** — turn this on if the picture appears upside down (some
  displays with a USB connector hang the other way up)
- **Bearer token** — optional. Leave empty for `/local/` files. For Home
  Assistant REST API URLs the add-on sends the supervisor token automatically.

Images that are not the exact panel size are resized.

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

## Device setup

1. Start this add-on and confirm port **8080** is mapped in the add-on Network
   settings.
2. On the display, use **Set up a local device** and enter
   `http://<home-assistant-lan-ip>:8080`.
3. Use plain HTTP, not HTTPS.

The display must already have firmware that supports local mode.
