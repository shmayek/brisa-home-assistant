# 0.8.5

- Compare a reading with its value 24 hours ago or a second entity in the same unit. See the change in percent and the read time.
- Start the weekly planner with today to see the next six days, including across weekends.
- Save custom tiles in **My widgets**, reuse them on other screens and delete saved widgets without affecting placed copies.
- Drag elements to reorder them or use the arrow keys. Align labels and values left, centre or right. Snapping starts at 8 × 8 pixels with 4, 12 and 16 pixel options.
- Update a saved theme or save a copy under another name.
- Colour and icon labels stay centred when they wrap. Icons in the template setup dialog are centred too.

# 0.8.4

- Snap screen layers and custom tile elements to a square 4 × 4 pixel grid when moving or resizing them.
- Search 1,695 offline Lucide icons in the same picker for widgets, custom icons and rules. Choose element and rule colours from e-paper swatches.
- Long widget names stay centred in the widget picker.
- Gauge and Weekly planner no longer show the read time. Weekly planner also removes the crossed-out cloud in the header and keeps appointment times.

# 0.8.3

- Choose **Custom** for a blank tile. Labels, readings, icons, frames and pills inside it move with the tile. The **Layers** tab lists screen-wide layers and the elements of each custom tile separately.
- Select an existing element directly on the canvas by mouse or touch. Select a transparent frame by its border, or use the list to reach overlapping elements.
- Search Home Assistant entities by name, room or ID in the same picker as the State widget. You can also unlink an entity.
- Turn on **Snap to grid** to align elements as you move or resize them. The position and size sliders still allow precise adjustments.

# 0.8.2

- Map Home Assistant states to custom names. Add movable labels, readings, icons, frames and pills with conditional colours and icons.
- Add tiles directly, snap shared edges to the grid by touch or mouse and set icon and value shadows separately.
- Choose current and forecast weather fields or individual sensors. Tasks use a common text size, consistent spacing and an ellipsis for long entries.
- Add a weekly family planner, an analogue gauge, a Now Playing tile or a local QR code for guest Wi-Fi, links and text.

# 0.8.1

- **Chart** now has separate labels for the solid and dashed lines. Clear a field to use the sensor name from Home Assistant.
- **Playlists** scroll within Studio when embedded in Home Assistant. Navigation stays visible and the save button follows the list as you edit.

# 0.8.0

- **Send feedback** under the question mark prepares an email draft with your message, category and Studio version. Copy the report and address if you prefer webmail.
- **Weather** rounds current and forecast temperatures to whole degrees. Other widgets keep their precision.
- **Screens → Gallery** lets you preview eight templates, including **Good morning**, **Room temperatures**, **In the garden** and **On the road**. Choose your Home Assistant entities and edit a copy. Your existing screens stay intact.
- No frame firmware update is needed for these changes.

# 0.7.0

- **Value → Displayed value** lets you choose a supported attribute, such as a thermostat’s current or target temperature.
- **Chart** can compare two sensors with the same unit on a shared scale. A solid line and a dashed line distinguish the series on e-paper.
- **Calendar** combines up to six calendars in time order and shows the source of each event.
- **Energy Flow** shows power moving between your solar panels, home, grid and battery. Grid and battery readings are optional. You can reverse their directions independently to match your sensors.
- No frame firmware update is needed. Keep a backup before updating. Older versions cannot open projects containing Energy Flow.

# 0.6.3

- **Layouts → Label size** sets one size for all tile labels on a screen. Choose **Auto** or a fixed size from 12 to 28 px. Long labels end with an ellipsis.
- **Multi-entity** uses one text size across all rows. Hide the summary independently or hide the entire heading to make more room. Choose full names, short names, icons or your own text for on/off and open/closed states.
- No frame firmware update is needed.

# 0.6.2

- Studio checks the saved screens and playlists when you open pairing or frame settings. If another session replaces a playlist during setup, you can select it again without losing the frame name or pairing.
- Unavailable content and duplicate names now have separate messages. Changing the selection clears the old warning.
- No frame firmware update is needed.

# 0.6.1

- Open **Full screen** in Doodle to draw in landscape or portrait. Tap the floating pen to open the tools or drag it out of the way. Rotating your device keeps your drawing and undo history.
- No frame firmware update is needed.

# 0.6.0

- **Single reading → No margins** extends the tile to the edges. Switch off the status bar to use all 800 × 480 pixels.
- **Save & Display** saves your edits and opens the frame picker. You can also save without picking a frame.
- **Doodle** lets you draw with a mouse, pen or finger. Adjust the line width, erase, undo or draw over a photo.
- **Multi-entity** shows several current readings in one tile. Count open windows or active switches and keep missing readings visible.
- No frame update is needed for these features. Back up Studio before upgrading. Earlier versions cannot open projects containing the new widget types.

# 0.5.0

- Classic now uses Lato. Existing screens and saved themes keep their fonts. Choose from 14 local fonts and set a default icon colour in **Themes**.
- Under **Widget appearance**, override the font and icon colour per tile. Search 54 icons or use the automatic choice. Show or hide labels and icons independently, including on image tiles.
- The status bar shows a battery outline with a question mark in previews without a reading. Frames with a reading show their actual percentage.
- Daylo STL 1.12.0 can disconnect from Home Assistant with a 10-second **Config** hold and release, preserving Wi-Fi. When removed in Studio, the frame displays a notice and stops retrying after Studio confirms the removal. **In Brisa mode or on firmware 1.10.0 and 1.11.0, a 10-second hold still resets the frame and erases Wi-Fi.** Follow the [disconnect instructions](DOCS.md#disconnect-and-add-a-frame-again) for your version.

# 0.4.1

- Turn on **Higher contrast** in an image tile to reproduce gray tones with black and white dots. This also works on pictures saved in 0.4.0. Other tiles keep their four shades.
- Studio now fits newly imported photos to the tile before dithering. Export preserves the final dot pattern. Import the original again with **Photo dithering** on to use this improvement.
- New dithered photos use twice as much library space as before. Existing images and pairings carry over. No frame firmware update is required.

# 0.4.0

- Add a photo or illustration with **Widgets → Image**. Import a PNG, JPEG or WebP file up to 12 MB, preview it in four shades, then show the whole image or crop it to fill the tile.
- Try **Photo dithering** for smoother gradients on e-paper. The original file stays on your device. Studio stores the converted pixels in your local library.
- Dropdown arrows now have more space from the right edge. The setup and disconnect instructions distinguish the physical Config button from the options on your phone.
- Daylo STL frames running firmware 1.10.0 can use this release without a firmware update.

# 0.3.0

- Pair a Daylo STL with test firmware 1.10.0 on your home network. Choose Frames → Add frame, press Config and enter the six digits on the panel.
- Send saved screens or playlists to separate frames. See battery, signal strength, firmware, the last acknowledged screen and the next scheduled wake.
- Set wake times from the Home Assistant clock, including overnight schedules and daylight saving changes.
- This test build adds local ports 8275 TCP/UDP and 8276 TCP. The editor still uses Ingress. Keep the ports at their default values and accessible only on your LAN.

# 0.2.0

- English is now the default language. Choose English, German, Polish, French, Spanish or Portuguese in the top bar.
- Studio uses the selected language in the editor, schedules, previews and saved screen images. Date and number formats follow the selection.
- Existing projects open with their saved names, labels and notes intact.

# 0.1.0

- Initial Home Assistant OS test release with Ingress, a screen library, 12 layouts, 8 widget types and custom themes.
- Weekly playlists with durations, time windows, fixed times and a day preview.
- Local PNG and BMP export for 800 × 480 Brisa STL screens.
