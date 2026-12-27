# Brisa Studio

Design 800 × 480 e-paper screens with data from Home Assistant and your own images. Your projects, themes and schedules stay in your home. Studio 0.8.5 pairs with Brisa Daylo STL (BF-75-GS04STL) running test firmware 1.10.0, 1.11.0 or 1.12.x. PNG and BMP export also works without a frame.

If you installed **Brisa Studio TEST**, leave its frame ports blank and skip pairing. Use the editor, preview and exports with your Home Assistant data. The test app has a separate library.

## Open Studio

As a Home Assistant administrator, start Brisa Studio and select **Open web UI**. Turn on **Show in sidebar** on the app page to open Studio directly from the Home Assistant sidebar next time.

## Connect a frame

Facing the back of the frame, look for the two buttons. **Config** is the button on the right with a gear icon. **Reset** is on the left.

If the frame already knows your home Wi-Fi, skip to pairing in Studio. For a new frame, set up Wi-Fi first.

1. **On the frame**, wait for the welcome screen to finish refreshing. Press **Config** briefly and wait for two QR codes.
2. **With your phone**, scan the **left QR code** to join the temporary `Brisa-…` network. If the setup page does not open automatically, scan the **right QR code** or open `http://192.168.4.1/` in your browser.
3. **In your phone’s browser**, select **Home Assistant**, choose your home Wi-Fi, enter its password and tap **Save & connect**. Reconnect your phone to your home Wi-Fi. The frame waits for Studio for 3 minutes.

### Pair in Studio

1. Open **Frames → Add frame** in Brisa Studio or choose **Display on…** on a saved screen. Wake one frame at a time.
2. If the frame is still waiting for Studio after Wi-Fi setup, the code appears automatically. If the frame is asleep, press **Config** briefly.
3. Choose a saved screen or playlist, then enter the six digits on the e-paper within two minutes. Choose a room name or keep the suggested name. Repeat for a second frame.

The frame fetches a single screen every 15 minutes. A playlist sets its own wake times. Press Config briefly to fetch the current screen immediately. If Studio is unavailable, the panel keeps its last image and retries automatically.

If no code appears, check both devices are on the same local network. Hold Config for around three seconds, scan the QR code and select Home Assistant. Under **Can’t find Studio?** enter the local IPv4 address of your Home Assistant, then save. Use the default local ports 8275 (TCP and UDP) and 8276 (TCP). Keep them off the public internet.

To return to Brisa, hold Config for around three seconds, open setup on your phone, select **Brisa** and save. The frame keeps its Studio pairing.

## Disconnect and add a frame again

