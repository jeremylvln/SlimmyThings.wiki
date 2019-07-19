## Available methods

* `scan()`: run a scan around the antenna
* `pollEvent() -> player, data`: poll an event (if any) returning a detected card and its owner

## Example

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