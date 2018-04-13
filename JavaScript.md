frida-sec JavaScript API doc
============================

## **references**
* ### target

## **native functions**
``Native functions references``

* ### getpeername
* ### getsockname
* ### ntohs
* ### ntohl

## **additional API**

* ### backtrace()
* ### getPtr(offset)
``if target module is defined, retrieve a NativePointer calculated from module base address``
* ### mapFd(fd, read)

## **shortcuts**
``Usefull shortcuts for common methods``

* ### bt
``backtrace``
* ### hook
``Interceptor.attach``
* ### memRead
``Memory.readByteArray``
* ### memWrite
``Memory.writeByteArray``