**Check the firmware and mode first.** A 10-second hold resets the frame and erases Wi-Fi settings in Brisa mode and on firmware 1.10.0 or 1.11.0. Updating Studio does not update the frame. Find the firmware version under **Frames**. If it is missing after Studio restarts, briefly press **Config** to send a new report. If in doubt, [use your phone](#disconnect-with-your-phone).

### Daylo STL 1.12.x in Home Assistant mode

Choose either method. Both keep your Wi-Fi, Home Assistant mode and Brisa settings. Your screens and playlists stay in Studio.

- **From the frame**, hold **Config** for 10 seconds, then release it. When Studio confirms, the frame shows “Disconnected from Home Assistant.” If Studio cannot be reached, the frame still clears its own pairing and shows “Disconnected locally”. If the old entry is still listed in Studio, choose **Frames → Frame settings → Disconnect frame** to remove it.
- **From Studio**, choose **Frames → Frame settings → Disconnect frame** and confirm. Access ends immediately. A sleeping frame keeps its last image. On its next successful contact with Studio it shows “Home Assistant access revoked”, clears the pairing and stops retrying. To wake it sooner, press **Config** briefly.

Loss of Wi-Fi or a Home Assistant outage leaves the pairing intact. Studio can confirm up to 256 recent disconnections for 90 days each. If the frame has been offline too long to receive confirmation, disconnect it directly on the frame.

### Disconnect with your phone

This also works on older firmware.

1. If the frame is still listed in Studio, open **Frames → Frame settings → Disconnect frame** and confirm.
2. Hold **Config** on the frame for about **3 seconds**, then release it. Wait for two QR codes.
3. Scan the **left QR code** to join the `Brisa-…` network. If the setup page does not open automatically, scan the **right QR code** or open `http://192.168.4.1/`.
4. Choose **Home Assistant → Disconnect from Studio → Save & disconnect**. The frame clears the old pairing and keeps your home Wi-Fi settings. Reconnect your phone to your home Wi-Fi.

### Pair again

When the frame is ready, choose **Frames → Add frame** in Studio. Briefly press **Config**, select a screen or playlist and enter the new six-digit code within 2 minutes. Check the name and choose **Done**. If you use a custom Home Assistant address, you may need to enter it again under **Can’t find Studio?**.

## Choose a language

Open the web UI and select **EN** in the top bar. The language is shared by all administrators of this installation and applies to generated images too. Studio keeps the text you write, entity names, calendar entries and tasks in their original language. Units and time zone come from Home Assistant.

- **Deutsch** – Wähle oben **EN → Deutsch**. Öffne eine Vorlage, wähle eine Kachel und verknüpfe sie mit einer Entität. Klicke auf **Speichern** und dann auf **Vorschau**.
- **Polski** – Wybierz na górze **EN → Polski**. Otwórz gotowy ekran, wybierz kafelek i wskaż encję. Kliknij **Zapisz**, potem **Podgląd**.
- **Français** – Sélectionnez **EN → Français** en haut de l’écran. Ouvrez un modèle, choisissez une tuile et associez-lui une entité. Cliquez sur **Enregistrer**, puis sur **Aperçu**.
- **Español** – Selecciona **EN → Español** en la barra superior. Abre una plantilla, elige una tarjeta y asígnale una entidad. Pulsa **Guardar** y después **Vista previa**.
- **Português** – Selecione **EN → Português** na barra superior. Abra um modelo, escolha um mosaico e associe uma entidade. Selecione **Guardar** e depois **Pré-visualização**.

## Your first screen

1. Choose a template or start with a blank layout. Studio suggests templates based on the entities it finds. You can also start with an image or a note without linking an entity.
2. Select a tile and search for an entity by name, area or ID. Drag a border to resize the tile. Drag the middle of one tile onto another to swap their contents.
3. Open **Themes** and pick Nimbus Mono, Classic or Contrast. Set the default font and icon colour, then customise the icon style, shadows and borders. Classic now uses Lato. Existing projects keep Caladea if you saved them with it. Select Classic again or change just the font to switch to Lato.
4. Select a tile and find **Widget appearance**. Choose from 14 local fonts and three icon colours (black, dark grey and light grey). Choose **From theme** for the font or **Theme** for the colour to follow the screen defaults again.
5. Turn on **Show icon** and open the picker below it to search 1,695 local Lucide icons. Common icons have translated names. Search the rest by their English Lucide names. Choose **Automatic** to follow the entity or the weather conditions. **Show label** and **Show icon** work independently. Hiding a label keeps its text. Image tiles start with both options off.
6. Turn on **Status bar** to show battery level, time and date. A preview with no battery reading shows a question mark in the battery icon. The assigned frame displays its reported percentage, including 0%.
7. Choose **Save**, then **Preview**. Download the PNG or BMP to see the full image in four shades of grey. Studio generates it locally. The first preview may take a little longer while Chromium starts.

Choose **Save & Display** to save changes and pick a frame in one step. If you close the picker, your edits stay saved and current assignments stay in place. Frames already using the screen will also get its updated contents on their next scheduled fetch. If you have no frames, choose **Add frame** in the picker.

To edit a saved theme, select it under **Themes**, change its appearance and choose **Save theme changes**. Confirm **Replace theme** to keep its name or enter another name to save a copy. Existing screens keep their saved appearance.

## Ready-made templates

Open **Screens → Gallery** to preview eight templates with sample readings. You can also find them on the welcome page or under **Screens → New screen → Template**. Pick a template, choose your Home Assistant entities and select **Create a copy**. You edit only your copy. The template and your existing screens stay intact.

- **Good night** lists open doors and windows, lights left on and unavailable devices.
- **Time to air out the house?** shows CO₂, humidity and indoor and outdoor temperatures. You can use the current temperature from a weather entity outdoors.
- **My solar power** pairs Energy Flow with a home consumption chart. Select two different power sensors in W or kW. A battery percentage adds a separate gauge.
- **Family board** combines today’s calendar, tasks and an editable Doodle.
- **Good morning** shows the weather, calendar, indoor temperature, humidity and CO₂.
- **Room temperatures** compares two rooms on a 24-hour chart and shows humidity.
- **In the garden** shows the weather, soil moisture, light level and temperature.
- **On the road** shows travel time, distance, vehicle range and battery level.

## Send feedback

Select **? → Send feedback**. Choose **Bug**, **Comment** or **Idea** and describe it. **Open email app** prepares a draft to `feedback@brisaframe.com`. Review it and send it from your email app. Studio includes only your text, the category and its own version. Leave out passwords, pairing codes and personal information.

For webmail or long messages, use **Copy feedback** and the copy button next to the address. If clipboard access is blocked, copy the selected text manually.

## Choose what a tile shows

- **Weather** shows whole degrees by default. Enable **Custom weather fields** to choose a main reading and up to five details. Choose current metrics, an available forecast period or another sensor. Blank or missing details disappear. Forecast slots move forward with the provider's forecast.
- **List** aligns tasks at the top. Choose **Auto** or a text size from 16 to 36 px. Long entries end with an ellipsis. Very short tiles may limit the selected size.
- **Weekly planner** combines up to six calendars from Monday through Sunday in the Home Assistant time zone. Turn on **Start with today** for a rolling view of today and the next six days. Full-height tiles show appointments. Compact tiles show the first appointment or daily counts.
- **Comparison** shows two readings, their percentage change and the time Studio read the data. Choose a numeric entity. The default reference is its state 24 hours earlier from Home Assistant history. For two separate readings, such as today's and yesterday's totals, select **Compare with → Second entity** and choose a different entity with the same unit. You can label both values. The difference is divided by the absolute reference value. A zero reference or missing history shows a message instead of a percentage. The frame updates on its usual schedule.
- **Gauge** reads a numeric sensor. Set the minimum, two thresholds in ascending order and the maximum. The needle stops at either end of the scale while the value retains its actual reading.
- **Now playing** uses the title, artist and artwork provided by the selected media player. If Home Assistant cannot provide a PNG, JPEG or WebP cover of up to 1 MiB, Studio falls back to an icon. The clock on the player shows when Studio read the data. The frame updates on its existing wake schedule.
- **QR code** encodes text, a URL or guest Wi-Fi details locally. Leave the password blank for an open network. Use a disposable guest password. Anyone with access to the project or backups can read it, and anyone who can see the screen or exported image can scan it. Enlarge the tile if the code is too dense.

- **Value.** Choose an entity, then open **Displayed value** to see its supported attributes. For example, use the same thermostat in two tiles and choose **Current temperature** in one and **Target temperature** in the other. If the selected attribute disappears, the tile shows **No data**.
- **Chart.** Choose a sensor, then select **Add second series**. Studio offers sensors with the same unit in Home Assistant. For example, you can compare solar production and home consumption when both sensors report kW. The solid and dashed lines share a scale and a time window of 6, 12 or 24 hours. Under **Show labels**, enter a name beside each line sample. Clear either field to use the sensor name from Home Assistant. Editing the unit label does not convert values.
- **Calendar.** Choose the first calendar, then select **Choose calendars** to add up to five more. Select **Done**. The combined agenda shows all-day events first, followed by ongoing and upcoming events for today in Home Assistant’s time zone. Each row identifies the source calendar.

## Arrange and personalise a screen

Select **Add tile** to split the selected area and choose a widget. Drag an edge to snap it to the 12 × 12 grid. Drag the middle onto another tile to swap their contents. Merging keeps the selected widget and moves the others to the clipboard.

Open **Value mapping** on a state, value, level or entity-backed note. Enter the original Home Assistant value, such as `charge_complete`, and the display name. Rules run in order. Exact matches include `unknown` and `unavailable`. Numeric comparisons support thresholds. Unmatched readings retain their usual formatting. For complex expressions, select a template sensor already configured in Home Assistant.

Choose **Widgets → Custom** to start with a blank tile. Add a label, value, icon, frame or pill under **Widget elements**. These elements move with the tile. Resizing the tile adjusts their positions and boxes. A split keeps the composition in the original tile. Merging keeps the selected widget and moves the others to the clipboard. Selecting Custom over a configured widget also puts the previous widget in the clipboard.

Use **Layers → Screen layers** for elements that stay in place when you rearrange tiles. Existing elements from 0.8.2 remain screen layers. The list below groups other elements by custom tile. Use it to reach an element hidden behind another.

Drag the grip beside an element or focus it and press the up or down arrow to change the stacking order. Later entries appear in front of earlier entries within the same tile or screen layer list. Select a label or value to align its text left, centre (the default) or right.

When you finish editing an element, select **Done**. In the custom tile settings choose **Save widget** and give it a name. Select it from **My widgets** below the built-in widgets to insert an independent copy, including its entity bindings. Editing a copy or deleting the saved widget leaves other copies intact.

Click or tap an element to edit it. Select a transparent frame by its border. Drag the selection to move it and use the round handle to resize it. **Snap to grid** starts on with an 8 × 8 pixel grid relative to the screen or custom tile. Change **Grid spacing** to 4, 8, 12 or 16 pixels, or switch snapping off. It aligns the top left corner when moving and the bottom right corner when resizing. Use the sliders for precise adjustments. Check **Preview** for overlaps before saving.

Choose **Home Assistant entity** to search by name, room or ID, or select **Unlink entity** to clear the binding. Use the same icon picker for custom icons and their rules. Colour swatches show the four shades. Choose the checkered background for transparency or **Auto** in a rule to keep the element colour. An entity rule can override the text, icon or colours. A pill displays the entity value when its text is empty.

In **Widget appearance**, use **Value shadow** and **Icon shadow** independently. Legacy screens retain their previous appearance. Back up your library before upgrading, as older versions cannot open projects with new widget types.

## Energy Flow

1. Select **Widgets → Energy Flow**. Choose separate sensors for solar production and home consumption. Both should report zero or positive power in W or kW. Cumulative energy readings in kWh and battery levels in percent are excluded.
2. Optionally add **Grid** and **Storage** sensors. Each should report both directions using positive and negative values. Under **A positive value means**, the defaults are **Grid import** and **Battery charging**. Change either setting if that sensor uses the opposite sign.
3. Select **Done** and check the arrows in **Preview** against your readings in Home Assistant. Use **Choose sensors** to adjust the tile later. The frame shows the readings from its last refresh.

Arrows show the direction of power flow. Zero means no flow. A dash means the reading is missing or invalid.

## Set the label size

Under **Layouts → Label size**, choose **Auto** or a fixed size from 12 to 28 px. Auto uses the layout to choose one size for all visible tile labels on this screen. It is the default for new and existing screens. Long labels end with an ellipsis. You can still edit the full text and choose a different font for each tile. Values and units scale separately.

## Use the whole screen

Select **Layouts → Single reading** and switch on **No margins** above the preview. Switch off **Status bar** for 800 × 480 pixels, or keep it for an 800 × 432 tile. For an edge-to-edge picture, turn off the tile border, icon and label and select **Fill tile** if the image has a different aspect ratio. This crops the edges of the picture.

## Draw a Doodle

Choose **Widgets → Doodle → Full screen** for a larger drawing area. Turn your phone sideways for wide tiles. Tap the floating pen to open the tools or drag it to move them. Start drawing to hide the tools. Tap **Exit full screen** to return to the smaller editor with your drawing intact. If Home Assistant limits full screen, Doodle uses the entire Studio panel. The tile size stays the same.

Draw with a finger, stylus or mouse. Choose an ink, adjust the width or use the white eraser. **Load image** replaces the drawing with an image you can draw over. Use **Undo** to go back. Choose **Done** to put the drawing on your screen. **Edit drawing** reopens the saved pixels. Stroke history lasts only while the drawing window is open.

## Show several entities

Choose **Widgets → Multi-entity**, search for devices or filter by area, select up to 128 current readings and choose **Done**. You can review your selection before closing. Calendars and to-do lists have their own widgets. Names and states share one text size based on the tile dimensions and row count. Long text ends with an ellipsis.

- Under **State display**, choose **Full names** (default), **Short names**, **Icons** or **Custom names** for on/off and open/closed states. Enter up to 24 characters per name. Leave a field blank to use the short name. Numbers, other states and missing data messages keep their original format.
- **Show summary** controls the count of open windows, active devices or available readings. Turn off **Show summary**, **Show label** and **Show icon** to give the list the entire heading area.
- **Hide inactive entities** keeps numeric readings and missing data visible. If space is limited, the tile prioritises missing and active readings.

## Add your own image

1. Select a tile, open **Widgets → Image** and tap **Choose file**. Choose a PNG, JPEG or WebP file up to 12 MB.
2. Compare the preview with **Photo dithering** on and off. Dithering uses small dots to soften gradients. For logos and lettering, try leaving it off. Tap **Add image**.
3. Under **Image fit**, choose **Show whole image** to keep all edges visible or **Fill tile** to crop the edges around the centre. Both preserve the original proportions.
4. If light grays look white on the frame, turn on **Higher contrast** in the tile settings. This uses black and white dots only for this image. You can try it on an existing picture and turn it off at any time.
5. Choose **Save → Preview**. Briefly press **Config** on the assigned frame to refresh it. For photos saved in 0.4.0, use **Replace image** and import the original again with **Photo dithering** on for the best result.

Your browser converts the image to grayscale at up to 800 × 480 pixels. The original file and its metadata stay on your device. With **Photo dithering** on, Studio stores extra shades to adjust the dot pattern to the final size of the image. These pictures use up to 250 KiB each, compared with 125 KiB for graphics. The 8 MiB save limit applies to the whole library, including images and drafts.

## Playlists

Save your screens first. Under **Playlists**, create a playlist and choose the duration, weekdays and time window for each entry. An entry at a specific time takes priority over the regular rotation. You can choose durations from 5 minutes to 24 hours.

Move the day preview slider to check which screen is scheduled at a particular time. Sensor readings stay current during simulation. The download buttons always use the actual time in Home Assistant. During a break the last scheduled screen remains selected.

## Data and access

- Open Studio through Home Assistant as an administrator. The app uses the Core API through Supervisor. There is no separate token to enter.
- Studio refreshes data every 15 seconds while the editor is visible. Available forecasts and sensor history depend on your integrations. Missing values leave gaps in charts.
- Drafts are saved automatically. Playlists use the last saved screen. If another tab saves changes first, download your copy before refreshing. This copy is for manual recovery.
- Include Brisa Studio in your Home Assistant backups. Local projects are stored in `/data/studio/studio.json`. Protect backups. Studio stores active device keys in `/data/studio/frames.json` and disconnection receipts in `/data/studio/removals.json`. When upgrading a local installation, replace `local_apps/brisa_studio`, check for updates in the store and update the existing app to preserve its data.
