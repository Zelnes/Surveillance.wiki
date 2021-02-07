# This page describe the requirements that the deliverable must follow.

The board [ESP32-CAM](https://techexplorations.com/guides/esp32/begin/gpio/) comes with WiFi and Bluetooth chip-sets.

1. The board can connect to any 2.4GHz WiFi
1. The board can be updated via WiFi (ie : there's no need to access directly the device to update it)
1. The board streams to a dedicated server
1. The board is configurable via a file, described later.
1. If the WiFi drops, the board must backup on the internal SD storage
1. We can trigger a backup recovery. The **FU** can ask to retrieve the internal storage and wipe it out.

## Configuration
