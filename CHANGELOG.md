# Changelog

## 1.22.1 (2026-12-28): Room pictures, three ways

- **⋯ → 🖼️ Room pictures** now has three choices (tap to cycle):
  - **off**: the 3D house as before.
  - **from the list**: the house stays as it is (turn, zoom, tap a light), and a room list sits beside it. Pick a room in the list to see it up close; **Whole floor** brings you back.
  - **list + tap a room**: as above, and tapping a room on the house opens it too.

## 1.22.0 (2026-12-28): Room pictures as an option

The 3D view is back to how it was in 1.17: turn and zoom freely, tap a light to switch it. Tapping a room does nothing unless you turn on the new setting.

- **🖼️ Room pictures (off by default).** In the editor: **⋯ → 🖼️ Room pictures**. When it's on:
  - A room list appears beside the 3D view. Tap a room (in the list or on the house) and it fades to a close view of that room, from the angle that shows it best (the TV and sofa face you).
  - Devices are round cyan dots. Tap a dot for a small control: on/off, brightness, and for shutters Open / Stop / Close and a position slider. Hold a dot to drag it somewhere else.
  - Shutters roll up and down on the windows, in the room and on the whole floor.
  - Doors are hidden inside a room, and tall wardrobes or bookshelves on the open side turn see-through.
  - Rooms get a rug, plants, a lamp and framed art for the picture only (nothing is added to your design).
  - **✏️** in the room list hides rooms you don't want in it.
  - Windows that look into another room show the inside of the house instead of a city view.
  - Switching a light fades smoothly with no flash.
- **📸 Render is off by default.** It made turning the house stick. It's still there as a button if you want it.
- The setting is saved in the design, so it applies to every screen.

## 1.21.0 (2026-12-26): Photo-like rooms, free

- **A long, high-quality render that's kept.** At the fixed angle, each room renders for longer (up to about 45 seconds, already good after 2), and the finished picture is saved on the device. The next time you open the same room, with the same lights, it shows at once. The last 24 pictures are kept.
- **A view in the windows.** In a room, the windows and glass doors look out on a city skyline: lit windows at night, sky and trees by day. The glass is clearer so the view shows through.
- **Evening mood.** At 🌙 Night the render gets a warm evening colour grade, and LED strips glow in their own colour.
- **More detailed furniture:**
  - Sofas and armchairs have soft rounded cushions, back cushions, legs and throw pillows. The corner sofa gets pillows too.
  - Rugs are woven, with a border.
  - Curtains hang in smooth folds.
- **Glowing dots.** Inside a room, devices show as small glowing dots with their icon. The room's name and the circles on the floor are hidden there, because the panel already shows them.
- A touch on the screen pauses the render for a moment, so buttons answer at once.
- Your design doesn't change.

**To get it:** HACS → Home 3D → Update, then reload (Ctrl/Cmd+Shift+R). On a phone or tablet, close the Home Assistant app completely and open it again.

## 1.20.0 (2026-12-26): Fixed angle by default, tap a room for its picture

- **The 3D view no longer turns or zooms by default.** The house is shown from one fixed angle, and nothing moves under your finger. That's much lighter on a tablet, and the picture becomes a 📸 render within a few seconds and stays.
- **Tap a room** (on the house or in the ▦ Rooms list) and it fades to that room, on its own, at the corner angle that shows it best. There's no camera flight, just a quick fade.
- **✕**, **Esc** or **🏠 Whole floor** fade back to the whole floor.
- **Free 3D is a setting.** In the editor: **⋯ → 🔄 Free 3D**. When it's on, you can turn and zoom like before, and the camera flies between rooms. The setting is saved in the design, so it applies to every screen.
- The hint at the top now says "Tap a room to see it".
- The wall display only turns the house slowly when Free 3D is on.
- On a phone, the room strip scrolls to the selected room.

**To get it:** HACS → Home 3D → Update, then reload (Ctrl/Cmd+Shift+R). On a phone or tablet, close the Home Assistant app completely and open it again.

## 1.19.0 (2026-12-26): 📸 Render, photo quality in 3D

