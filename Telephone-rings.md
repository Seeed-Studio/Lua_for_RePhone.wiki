```
function on_incoming_call(from)
    print('got a call from', from)
    audio.play('ringtone.mp3')
    -- maybe auto answer
    -- gsm.answer()
end

gsm.on_incoming_call(on_incoming_call)
```
