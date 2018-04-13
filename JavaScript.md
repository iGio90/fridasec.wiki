frida-sec JavaScript API doc
============================

## **references**
* **target**

## **native functions**
``Native functions references``

* **getpeername**
* **getsockname**
* **ntohs**
* **ntohl**

## **additional API**

* **backtrace()**
* **dump(address, length, file_name)**
* **getPtr(offset)**

``if target module is defined, retrieve a NativePointer calculated from module base address``
* **libcPtr(offset)**
* **mapFd(fd, read)**

``retrive port and address from a socket fd``

## **hook API**
``to expose additional api for a single hook, we are wrapping Interceptor.attach with an own implementation which is shipped as usual with *this* object. Inside the hook, additional api are available``

* **reg,registers** 

``object with registers and values``

## **shortcuts**
``Usefull shortcuts for common methods``

* **bt**
``backtrace``
* **hook**
``Interceptor.attach``
* **mr,memRead**
``Memory.readByteArray``
* **mw,memWrite**
``Memory.writeByteArray``