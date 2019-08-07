## Description

The **RFID Writer** writes some data on a **RFID Card**.

## Available methods

* `writeData(string)`: Sets the reader in *write mode* (will write the first card inserted)
* `getProgress() -> integer, integer`: Sets the reader in *write mode* (will write the first card inserted)
* `getState() -> string`: Get the state of the peripheral (`idle`, `waiting_card`, `busy`)


## Notes

This peripheral needs some time to write the card, the progress can be retreived using the `getProgress()` method

## Examples

### Write a RFID card showing the progress

```lua
local component = require("component")
local writer = component.getPrimary("rfid_writer")

writer.writeData("hello")

local progress, total = writer.getProgress()

while progress ~= total do
  print("Progress: " .. progress*100/total .. "% (" .. progress .. " / " .. total .. ")")
  os.sleep(0.1)
  progress, total = writer.getProgress()
end

```
