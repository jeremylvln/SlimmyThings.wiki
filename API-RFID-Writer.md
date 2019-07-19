## Available methods

* `writeData(string)`: sets the reader in write mode (will write the first swipe)
* `getProgress() -> integer, integer`: get the number of elapsed ticks and the total needed
* `getState() -> string`: get the state of the peripheral (`idle`, `waiting_card`, `busy`)

## Example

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