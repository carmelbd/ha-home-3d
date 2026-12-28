# Home 3D: floor designer for Home Assistant

Draw your home, walk around it in 3D, and control your real devices from the plan. Everything runs inside Home Assistant as a dashboard in the sidebar. Install it with **HACS** in a couple of clicks; there's no add-on, nothing to copy and no coding.

![Whole house, exploded 3D view](screenshots/3d-explode.png)

## 🆕 What's new

**Now on HACS!** [Install with HACS](#install-with-hacs-about-2-minutes) and future updates arrive as one click. **Already installed by hand?** See [Updating](#updating-to-a-new-version). Your design is kept.

- **🖼️ Room pictures, as an option (1.22.0).** The 3D view turns and zooms freely again and tapping a room does nothing by default. Turn on **⋯ → 🖼️ Room pictures** to tap a room and see it up close with round control dots, rolling shutters, see-through wardrobes and a list of rooms you choose. 📸 Render is now off by default.

- **Photo-like rooms (1.21.0).** A view of the city in the windows (lit windows at night), a warm evening mood, sofas with cushions, woven rugs, curtains with folds and glowing device dots. Each room's render is kept on the device and shows at once next time.

![The living room in the evening](screenshots/evening-living.jpg)

- **Fixed angle, tap a room (1.20.0).** By default the 3D view stays at one angle: tap a room and it fades to a still, rendered picture of that room. (Replaced in 1.22.0 by the optional Room pictures setting.)

![Fixed angle: tap a room to see it](screenshots/fixed-angle.jpg)

- **📸 Render (1.19.0).** When the 3D view stands still, it turns into a photo-quality render within a few seconds: soft shadows, light from the whole sky, lamps casting shadows and glowing. Device icons stay live on top. **📸 Save photo** in the room panel saves it as a picture.

![Render: the bedroom at night with the lamps on](screenshots/render-night.jpg)

- **🎯 Room focus (1.18.0).** In 3D, pick a room from the **▦ Rooms** list, or tap it on the dashboard:
  - The camera flies to the room at the best angle, with the rest of the house cut away like a doll's house.
  - A panel beside it lets you switch everything in that room.
  - The room always fits clear of the clock, the weather and the panels.
  - The room stands on its own like a model, on a dark backdrop, with lit lamps glowing (1.18.1).

![Room focus: the bedroom with its device panel](screenshots/room-focus.jpg)
![Room focus on the wall display](screenshots/room-focus-wall.jpg)

- **🌐 Hebrew or English (1.17.0).** One tap on **🌐** switches the Rooms dashboard and the wall display between English and Hebrew (right-to-left), including the weather, the date and common room and device names. The card option `language: he` starts a card in Hebrew.
- **🔗 Same name, one card (1.16.1).** Rooms with the same name show as one card on the Rooms dashboard, with their devices and area together.
- **🛁 Wall-to-wall bathtub and laundry basket (1.16.0).** A built-in bathtub with a tiled front, a tap, a shower and a glass panel or curtain. **↔ Fit wall to wall** stretches it across the bathroom in one tap. There's also a laundry basket: wicker, fabric or plastic, open with clothes or with a lid.
- **🎨 Wall display styles (1.15.0).** The wall display gets the same looks as the Rooms dashboard: Northern lights, Apple, Liquid glass, Midnight gold, Neon and Nordic. Pick one in ⚙ Settings → 🎨 Style, or give a card `wall_theme: aurora`. The 3D house is sharp again when it's still.

![Wall display in the Northern lights style](screenshots/wall-style-aurora.jpg)
![Wall display in the Liquid glass style](screenshots/wall-style-glass.jpg)

- **⚡ Smoother 3D on tablets (1.14.2).** Moving the house on an iPad follows your finger instead of lagging and getting stuck. A slow device lowers its resolution a step by itself and remembers it.
- **🔒 Steady wall display (1.14.1).** On an iPad, dragging the 3D house no longer jumps to another screen, and a pinch no longer switches a device. ⚙ Settings → **Lock this screen on the wall display** keeps a wall tablet in the wall display, with ✕ Exit hidden. The card option `wall: lock` does the same.
- **🎨 Dashboard styles (1.14.0).** Give the Rooms dashboard a look: **Northern lights** (moving aurora in a night sky), **Apple** (clean, like the Home app, follows light/dark mode), **Liquid glass** (frosted glass cards over moving color), **Midnight gold**, **Neon** and **Nordic**, or keep **Classic**. Rooms → ✏️ Customize → 🎨 Style. The choice is saved with the design, so every screen shows it. A card can use its own style with `rooms_theme: aurora` (or `apple`, `glass`, `midnight`, `neon`, `nordic`).

<p><img src="screenshots/rooms-style-aurora.jpg" width="49%" alt="Rooms dashboard, Northern lights style"> <img src="screenshots/rooms-style-glass.jpg" width="49%" alt="Rooms dashboard, Liquid glass style"></p>

- **🏋️ More weights (1.14.0):** an adjustable incline bench, a pair of dumbbells and a weight plate tree, in Gym & fitness.
- **🏋️ Gym & fitness (1.13.0).** A new **Gym & fitness** group in the palette: a pull-up & dip station, parallel bars, a multi-gym (cable trainer), a squat rack with barbell, a dumbbell rack, a weight bench, treadmill, exercise bike, rowing machine, kettlebells, a standing punching bag, a yoga mat and **gym floor mats** (foam/rubber puzzle tiles in 5 colors, any size). Rooms also have a new floor: **Rubber gym floor**. Great for a balcony gym.
- **📷 No double cameras (1.13.0).** On the wall display, the camera pictures in the corner are hidden while you're in the Rooms view, because Rooms already shows them on top. They come back in 2D and 3D, and stay if you turned the cameras off in Rooms.
- **✨ HD quality (1.12.0).** A new **✨ HD** button in the 3D bar makes the house look more realistic: sharper photo textures, crisp tiles, finer shadows and soft shading in corners and under furniture. It switches instantly and is remembered per device, so a strong computer can use HD while a wall tablet stays light. It's off by default. Don't want it at all? ⋯ → **HD quality** disables it for everyone, ⋯ → **HD button** hides the button, and the card option `hd: false` turns it off on one card (`hd: true` starts it on). [More](#hd-quality)
- **▦ Rooms dashboard (1.9.0).** A new **Rooms** button next to 2D and 3D shows the whole house as a dashboard: a card for every room with its name, size and a button for each device, live from Home Assistant. Tap a light to switch it, tap an AC, TV or lock to open its controls, and use **💡 2/3** on a card to switch all the lights in that room. Temperature and humidity show at the top of each card. It also works on the wall display, and you can open the card straight into it with `view: rooms`. Tap **✏️ Customize** to hide rooms or devices you don't need there (1.10.0). Live camera pictures show at the top; tap one to see it big (1.11.0).

![The Rooms dashboard: a card for each room with its devices](screenshots/rooms-view.jpg)

- **🌀 Ceiling fans, columns and lamps (1.8.0).** New items: a column with niche shelves (bottles or books), a ceiling fan, a wall AC unit, pendant lamps, ceiling lights (round, linear LED, spots, downlights) and a range hood. Walls you add now snap onto the house walls with clean joins. The dining table, dresser, TV unit and vanity get wood and color options.

![Ceiling fan, column with a bottle niche and a round ceiling light](screenshots/new-items.jpg)

- **📷 Cameras you can turn (1.7.3).** Tap a camera on the wall display to see it big. Pan-and-tilt cameras (Eufy Security or ONVIF) get ◀ ▲ ▼ ▶ arrows to turn them and ⟳ for a full turn. Eufy cameras with no picture yet start their live stream by themselves. New guide: [Cameras, including Eufy](#cameras-including-eufy).

![Wall display with two cameras next to the clock and weather](screenshots/wall-cameras.png)

![A camera opened big, with arrows to turn it](screenshots/camera-arrows.png)

- **⛶ Wall display (1.7.0).** For a tablet on the wall: **⛶ Wall** fills the whole screen with just your house, covering Home Assistant's sidebar and top bar. Add a clock (digital, analog or small), weather with a 5-day forecast for where the tablet or phone is, scene buttons, live camera pictures and any sensor values, and put each one where you like. Buttons hide by themselves, and there's a screensaver and an automatic night look. **🧹 House only** hides everything except the house. [More below](#wall-display-tablet-on-the-wall).

![Wall display with clock, weather and scene buttons](screenshots/wall.png)

![The weather card in different weather](screenshots/weather-looks.png)

- **👆 View mode (1.5.0).** In Home Assistant it opens as just your house: rotate it and tap lights to switch them. **✏️ Edit** (top right) opens the designer.

- **🏊 Pool with electric cover, and alarm (1.4.0).** A swimming pool whose electric cover or shade screen opens and closes with the real one, plus an Alarm button.

![Pool with electric cover at night](screenshots/pool-night.png)

- **🚧 Electric gate (1.3.0).** Sliding, swing or garage gate that opens and closes in 3D together with your real gate in Home Assistant.

![Electric gates](screenshots/gates.png)

- **🍳 Kitchen and glass closet (1.2.0).** A kitchen chair with 4 legs in any colors, colors, countertops and handles for the kitchen counter and island (including a **big gold ring** handle), tall built-in kitchen cabinets with oven or fridge, and a glass closet with LED lights inside.

| Kitchen | Gold ring handles |
|---|---|
| ![Kitchen with island and chairs](screenshots/kitchen.png) | ![Tall cabinets with gold ring handles](screenshots/kitchen-gold-handles.png) |

- **✨ Realistic 3D (1.1.0).** Real photo textures for wood floors, parquet, concrete, decking, pavers and grass, wood grain and fabric on furniture, real sky lighting, sharper sun shadows, soft shadows in the corners and under furniture, and rounded furniture edges.

![Realistic 3D living room](screenshots/3d-realistic.png)

- **🪜 Stairs that connect to the floor above.** Stairs now cut a matching opening in the floor above automatically, with a glass railing around it, so they go up *through* the floor and look right in 3D. On the upper floor's 2D plan the opening shows as "↓ stairs". Don't want it? Set **Opening in the floor above → No**.
- **⬇️ Stairs going down.** Set a stair's **Direction → Down to the floor below** and it starts on the floor you're on, sinks through it and lands on the floor below (great for a basement). The floor gets the opening and railing automatically, and the floor below shows where the stairs land. In "Whole house" 3D it's one continuous staircase.
- **🔢 Choose the number of steps.** Stairs have a **Number of steps** option: *Auto* picks comfortable steps for you, or pick any number from 3 to 30. The panel shows how high each step is and warns you if they're too steep or too shallow.
- **Railing on or off.** Stairs have a **Railing** option: the handrail and the railing around the opening (default), only one of them, or no railing at all.
- **💡 LED lights on stairs.** Choose **Under each step**, **Along the bottom** or **Both**, in any color. They glow, especially in 🌙 night mode.
- **Zoom in 2D.** Scroll or pinch on the plan to zoom in on a room, and drag empty space to move around. There are also **− / + / Fit** buttons in the corner. Phones and tablets support two-finger pinch. Each floor remembers its own zoom.
- **🔍 Search products.** A search box sits above the catalog. Type `light`, `sofa`, `trash`… and only the matches show. **Enter** adds the first one, **Esc** clears.
- **💄 Makeup vanity** (Bedroom, closet & office). It has a mirror with Hollywood bulbs or an LED frame that glow in night mode, plus optional stool and drawers, in any color.
- **🗑️ Sensor trash can** (Kitchen & bath). It comes rectangular, round or as a double recycling bin, in 12 / 30 / 50 L, in steel, black or white, with a glowing blue sensor light.
- **Safer saving.** If the dashboard is edited while Home 3D is open, saving no longer overwrites that edit.

| Stairs through the floor | Stairs going down | Stair LEDs at night |
|---|---|---|
| ![Stairs opening with railing](screenshots/stairs-opening.png) | ![Stairs going down to the basement](screenshots/stairs-down.png) | ![Stair LEDs glowing at night](screenshots/stairs-led-night.png) |

| Zoom + search | Vanity and trash can | …at night |
|---|---|---|
| ![Zoom and search](screenshots/2d-zoom-search.png) | ![Makeup vanity and sensor trash can](screenshots/3d-vanity-trash.png) | ![Vanity bulbs glowing at night](screenshots/3d-vanity-night.png) |

The full list of changes is in [CHANGELOG.md](CHANGELOG.md).

## What it does

- **Design your home.** Draw rooms, walls, doors, windows and stairs. Add any number of floors (and a basement), then furnish it from a catalog of sofas, beds, kitchens, plants, a makeup vanity, a sensor trash can and more. Use 🔍 search to find things fast.
- **Zoom in 2D.** Scroll or pinch to zoom, drag to move around, or use the − / + / Fit buttons.
- **Look around in 3D.** Drag to rotate, right-drag to pan and scroll to zoom. You can show one floor or the whole house, use full-height walls, or "explode" the floors apart.
- **Day or night.** 🌙 Night mode darkens the house so you can see which lights are on.
- **Control your devices.** Place lights, switches, ACs, shutters, TVs, sensors, cameras and more, and link each one to a Home Assistant entity.
  - Tap a light or switch to turn it on or off.
  - Tap anything else (AC, TV, shutter, sensor) to open Home Assistant's normal control window.
  - "All lights" switches every light on the floor at once.
- **Live.** Lights glow when they're really on, and the plan updates by itself when something changes in your home.
- **Saves to Home Assistant.** The design is stored in Home Assistant, so it's the same on your computer, phone and tablet.

| Night mode | 2D editor |
|---|---|
| ![Night mode](screenshots/3d-night.png) | ![2D editor](screenshots/2d-editor.png) |

## Install with HACS (about 2 minutes)

[![Open your Home Assistant instance and add this repository to HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=carmelbd&repository=ha-home-3d&category=plugin)

### 1. Download it in HACS

- **Easiest:** click the button above, choose your Home Assistant, then **Add** → **Download**.
- **Or by hand:** in Home Assistant open **HACS** → ⋮ (top right) → **Custom repositories**. Paste `https://github.com/carmelbd/ha-home-3d`, choose type **Dashboard**, and click **Add**. Then search HACS for **Home 3D** and click **Download**.

HACS adds the card to your dashboards automatically. If it asks you to reload the page, do it.

### 2. Add the Home 3D dashboard

1. Go to **Settings → Dashboards → + Add dashboard → New dashboard from scratch**. Name it **Home 3D** and pick an icon (`mdi:home-floor-3` looks nice).
2. Open the new dashboard, click ✏️ (top right) → ⋮ → **Raw configuration editor**, replace everything with this, and save:

```yaml
views:
  - title: Home 3D
    path: home
    type: panel
    cards:
      - type: custom:home-3d-card
```

3. Open **Home 3D** in the sidebar. That's it. It opens in **view mode**: drag to rotate, scroll or pinch to zoom, and tap a light to switch it. Tap **✏️ Edit** (top right) to change the design and **✓ Done** to go back.

**Want the Rooms dashboard as its own tab?** Add a second view to the same dashboard (in the raw configuration editor, under the first one):

```yaml
  - title: Rooms
    path: rooms
    type: panel
    cards:
      - type: custom:home-3d-card
        view: rooms
```

**Or in another dashboard** (for example your main Overview): add the card there and tell it where your design is with `dashboard:`. That's the address of your Home 3D dashboard, the part after the first `/` in its URL (for `http://homeassistant.local:8123/dashboard-home/home` it's `dashboard-home`):

```yaml
type: custom:home-3d-card
view: rooms
dashboard: dashboard-home
height: 800px
```

The card is also in the normal **Add card** list, under the name **Home 3D**. It works best in a view of type **Panel (single card)**, which gives it the whole screen. In other views you can set its height, for example `height: 700px`.

<details>
<summary><b>Without HACS (manual install)</b></summary>

1. Download [`floor-designer.html`](floor-designer.html) and put it in the **`www`** folder inside your Home Assistant config folder (the folder with `configuration.yaml`). If there's no `www` folder, create it and restart Home Assistant once. You can use the *File editor* or *Samba* add-on, or Finder, Explorer or Cyberduck on a NAS.
2. Make the dashboard as in step 2 above, but use this card instead:

```yaml
      - type: iframe
        url: /local/floor-designer.html?v=1
```

To update later, replace the file and raise `?v=1` to `?v=2` so browsers and the phone app load the new copy.
</details>

### 3. Design your home

- Start from the example house with ⋯ → **Load example home**, or begin empty with ⋯ → **Start from empty floors**.
- Pick a device and type its entity in **Entity ID**. Your entities show up as suggestions while you type.
- Use **2D** to edit precisely and **3D** to look around. In 2D, **▶ Preview** lets you tap devices without moving them.

## Wall display (tablet on the wall)

Tap **⛶ Wall** (top right). The house fills the whole screen, covering Home Assistant's sidebar and top bar, and you can still rotate it and tap devices. Tap the screen three times to bring back the buttons, then **⚙ Wall settings** or **✕ Exit**.

In **⚙ Wall settings** you can choose:

- **The house:** 3D or 2D, whole house or one floor, cut-away or full-height walls. It can turn slowly by itself, and the night look can switch on after sunset. Room names and device buttons can be shown or hidden, and tapping a device can control it or do nothing (view only).
- **Clock:** digital, analog, small or none. Choose the position, size, 24 or 12 hour, seconds, date, color, and a frosted-glass card or plain text.
- **Weather:** a card with the temperature, today's high and low, "feels like", animated weather icons, a row per day with a temperature bar, and humidity, wind, sunrise and sunset. Choose **Colourful** (the background follows the weather and time of day) or **Like the clock card**, and now plus the next days, or now only. **Weather for:** where this tablet or phone is (its GPS when Home Assistant is opened over https, otherwise the location the Home Assistant app reports for you), your home, a chosen person or phone, or a Home Assistant weather entity. Location weather comes from [Open-Meteo](https://open-meteo.com), free and with no account; only a rounded location (about 1 km) is sent.
- **Info:** any values (for example `sensor.pool_temperature | Pool`) and a lights-on counter.
- **Scenes:** big buttons for scenes, scripts and buttons, one per line as `entity | label | emoji`. **＋ Add all my scenes & scripts** fills the list for you.
- **Cameras:** pictures that refresh every 2–30 seconds, in 4 sizes. Tap one to see it big. Pan-and-tilt cameras (Eufy Security or ONVIF) get ◀ ▲ ▼ ▶ arrows there to turn them. **＋ Add all my cameras** fills the list for you.
- **Positions:** every part has its own place (6 spots) or **Hidden**. **🧹 House only** hides everything at once, and **✨ Show clock, weather & info** brings it back.
- **Buttons:** show when you tap and then hide, stay hidden (tap 3 times), or always show.
- **Screensaver:** after 2–30 minutes, black with a slowly moving clock or a dimmed house. Tap to wake.

To open straight into the wall display, give the card `wall: true`:

```yaml
type: custom:home-3d-card
wall: true
```

**Sizes:** ⚙ Settings has a separate size for the clock, the weather and the scene buttons (Tiny to Huge). **🔽 Make clock, weather & buttons smaller** sets them all to Small, which suits an iPad.

**Styles:** ⚙ Settings → 🎨 Style changes the whole look of the wall display: Northern lights, Apple, Liquid glass, Midnight gold, Neon, Nordic or Classic. For a style on one card only, add `wall_theme: glass` (or `aurora`, `apple`, `midnight`, `neon`, `nordic`).

To keep a wall tablet in the wall display for good, use `wall: lock`. It always opens there and ✕ Exit is hidden. You can also lock one device from **⚙ Settings → Lock this screen on the wall display**. While the wall display is on, finger drags stay inside the house, so they can't scroll Home Assistant behind it or swipe to another page.

```yaml
type: custom:home-3d-card
wall: lock
```

To open the card straight into a view, add `view: rooms` (the Rooms dashboard), `view: 3d` or `view: 2d`. On the wall display, the **2D**, **3D** and **▦ Rooms** buttons switch views, and **⚙ Settings → View** picks the one it starts with. **⚙ Settings → Buttons on the bar** chooses which buttons the bar shows.

**Tips for a wall tablet:** use the Home Assistant app and turn on its full-screen option, and set the tablet's Auto-Lock to **Never** (or use Guided Access on an iPad) so the screen stays on. Camera pictures are snapshots that refresh, not smooth video. See [Cameras, including Eufy](#cameras-including-eufy).

## Cameras, including Eufy

### Show cameras on the wall display

1. Tap **⛶ Wall**, tap the screen 3 times, then **⚙ Wall settings → Cameras**.
2. Tap **＋ Add all my cameras**, or write one per line as `entity | label`:
   ```
   camera.balcony | Balcony
   camera.entryway | Entryway
   ```
3. Choose **Cameras position** (for example the same corner as the clock or weather; they stack), **Camera size** (Small, Medium, Large, Huge) and **Refresh picture every** (2, 5, 10 or 30 seconds).

Tap a camera to see it big. The big picture refreshes every second.

### Turn the camera (pan and tilt)

When a camera can turn, the big view shows arrows in the corner:

| Button | What it does |
|---|---|
| ◀ ▶ | Turn left or right, one step per tap |
| ▲ ▼ | Tilt up or down, one step per tap |
| ⟳ | Full 360° turn (Eufy only) |

The card finds out by itself which cameras can turn (from Home Assistant's entity list):

- **Eufy Security** cameras use `eufy_security.ptz_left`, `ptz_right`, `ptz_up`, `ptz_down` and `ptz_360`.
- **ONVIF** cameras use `onvif.ptz` with a short move.

Other cameras show no arrows.

You can do the same from Home Assistant itself: **Developer tools → Actions → Eufy Security: PTZ left**, target `camera.your_camera`. The Eufy app can also save preset positions, and **Eufy Security: Preset position** jumps to them.

### Add Eufy cameras to Home Assistant

Eufy cameras that are in Apple Home can't simply be shared to Home Assistant. A HomeKit camera can only be paired to one hub, and Home Assistant's HomeKit integration gives still pictures only. Use the **Eufy Security** integration instead. Your cameras stay in Apple Home and the Eufy app too.

You need three parts:

| Part | What it is | Where it runs |
|---|---|---|
| **Eufy Security** integration | Makes `camera.*`, motion sensors, switches and pan/tilt actions in Home Assistant | Home Assistant (from HACS) |
| **eufy-security-ws** | Logs in to your Eufy account and talks to the cameras | Add-on, or a Docker container |
| **go2rtc** | Relays the live video so Home Assistant can show it | Add-on, or a Docker container |

**1. Make a second Eufy account (recommended).** Eufy doesn't like one account logged in from two places, so your phone or Home Assistant can get logged out at random.
1. In the Eufy app, sign up a new account with another email. A Gmail `+` address works, like `you+eufy@gmail.com`.
2. In your main account, open **Me → Family & Guests** (or **Home Sharing**) **→ Add** and invite the new email.
3. Choose your cameras and give **Admin** rights. With guest rights, Home Assistant can watch but can't turn the camera.
4. Log in to the new account once and accept the invite.

**2. Install the integration.**
1. In **HACS**, search **Eufy Security** (by fuatakgun) and tap **Download**.
2. Restart Home Assistant: **Settings → System → ⏻ → Restart**.

> **"You can add this integration by adding it to your configuration.yaml"?** You picked the built-in **Eufy** integration, which is for old Eufy bulbs and plugs. The camera one is **Eufy Security**, and it only shows up after the HACS download and a restart.

**3. Start eufy-security-ws and go2rtc.**

- **With Home Assistant OS (you have Settings → Add-ons):**
  1. Add the repository `https://github.com/bropat/hassio-eufy-security-ws` and install **eufy-security-ws**.
  2. Enter the second account's email, password and country.
  3. Also install **go2rtc** (or the WebRTC add-on).
- **Without add-ons (Home Assistant Container):** run them with Docker on any computer that stays on. It can be the Home Assistant machine itself:

  ```sh
  docker run -d --name eufy-security-ws --restart unless-stopped \
    -p 3000:3000 -v ~/eufy-security-ws-data:/data \
    -e USERNAME="second-account-email" -e PASSWORD="second-account-password" \
    -e COUNTRY="IL" bropat/eufy-security-ws:latest

  docker run -d --name go2rtc --restart unless-stopped \
    -p 8554:8554 -p 1984:1984 -p 8555:8555/tcp -p 8555:8555/udp \
    -v ~/go2rtc-config:/config alexxit/go2rtc:latest
  ```

  - Use your own country code.
  - On a Mac, use `-p` like above, not `--network host`. Docker on a Mac doesn't open host-network ports to the rest of your network.
  - If port 3000 is already taken, use `-p 3001:3000` and port `3001` below.
  - The `/data` folder keeps the Eufy login across restarts.
  - Check it worked with `docker logs eufy-security-ws`. You should see `Connected to station …` for each camera.

**4. Connect it.**
1. Open **Settings → Devices & Services → Add Integration → Eufy Security**.
2. **Host:** the address of the computer running eufy-security-ws. Use `127.0.0.1` only if it's the Home Assistant machine itself. **Port:** `3000` (or the one you chose).
3. For live video, open **Eufy Security → Configure** and set **RTSP server address** to the address of the computer running go2rtc.

Each camera now has:
- a `camera.*` entity
- motion, person, pet and sound sensors
- switches (camera on, status light, night vision, RTSP)
- the pan/tilt actions

**Troubleshooting**

| You see | Fix |
|---|---|
| Integration setup says **auth** or "Connection to add-on was broken" | Home Assistant can't reach eufy-security-ws. Check the host and port, that the container is running, and (on a Mac) that you used `-p`, not host network. |
| Camera shows no picture / `camera_proxy` gives an error | The camera has no picture until motion or a live stream. The card starts the stream for you. By hand: **Eufy Security: Start P2P livestream**. If the log says `Connection refused, rtsp://…:8554`, go2rtc isn't reachable: set **RTSP server address** (step 4). |
| Arrows don't move the camera | The Eufy account needs **Admin** rights on that camera (step 1). |
| Your phone gets logged out of Eufy | Use the second account (step 1). |

### Other cameras

- **RTSP cameras:** many cameras have an RTSP option in their app. In the Eufy app this is **NAS (RTSP)** on supported models. Add them with **Add Integration → Generic Camera** and a URL like `rtsp://user:password@camera-ip/live0`.
- **ONVIF cameras:** add them with the **ONVIF** integration. If they can turn, they get the arrows too.

## HD quality

**✨ HD** in the 3D bar switches between normal and high quality, instantly, without reloading. HD loads bigger textures (about 2K instead of 1K), draws at full screen resolution with finer shadows, and adds ambient occlusion (soft shading where walls meet floors and under furniture). It needs more from the device, so it's **off by default** and each device keeps its own choice.

| Where | What it does |
| --- | --- |
| **✨ HD** button (3D bar) | On/off on this device. Remembered in this browser. |
| ⋯ → **HD quality: allowed / disabled** | Disabled turns HD off on every device and hides the button. Saved with the design. |
| ⋯ → **HD button in 3D: shown / hidden** | Hides the button and keeps each device as it is. Saved with the design. |
| Card option `hd: false` | HD off on this card, button hidden. Good for a slow wall tablet. |
| Card option `hd: true` | This card starts in HD, until someone switches it off with the button on that device. |

```yaml
type: custom:home-3d-card
view: 3d
hd: false
```

## Good to know

- **Saving needs an admin user.** Changes are saved into the dashboard itself, and Home Assistant only lets admins change dashboards. Other users can still view and control.
- **Backup or share a design:** ⋯ → **Save design file** / **Open design file**.
- **It needs internet** the first time it loads, because the 3D engine (three.js) and the photo textures (free CC0 textures from [Poly Haven](https://polyhaven.com)) are downloaded. Without internet it still works with simpler drawn textures.
- You can also open `floor-designer.html` on its own, outside Home Assistant, to play with a design. Devices are then simulated and the design is saved in that browser only.

## Updating to a new version

Your design is stored in Home Assistant, not in the plugin, so updating never touches it. Nothing in your design or dashboard needs to change: new features show up on their own.

**With HACS (3 steps):**

1. **Get the update.** Open **HACS**, find **Home 3D**, and click **Update** (it may also show under **Settings → Updates**). Don't see it? In HACS, open Home 3D, click **⋮ → Update information**, wait a few seconds and look again.
2. **Load the new version in the browser:** press **Ctrl+Shift+R** (Mac: **Cmd+Shift+R**) on the dashboard.
3. **On the phone or tablet app:** **Settings → Companion App → Debugging → Reset frontend cache**, then close the app completely and open it again. A wall tablet in a kiosk browser needs a reload too.

To check what you have: HACS → Home 3D shows the installed version. The newest version and what changed are in the [CHANGELOG](CHANGELOG.md).

- **Manual install:** see "Without HACS" above.
- **Moving from the manual install to HACS:** install with HACS, then in your existing Home 3D dashboard's raw configuration editor replace the `type: iframe` card (and its `url:` line) with `type: custom:home-3d-card`. Keep everything else, including the `floor_designer:` part, which is your design. You can then delete `floor-designer.html` from `www`.

## License

MIT. Use it, change it and share it.