- **The 3D view turns into a photo when it stands still.** Stop turning the house, and over a few seconds the picture is drawn again and again and blended into a render:
  - **Soft shadows**, like real sunlight rather than sharp cut-outs.
  - **Light from the whole sky**, so corners, the space under the bed and the area behind furniture get naturally darker.
  - **Lamps cast real shadows** in a focused room: chairs, beds and walls throw shadows from the lamp light.
  - **A soft glow** around lamps that are on, and smooth edges everywhere.
- A thin line at the bottom shows the progress. Move the house and it's live again straight away, then it renders again when you stop.
- **Device icons stay live on top**, so you can still tap and switch everything while the photo shows.
- **📸 Save photo** in the room panel saves the finished render as a picture, without the icons.
- **📸 Render** in the 3D bar turns it on or off (this device). It's on by default.
- Best look: focus a room, turn on 🌙 Night and the lights.
- A slow device stops a little earlier, after about 8 seconds. Your design doesn't change.

**To get it:** HACS → Home 3D → Update, then reload (Ctrl/Cmd+Shift+R). On a phone or tablet, close the Home Assistant app completely and open it again.

## 1.18.1 (2026-12-26): Room focus looks like a model

- **No more sliced edges.** Once the camera arrives, the room is drawn on its own, like an architect's model: its floor, its walls, its furniture and its devices, with clean edges all round. Pieces of the neighbouring rooms no longer show cut through at the sides. The two walls on your side stay open, and swap as you walk around the room.
- **More atmosphere:**
  - The room sits on a dark studio backdrop, with the list and panel in dark glass to match.
  - The sunlight is warmer and softer.
  - Lamps that are on glow like they do in a photo. The glow stays inside the room.
  - For the evening look, add 🌙 Night and turn the lights on. ✨ HD adds soft shading in the corners.
- On a narrow screen, the room list stays above the 3D buttons.

**To get it:** HACS → Home 3D → Update, then reload (Ctrl/Cmd+Shift+R). On a phone or tablet, close the Home Assistant app completely and open it again.

## 1.18.0 (2026-12-26): Room focus in 3D

- **Tap a room and the 3D view flies to it.** In 3D there's now a **▦ Rooms** list on the left. Pick a room, or on the dashboard tap a room's floor or furniture in 3D:
  - The camera swings to the room's corner and looks down at the angle that shows the whole room as large as possible.
  - The rest of the house is cut away. The two walls facing you open like a doll's house, and the far walls stay full height.
  - The shadows get sharper, because the sun's shadow covers only that room.
  - Device markers get smaller and quieter, so the room itself stands out.
- **A panel shows the room's devices.** Switch them from the panel, or turn all the room's 💡 lights on or off with one button. Temperature and humidity show at the top.
- **The room is never hidden under text.** The room fits into the free part of the screen: clear of the list, the panel, the bottom bar, and on the wall display the clock, weather, scenes and cameras.
- When you turn the room yourself, the walls on your side open and close as you go around.
- **🏠 Whole floor**, **✕** or **Esc** fly back to the whole floor. The ▦ Rooms heading folds the list away.
- On a phone, the list becomes a strip at the top and the panel a sheet at the bottom.
- Your design doesn't change.

**To get it:** HACS → Home 3D → Update, then reload (Ctrl/Cmd+Shift+R). On a phone or tablet, close the Home Assistant app completely and open it again.

## 1.17.1 (2026-11-28): Hebrew names in English, readable wall bar

- **Fixed: names written in Hebrew stayed in Hebrew in English mode.** Once you pick a language with 🌐, names made of common Hebrew words switch to English too ("תאורת מרפסת" → Balcony light, "תריס ראשי" → Main shutter, "טלוויזיה" → TV). Names with people's names stay as written. If you never press 🌐, nothing changes.
- **Fixed: the button bar on the wall display was dark text on a dark background** with the Northern lights, Midnight gold and Neon styles. The text now follows the style.

**To get it:** HACS → Home 3D → Update, then reload (Ctrl/Cmd+Shift+R). On a phone or tablet, close the Home Assistant app completely and open it again.

## 1.17.0 (2026-11-28): Dashboard in Hebrew or English

