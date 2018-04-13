### Python (main.py)

```python
from fridasec import FridaSec, Target


def on_message(payload, data):
    pass

t = Target('com.android.chrome')
t.set_script_path('script.js')
t.set_target_module('target.so')
t.set_frida_message_callback(on_message)

fs = FridaSec(t)
fs.run()
```

### JavaScript (script.js)

```javascript
// Read and change r0 on malloc call
// backtrace
hook(libcPtr('malloc'), function() {
    console.log(backtrace());
    console.log('malloc');
    console.log(regs.r0);
    regs.r0 = 0xDEAD;
});
// Intercept a function from target module (target.so)
// dump r1 to file
// write something into the pointer stored in r2
hook(getPtr(0x1020), function() {
    dump(regs.r1, 256, 'dump.bin');
    mw(ptr(regs.r2), [0xDE, 0xAD]);
});
```
