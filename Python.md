### Example code

```python
import codecs

from fridasec import FridaSec, Target


def on_message(payload, data):
    pass


with codecs.open('./script.js', 'r', 'utf-8') as f:
    script = f.read()

t = Target('com.android.chrome')
t.set_script(script)
t.set_target_module('target.so')
t.set_frida_message_callback(on_message)

fs = FridaSec(t)
fs.run()
```

## Classes

### Target
``A class which holds options and requirements for FridaSec``

**set_frida_message_callback**

**set_start_delay**

**set_script**

**set_target_module**

### FridaSec
``the class will retrive available usb device, take care of spawning/resuming the process and inject the script on top of fridasec js api``

**enumerate_applications**

**enumerate_processes**

**get_script**

**run**