- **🌐 עברית / English in one tap.** The **🌐** button on the Rooms dashboard (and on the wall display's button bar) switches the dashboard text between English and Hebrew:
  - the buttons, headings and device states (On, Off, Cool, Open…)
  - the weather and the date
  - the 3D buttons, the room names in 3D, and the floor tabs
  - Hebrew turns the layout right-to-left.
- **Room, device and scene names are translated too** when they're made of common words ("Master bedroom" → חדר שינה הורים, "Kitchen light" → תאורת מטבח, "Bathroom 2" → חדר רחצה 2). Names it doesn't know, like people's names or brands, stay as you wrote them. Names already in Hebrew are left alone.
- Each device remembers its own choice. The card option `language: he` (or `en`) sets the starting language for a card.
- The design editor itself stays in English.

**To get it:** HACS → Home 3D → Update, then reload (Ctrl/Cmd+Shift+R). On a phone or tablet, close the Home Assistant app completely and open it again.

## 1.16.1 (2026-11-28): Rooms with the same name share a card

- **Rooms with the same name join together on the Rooms dashboard.** Give two rooms the same name, for example a kitchen drawn as two rectangles, and they show as one card: one name, the area added up, and all their devices. The room's 💡 button switches all of their lights. Capitals and extra spaces don't matter. Rename one to split them apart again. 2D and 3D don't change.

**To get it:** HACS → Home 3D → Update, then reload (Ctrl/Cmd+Shift+R). On a phone or tablet, close the Home Assistant app completely and open it again.

## 1.16.0 (2026-11-28): Wall-to-wall bathtub and laundry basket

- **🛁 Bathtub wall to wall.** A built-in bathtub with a tiled front, a tap and a shower on the wall, and a glass panel or shower curtain. Choose the side for the tap and the colour of the front tiles. Select it and tap **↔ Fit wall to wall** to stretch it between the two walls of the room, whichever way it's turned.
- **🧺 Laundry basket.** Woven wicker, fabric or plastic, square or round, open with clothes inside or with a lid, in any colour.

Both are in **Kitchen & bath** (search "bath" or "laundry").

**To get it:** HACS → Home 3D → Update, then reload (Ctrl/Cmd+Shift+R). On a phone or tablet, close the Home Assistant app completely and open it again.

## 1.15.1 (2026-11-28): Smaller clock, weather and buttons

- **📐 Separate sizes on the wall display.** ⚙ Settings now has **Clock size**, **Weather size** and **Scene buttons & info size**, each from Tiny to Huge. Weather and scenes can also stay "Like the clock". On a tablet they no longer have to look big next to the house.
- **🔽 One tap to make them smaller.** ⚙ Settings → **Make clock, weather & buttons smaller** sets all of them to Small in one go.
- **Fixed:** with a wall style on, some buttons in ⚙ Settings didn't respond.

**To get it:** HACS → Home 3D → Update, then reload (Ctrl/Cmd+Shift+R). On a phone or tablet, close the Home Assistant app completely and open it again.

## 1.15.0 (2026-11-28): Styles for the wall display, sharp 3D again

- **🎨 Styles for the wall display.** ⚙ Settings → 🎨 Style, with the same looks as the Rooms dashboard: **Northern lights**, **Apple**, **Liquid glass**, **Midnight gold**, **Neon**, **Nordic** or **Classic**. The background, the moving sky behind the house, the clock, weather, scene buttons and the button bar all change with it. It's saved in the design, so every wall screen gets it. The card option `wall_theme: aurora` (or `apple`, `glass`, `midnight`, `neon`, `nordic`) gives one card its own style.
- **Fixed: the 3D house looked less sharp after 1.14.2.** The house is always drawn at full sharpness when it's still. A device that's too slow draws lighter only while you move the house, then it's sharp again as soon as you let go.

**To get it:** HACS → Home 3D → Update, then reload (Ctrl/Cmd+Shift+R). On a phone or tablet, close the Home Assistant app completely and open it again.

## 1.14.2 (2026-11-28): Smoother 3D on tablets

- **Fixed: moving the 3D house on an iPad was slow and got stuck.** A tablet sends finger moves up to 120 times a second, and the house was redrawn for every one, so drawing fell behind your finger. Now it draws at most once per screen frame, so the house follows your finger right away.
- **Live updates no longer cause hiccups.** When a device changes in Home Assistant, the 3D view updates without resetting the drawing surface.
- **Adjusts itself to slower devices.** If a device still can't keep up while you move the house, it lowers its drawing resolution one step and remembers that on that device. A fast computer stays sharp.

**To get it:** HACS → Home 3D → Update, then reload (Ctrl/Cmd+Shift+R). In the app: Settings → Companion App → Debugging → Reset frontend cache, then reopen the app.

## 1.14.1 (2026-11-17): Wall display stays put on iPad

- **Fixed: dragging in 3D on an iPad jumped to another screen.** On the wall display, finger drags and pinches now stay inside the house. They no longer scroll Home Assistant behind it, start the app's pull-to-refresh or swipe back to another page. The Rooms dashboard still scrolls normally.
- **Fixed: a pinch could switch a device.** Lifting your fingers after a two-finger zoom no longer counts as a tap.
- **🔒 Lock the wall display.** ⚙ Settings → **Lock this screen on the wall display** keeps one device in the wall display: ✕ Exit is hidden, and it always opens there. Only that device is locked. To unlock, set it back to No. For a card, use `wall: lock` (or `wall_lock: true`).

**To get it:** HACS → Home 3D → Update, then reload (Ctrl/Cmd+Shift+R). In the app: Settings → Companion App → Debugging → Reset frontend cache, then reopen the app.

## 1.14.0 (2026-11-17): Dashboard styles

- **🎨 Styles for the Rooms dashboard.** Rooms → ✏️ Customize → 🎨 Style:
  - **Northern lights:** a night sky with slowly moving green and violet aurora, glowing tiles.
  - **Apple:** clean and calm like the Home app, white tiles when on, follows light/dark mode.
  - **Liquid glass:** frosted, see-through glass cards with light edges over moving color.
  - **Midnight gold:** black and gold, elegant serif title.
  - **Neon:** dark grid, cyan and pink glow.
  - **Nordic:** warm beige and terracotta, soft and quiet.
  - **Classic:** the original look.
- The style is saved with the design. Card option **`rooms_theme:`** gives one card its own style, for example a wall tablet with `rooms_theme: aurora`.
- Moving backgrounds stop when the device asks for reduced motion.
- **🏋️ Gym & fitness:** adjustable incline bench, dumbbells (pair, light/medium/heavy) and a weight plate tree.

**To get it:** HACS → Home 3D → Update, then reload the dashboard (Ctrl/Cmd+Shift+R). In the phone app: Settings → Companion App → Debugging → Reset frontend cache, then reopen the app. Your design is not touched.

## 1.13.0 (2026-11-17): Gym & fitness

- **🏋️ New palette group: Gym & fitness.** Pull-up & dip station (power tower), parallel bars for dips, multi-gym cable trainer with weight stack, squat rack with barbell and plates, dumbbell rack with 10 dumbbells, weight bench, exercise bike, rowing machine, kettlebells, standing punching bag and yoga mat. The treadmill moved here too.
- **Gym floor mats:** foam/rubber puzzle tiles, stretch them to any size, 5 colors and 50 cm, 60 cm or 1 m tiles.
- **New room floor: Rubber gym floor** (black rubber with colored flecks, 1 m tiles).
- **📷 No double cameras on the wall display.** In the Rooms view the cameras show only on top of the rooms, not also in the corner. In 2D and 3D the corner cameras are back. If you turned off 📷 Cameras in Rooms → ✏️ Customize, the corner cameras stay.
- README: clearer update steps (HACS, browser reload, phone app cache).

**To get it:** HACS → Home 3D → Update, then reload the dashboard (Ctrl/Cmd+Shift+R). In the phone app: Settings → Companion App → Debugging → Reset frontend cache, then reopen the app. Your design is not touched.

## 1.12.0 (2026-11-17): ✨ HD quality in Home Assistant

- **✨ HD button in the 3D bar.** Sharper photo textures (2K), crisp drawn tiles, full-resolution rendering, finer sun shadows and ambient occlusion (soft shading in corners and under furniture). It used to be only in Home 3D Studio.
- **Switches instantly**, without reloading the page, so you stay in the 3D view. Before, the Studio's HD button reloaded the page.
- **Off by default in Home Assistant** and remembered per device, so a wall tablet can stay light while a computer uses HD. The extra shading scripts load only when HD is first turned on.
- **Turn it off or hide it:** ⋯ → **HD quality** disables HD for everyone, ⋯ → **HD button in 3D** hides the button. Card option `hd: false` turns HD off on one card, `hd: true` starts it on.
- **Fix:** with HD on, the sky behind a zoomed-out house showed grey stripes. Gone.

## 1.11.0 (2026-11-16): Cameras on the Rooms dashboard

- **📷 Cameras on the Rooms dashboard.** Live camera pictures at the top of the Rooms view, refreshing like on the wall display (every 5 seconds by default, set in Wall settings). Tap one to see it big, with the pan-and-tilt arrows for Eufy and ONVIF cameras. The cameras come from the camera and doorbell devices on your plan and from the wall display's camera list.
- Tapping a camera button inside a room card also opens it big.
- **✏️ Customize** has a **📷 Cameras** switch, and hiding a camera device hides its picture too.
- Rooms without a name show their type (for example "Balcony / patio") instead of a blank title.

## 1.10.1 (2026-11-16): The Rooms dashboard on any dashboard

- New card option **`dashboard:`**. A Home 3D card on another dashboard (for example your main Overview) can now show your house: point it at your Home 3D dashboard, for example `dashboard: dashboard-home`, and add `view: rooms` for the Rooms dashboard. Before, such a card started empty.
- **Fix:** inside Home Assistant the card always opened in 3D, so `view: rooms` and `view: 2d` were ignored. They work now.
- README: how to add the Rooms dashboard as its own tab, or on another dashboard.

## 1.10.0 (2026-11-16): Choose what the dashboard shows

- **✏️ Customize the Rooms dashboard.** Tap **✏️ Customize** at the top of the Rooms view, then tap any device or a room's 👁 to hide or show it. You can also turn off the "lights on" button, the device count and the list of rooms without devices. Your choices are saved with the design.
- **Wall display buttons:**
  - The bar now has direct **2D**, **3D** and **▦ Rooms** buttons, instead of one button that cycled through them.
  - Pick which buttons appear in **⚙ Settings → Buttons on the bar**, for example to remove **💡 All lights**. **⚙ Settings** and **✕ Exit** always stay.
  - **⚙ Settings → ✏️ Choose rooms & devices** opens the Rooms customizing straight from the wall display.

## 1.9.0 (2026-11-16): Rooms dashboard

- **New view: ▦ Rooms**, next to 2D and 3D. The whole house as a dashboard, without the 3D:
  - A card for every room, grouped by floor, with the room's name, size and a button for each device in it.
  - Buttons show live states from Home Assistant (on/off, brightness, AC mode and temperature, shutter position, what's playing). Tap a light, switch or plug to switch it, or tap an AC, TV, lock or camera to open its Home Assistant controls.
  - **💡 2/3** on a room card switches all the lights in that room, and **💡 lights on · turn off** at the top switches off the whole house.
  - Temperature and humidity sensors show at the top of their room's card.
  - Works on phones, in dark mode and on the wall display (it keeps clear of the clock and weather).
- Open the card straight into a view with `view: rooms`, `view: 3d` or `view: 2d`. The wall display's **🔁 View** button now switches between 3D, Rooms and 2D, and **Wall settings → View** has a Rooms option.
- **Fix:** the wall display's view and **🏠 Whole house** buttons did nothing. They work again.

## 1.8.1 (2026-11-16): Wall view stays on when you touch it

- **Wall view no longer closes by accident.** Moving or pinching with your fingers on a wall tablet could close wall view. Now only the **✕ Exit** button closes it, and it asks for a second tap ("Tap again to exit") so a stray touch can't close it.
- Touch gestures in wall view no longer pull-to-refresh, swipe back or zoom the Home Assistant app.
- Wall view is remembered on each device: if the dashboard reloads, the tablet comes back to wall view by itself.

## 1.8.0 (2026-11-10): Ceiling fans, columns, lamps, and walls that line up

- **New items:**
  - **Column with niche shelves:** a pillar with an open niche on any side, 2–5 wooden shelves, and bottles or books & plants on them. Also works as a built-in shelf unit next to a TV.
  - **Ceiling fan:** 3, 4 or 5 blades, with or without a light. Good for Bond fans.
  - **Wall AC unit:** a split unit on the wall, or a ducted AC grille.
  - **Pendant lamp:** glass globe, dome or cone, hanging 50 cm to 1.1 m.
  - **Ceiling light:** round flush, linear LED bar, spot / track or recessed downlight.
  - **Range hood**, a steel chimney hood over the cooktop.
  - Things on the ceiling show in 3D with **Full-height walls**. With cut walls they are hidden, so they don't float in the air.
- **Walls you add line up by themselves.** Drag, stretch, rotate or add a **Wall** and it snaps onto the line of the house walls, and its ends run into the walls they meet, so the joins are clean in 2D and 3D. A free end stays where you put it.
- **More colors:**
  - **Dining table:** wood for the top, the legs (same as the top, black metal, white, steel or dark wood), the chair seat color and the chair legs color. You can also hide the chairs. The chairs are now real chairs in 3D with legs and a backrest.
  - **Dresser** and **TV unit:** a wood finish (light oak, natural oak, honey oak, rattan, walnut, dark wood, espresso, white, black) or any color you pick.
  - **Sink / vanity:** a cabinet color and a top color.

## 1.7.4 (2026-10-23): Scene buttons without a default icon

- Scene buttons on the wall display no longer add 🎬 (or ▶️ for scripts) when you don't give an emoji. Write your own as `scene.good_night | Good night | 🌙`, or leave it out for a text-only button.

## 1.7.3 (2026-10-23): Turn your cameras from the wall

- **Camera arrows:** tap a camera in the wall display to see it big. Pan-and-tilt cameras from **Eufy Security** or **ONVIF** now show ◀ ▲ ▼ ▶ arrows to turn them, and ⟳ for a full turn (Eufy).
- **Eufy cameras wake up by themselves:** when an Eufy camera has no picture yet, the card starts its live stream so a picture appears.
- **New guide:** [Cameras, including Eufy](README.md#cameras-including-eufy). It covers showing cameras on the wall, the arrows, and adding Eufy cameras to Home Assistant step by step (HACS, eufy-security-ws, go2rtc, a second Eufy account), with troubleshooting.

## 1.7.2 (2026-10-23): A better-looking weather card

- **New weather card design:** a big temperature with the town name, today's high and low and "feels like", drawn weather icons that move gently (turning sun, falling rain, flashing lightning), one row per day with a temperature range bar (and a dot for the temperature right now), and humidity, wind, sunrise and sunset at the bottom.
- **Weather look:** **Colourful**, a background that changes with the weather and time of day (blue sky, grey clouds, dark rain, purple storm, night blue…), or **Like the clock card** (frosted glass in your text colour).

## 1.7.1 (2026-10-23): Weather where you are

- **Weather for** setting in the wall display: **Where this tablet / phone is** (the new default), **Home**, **A person or phone in Home Assistant**, or **A Home Assistant weather entity** (as before).
- Location weather comes from [Open-Meteo](https://open-meteo.com) (free, no account): now, humidity, wind and the next days, plus the town name. It refreshes every 15 minutes.
- "Where this tablet / phone is" uses the device's GPS when the browser allows it (Home Assistant opened over **https**, for example with Nabu Casa). Otherwise it uses the location the Home Assistant app reports for the logged-in person, and falls back to your home.
- Only a rounded location (about 1 km) is sent to the weather service.

## 1.7.0 (2026-10-23): Wall display

- **⛶ Wall** button: the house fills the whole screen for a tablet on the wall, covering Home Assistant's sidebar and top bar. Tap three times to show the buttons (2D / 3D, Whole house, Night, All lights, Reset view, Wall settings, Exit).
- **Clock:** digital, analog or small, in any of 6 positions and 4 sizes, 24 or 12 hour, with seconds and date if you like, in any color, on a frosted-glass card or as plain text. Or no clock.
- **Weather:** current conditions, humidity and wind, plus the next 5 days (it falls back to twice-daily or hourly forecasts when that's all the integration has).
- **Scene buttons** for scenes, scripts, buttons and automations, with your own labels and emoji. One click adds all your scenes and scripts.
- **Camera pictures** that refresh every 2–30 seconds, in 4 sizes. Tap one to see it big. One click adds all your cameras.
- **Info:** any sensor values and a lights-on counter.
- **🧹 House only** hides the clock, weather, info, scenes and cameras at once. Each one can also be hidden on its own.
- **Screensaver** (black with a moving clock, or a dimmed house), **automatic night look** after sunset, **slow auto-rotate**, and it asks the browser to keep the screen on.
- **Card option `wall: true`** opens the card straight into the wall display.
- The wall settings are saved with your design in Home Assistant.

## 1.6.1 (2026-10-23): Walls around outdoor areas

- Outdoor rooms (Garden / lawn, Outdoor paving, Gravel yard, Parking) get a **Walls around this area** option: None (open, the default), Walls (full height), Low wall (1.2 m) or Railing. The Top / Right / Bottom / Left ticks still remove single sides, for example where two yards meet.

## 1.6.0 (2026-10-23): Pool, pergola & yard

- **New catalog group "Pool, pergola & yard":** louvered pergola, outdoor kitchen (gas or charcoal grill, sink, mini fridge), outdoor LED screen, garden / boundary wall with lights, outdoor steps, car, and a corner L-shaped sofa (in Living & media).
- **Outdoor room types:** Garden / lawn, Outdoor paving, Gravel yard and Parking. They have no walls and don't count toward the house area. New floor: outdoor grey porcelain 80 cm.
- **Pool:** water color, steps at either end, and a stone edge in any color, together with the electric cover / shade screen and underwater lights. A new pool has no cover until you choose one.
- **Gate:** the sliding track is only as long as needed.
- Designs made with other copies of the designer that use these items now open with the same look.

## 1.5.1 (2026-10-23): Any entity works with any button

- **Fix:** a button only worked when its entity matched the button type, so a **Light** linked to a Sonoff `switch.…`, or a **TV** linked to a `remote.…`, said "link it to a Home Assistant entity first". Now any entity works with any button.
- If the entity doesn't exist in Home Assistant, the panel now says so, so typos are easy to spot. Entity IDs are made lowercase automatically.

## 1.5.0 (2026-10-23): View mode

- **View mode for everyday use.** In Home Assistant, Home 3D now opens as just your house in 3D, with no editor panels. Drag to rotate, scroll or pinch to zoom, and tap a light to switch it. Other devices open Home Assistant's control window. Switch floors with the tabs at the top, and use Whole house, Night and All lights at the bottom.
- **✏️ Edit** (top right) brings back the designer, and **✓ Done** returns to view mode. Each device remembers your choice. Opening the page with `#edit` at the end of the address starts in edit mode.
- Leaving Preview or the catalog no longer resets the live on/off states in Home Assistant.

## 1.4.0 (2026-10-23): Pool with electric cover, and alarm

- **Swimming pool** (Balcony & outdoor) with an **electric slatted cover** on the water or an **electric shade screen** above it, underwater lights in any color, and a choice of tiles, edge stone and cover color.
- **Pool cover / screen** button (Doors, blinds & locks): link it to the cover entity and the 3D cover or screen opens and closes live with the real one, including half open.
- **Alarm** button (Sensors & cameras) for `alarm_control_panel` entities. It lights up when the alarm is armed or triggered. Tapping it opens Home Assistant's alarm keypad.

## 1.3.0 (2026-10-23): Electric gate

- **Electric gate** (Balcony & outdoor): sliding gate (with track and motor), swing gate with 2 leaves or 1 leaf, or roll-up garage door. Choose the style (horizontal slats, vertical bars or solid), color and height (1.2–2.4 m), plus an amber warning light that glows while it's open.
- **Opens live from Home Assistant.** Add the new **Electric gate** device (Doors, blinds & locks) next to it and link it to your gate's `cover.` entity. The 3D gate opens and closes with the real one, including half-open positions. Tapping the device opens Home Assistant's control window (no accidental opening). You can also set the position by hand: closed, half open or open.

## 1.2.1 (2026-10-23): Faster 3D

- **Smoother rotating and zooming.** Each piece of furniture, the walls and the soft floor shadows are drawn in far fewer pieces (about 40% fewer draw calls). The sun shadows are only redrawn when the house changes, not on every camera move. On high-resolution screens the 3D view renders at 1.5× instead of 2×.
- **Lamps cost nothing while they're off.** Only lights that are on add a lamp (in groups of 4, so switching stays instant).

## 1.2.0 (2026-10-23): Kitchen and glass closet

- **Kitchen chair** with 4 legs: table, counter or bar height, with backrest, low back or no back, and any seat and legs color.
- **Kitchen counter and island options:** cabinet color, countertop (dark stone, white marble, white quartz, black, wood), handles, and doors/drawers. The counter can get wall cabinets above it. The island can get a seating overhang, waterfall sides, and a sink or cooktop.
- **Tall kitchen cabinets** (built-in): pantry doors, built-in oven + microwave, or built-in fridge, at 2.0 / 2.2 / 2.4 m.
- **Handles** for all kitchen cabinets: steel bar, black bar, **big gold ring**, gold knob, or handleless (integrated groove).
- **Glass closet with LEDs:** glass doors, 1–6 glass shelves, LEDs under each shelf and/or side strips in any color, any frame color, filled with bags, shoes or folded clothes. It glows at night.
- **Clear shoe boxes** can have LEDs inside.

## 1.1.1 (2026-10-23): Instant light switching

- Turning a light (or any device) on or off in 3D is instant again. Only the changed light updates; the house isn't rebuilt and the realistic materials aren't recompiled. Live changes from Home Assistant update the same fast way.

## 1.1.0 (2026-10-23): Realistic 3D

- **Real photo textures.** Wood planks, herringbone parquet, concrete, decking, stone pavers, pebbles and grass use real CC0 textures from [Poly Haven](https://polyhaven.com), with depth and shine. Tiles, marble, terrazzo and carpet keep their exact sizes and colours and get real relief on grout lines and surfaces.
- **Wood grain and fabric** on furniture: tables, chairs, cabinets and stairs show wood grain, and sofas, armchairs and beds show a fabric weave in any colour. Walls have a subtle plaster surface.
- **Realistic light.** Filmic colours, a lower warm sun with sharper wall shadows, light and reflections from a real sky, and soft contact shadows where walls meet the floor and under furniture. Furniture edges are softly rounded. Metal, mirrors and glass reflect.
- **Nicer night mode.** Lamp light falls off more naturally and is less blown out.
- Textures download the first time they're used (about 2 MB each). Offline, the previous drawn textures are used.

## 1.0.0 (2026-10-22): Install with HACS

- **HACS support.** Add the repository to HACS as a **Dashboard** plugin, download it, and use the `custom:home-3d-card` card. There are no files to copy, and updates arrive through HACS.
- The card also appears in the **Add card** picker as **Home 3D**, with an optional `height` setting.
- It works on the default dashboard too, not only on dashboards with their own URL.

## 2026-10-22: Stairs that connect, and stair LEDs

- **Automatic opening in the floor above.** Straight and U-shaped stairs cut a matching hole in the floor above, with a glass railing on the open sides (the arrival side stays open). In 2D the upper floor shows it as "↓ stairs", and in 3D you can look down through it. Turn it off per stair with *Opening in the floor above → No*. Stairs that already sit inside an "Open to the floor below" stairwell don't get a second railing.
- **Stairs going down.** New *Direction* option on stairs: *Down to the floor below*. The stairs start on the current floor, cut an opening in it with a railing, and land exactly on the floor below. The lower floor shows them faded in 2D and fully in 3D.
- **Number of steps.** Stairs get a *Number of steps* option (*Auto* or 3–30). The panel shows the height of each step and warns when steps are too steep, too low, or too shallow to stand on.
- **Railing option.** Stairs get a *Railing* option: handrail + railing around the opening, only the handrail, only the opening railing, or none.
- **Stair LEDs.** *Under each step*, *Along the bottom* or *Both*, with a color picker. They glow and add a soft light, stronger in night mode.

## 2026-10-22: Search, zoom and new products

- **2D zoom and pan.** Mouse wheel or trackpad pinch zooms toward the cursor. Drag empty space (or right/middle-drag anywhere) to pan. Two-finger pinch works on touch screens. − / + / Fit buttons sit in the corner, and each floor keeps its own zoom.
- **Product search.** A search box above the catalog filters rooms, furniture and devices, and also matches related words (for example "garbage" finds the trash can). Enter adds the first result, Esc clears.
- **New: Makeup vanity.** Lit mirror (Hollywood bulbs, LED frame or none), optional stool and drawers, any color. The lights glow in night mode.
- **New: Sensor trash can.** Rectangular, round or double (recycling). 12 / 30 / 50 L. Steel, black or white. Glowing sensor light.
- **Fix:** the designer re-reads the dashboard before saving, so an edit made to the dashboard while Home 3D is open isn't overwritten.

## 2026-10-22: First release

- Floor designer running inside Home Assistant as a sidebar dashboard.
- 2D editor and 3D view (rotate, whole house, full-height walls, explode, night mode).
- Live device states, tap to toggle or open Home Assistant's control window, and the design saves into Home Assistant.
