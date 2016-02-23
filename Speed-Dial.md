When button is pressed, call someone immediately. To do that, we attach a callback function to detect button event.

```
-- event: 1 - button released
--        2 - button pressed
--        3 - long pressed
function on_button(event)
    if event == 1 then
        gsm.call('911')
    end
end

button.attach(on_button)
```
