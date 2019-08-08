## Description

The **Magnetic Card Reader** reads a **Magnetic Card** swiped by a player.

## Available methods

* `pollEvent() -> player, data`: Poll an event (if any) returning the player who swiped and his card's data
* `readData()`: Sets the reader in *read mode*
* `writeData(string)`: Sets the reader in *write mode* (will write the first swiped card)
* `setIdle()`: Disable all the LEDs
* `setBusy()`: Enable the orange LED
* `setRejected()`: Enable the red LED
* `getState() -> string`: Get the state of the peripheral (`idle`, `waiting_card`, `waiting_card_write`, `busy`, `rejected`)


## Notes

When the reader is in *read mode*, the green LED will be static whereas in *write mode* where the LED will blink.


## Examples

### Read a card in a loop

```lua
local component = require("component")
local reader = component.getPrimary("magnetic_card_reader")

local player = nil
local data = nil

while true do
  reader.readData() # Set the reader in read mode (green LED)
  player, data = reader.pollEvent() # Each swipe is an event in read mode

  if player ~= nil then
    reader.setBusy(true) # We enable the orange LED (because we are busy)

    print("Player " .. player .. " swiped a card with the data '" .. data .. "'!")

    if data == "super_secret_data" then # We compare the data of the card
      print("Access granted!")
    else
      reader.setRejected(true) # The data is incorrect, we enable the red LED
    end

    os.sleep(1)
  end

  os.sleep(0.1)
end

```


### Write a card

```lua
local component = require("component")
local reader = component.getPrimary("magnetic_card_reader")

reader.writeData("super_secret_data") # Will write this data the next swipe

```
