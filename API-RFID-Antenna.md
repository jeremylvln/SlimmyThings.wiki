## Description

The **RFID Antenna** permits to detect the **RFID Cards** hold by the players within a range.

## Available methods

* `pollEvent() -> player, data`: Poll an event (if any) returning the player detected and his card
* `scan()`: Look for nearby cards


## Notes

If a player has more than one card in his inventory, multiple events will be pushed.

## Examples

### Scan for nearby cards

```lua
local component = require("component")
local antenna = component.getPrimary("rfid_antenna")

while true do
  antenna.scan() # Performs a scan

  local player, data = antenna.pollEvent()

  while player ~= nil do
    print("Player " .. player .. " have a card with the data '" .. data .. "'!")
    player, data = antenna.pollEvent()
  end

  os.sleep(1)
end

```
