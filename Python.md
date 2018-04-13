## Classes

### Target
``Holds options and requirements for FridaSec``

* **set_frida_message_callback(callback)**

* **set_start_delay(delay)**

* **set_script(script)**

* **set_script_path(script_path)**

* **set_target_module(target_module)**

### FridaSec
``Will retrive available usb device, take care of spawning/resuming the process and inject the script on top of fridasec js api``

* **enumerate_applications()**

* **enumerate_processes()**

* **get_script()**

* **run()**