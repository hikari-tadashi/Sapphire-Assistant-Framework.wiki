This information is subject to change. The project is still in Alpha, and some features have not yet been finalized

## Application Architecture

The SF is designed to be highly modular, with no module explicitly knowing about any other module. This design allows for maximum flexibility, and reduces developer burden. The central, and only essential module is Core Module.

## Role of the Core Module
The Core Module is an application that runs the user visible foreground service (or acts as an Android assistant), starts background tasks, binds essential services, registers SF compatible modules, sends and receives data, and dispatches Android intents. Because of Androids design, there are restrictions on how applications can interact with a user and the Core Module is designed to operate within that framework. The Core Module is capable of receiving broadcasts as well, and it updates its UI via a broadcast

## How data is exchanged between modules
Android intents are the primary mechanism of data exchange between modules, though there is also a consideration to adding sockets for binary data. The Core Module dispatches an explicit intent to a module in a registered path, receives its response, then forwards the information to the next module in the path. This back and forth is a requirement of Androids background service limitations, which prevent a non-visible application from starting other applications in the background.

## What information is passed between modules
Every intent is expected to contain a specific set of extras bundled within it. These extras are:

* **POSTAGE**  
POSTAGE contains environmental variables that can be set and read by modules on the same route.

* **MESSAGE**  
MESSAGE is equivalent to STDIN/STDOUT in a Unix system. It's passed along as a string of text, for maximum accessibility and transparency.

* **ROUTE**  
ROUTE contains the flow of information through installed modules. modules are added in plain text using its package name, separated by a semicolon, and ending with its class name `packageName;className`. Modules are separated from each other using a comma`,`. There is also a special syntax `( )` that is used by the Multiprocess Module which allows multiple modules to be run concurrently, and pauses the progression along the route until each module has responded. If this happens, each response is saved in a list of keys in the extra "DATA_KEY" for a future module to handle. some of this design may be subject to change.

* **FROM**  
FROM extra contains the package and class of whichever module and component sent the information. If a module is sending data to the Core Module for the first time, the FROM extra is used to look up route to send data along.