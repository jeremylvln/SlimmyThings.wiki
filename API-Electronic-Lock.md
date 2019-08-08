## Description

The **Electronic Lock** can be used by a player to enter a unique and design code.

## Available methods

* `pollEvent() -> player, index`: Poll an event (if any) returning the player who interact and the index of the button he clicked
* `acceptInputs()`: Enable the green LED and turn on the event forwarding
* `setIdle()`: Disable all the LEDs
* `setRejected()`: Enable the red LED
* `getState() -> string`: Get the state of the peripheral (`idle`, `waiting_input`, `rejected`)


## Notes

A **Electronic Pad** is required, itself crafted by an **Electronic Pad Designer**.


## Examples

### Read the buttons pressed by a player

```lua
local component = require("component")
local lock = component.getPrimary("electronic_lock")

local player = nil
local index = nil

while true do
  lock.acceptInputs()
  player, index = lock.pollEvent()

  if player ~= nil then
    print("The player " .. player .. " pressed the button " .. index .. ".")
  end

  os.sleep(0.1)
end

```
