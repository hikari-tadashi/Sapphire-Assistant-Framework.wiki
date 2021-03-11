## Application Architecture
The SF is designed to be highly modular, with no module explicitly knowing about any other module. This design allows for maximum flexibility, and reduces developer burden. The central, and only essential module is Core Module.

## Role of the Core Module
The Core Module is an application that runs the user visible foreground service (or acts as an Android assistant), starts background tasks, binds essential services, registers SF compatible modules, sends and receives data, and dispatches Android intents. Because of Androids design, there are restrictions on how applications can interact with a user and the Core Module is designed to operate within that framework. The Core Module is capable of receiving broadcasts as well, and it updates its UI via a broadcast

## How data is exchanged between modules
Android intents are the primary mechanism of data exchange between modules, though there is also a consideration to adding sockets for binary data. The Core Module dispatches an explicit intent 

This information is subject to change. The project is still in Alpha, and some features have not yet been finalized

This section is going to walk you through an example command from start to finish, to illustrate how the SAF works. This example makes the assumption the defaults are set, a skill is already installed and the processor is trained.

The user says a spoken command, such as "Remind me on Tuesday at five that I need to work out". This utterance is recorded by the VoskSTTModule (an input module) and sent to the default CORE module (CoreModule). The outgoing Android intent holds the utterance text as an extra using the "android.framework.protocol.MESSAGE" key, and placing its own class name in the intent under the "android.framework.protocol.ROUTE" key. Every module along the SAF route is expected to maintain a minimum set of keys when sending data between modules. The MESSAGE key is the textual payload, ROUTE is either a route to look up in Core module, or a string of package;class names that the Android intent will pass through on its way to the terminating module. 

 The Core module will hand this intent off to a bound background service.running in it's own process (so as not to block the app) where its route will be determined programmatically. Looking up the default route for VoskSTTModule.kt will yield a route that passes through the processor module and then back to the core to load a new route based on the SAF intent determination of the processor.

The processor loads the MESSAGE payload from the incoming intent, and runs it through the Stanford CoreNLP classifier, which determines that the utterance relates to the CalendarSkill module. It places the route classification in ROUTE, and replaces the utterance in message with a string that contains RegExable keys and values for use by the terminating module. The processor then sends the Android intent back to the Core. 

The core loads the route for CalendarSkill, which is simply sending the.data to CalendarSkill. Calendar skill was designed for SAF, so it knows to expect data in the form of a RegExable string. It loads the MESSAGE data, parses the entities and action, plugs the variables in where they need to go, and runs the skill. 

This is an example of a simple.and straightforward start-to-end route. If more complex data transformation needed to take place, more modules could be inserted in the route and the intent would move through them one by one. Likewise, processor could have been designed to dispatch the skill route directly, but that would overly complicate the processor, and make it less flexible for use cases other than this.  

For a more complex route, or an example of how skills exchange data for training the NLP, check out the NLP training example