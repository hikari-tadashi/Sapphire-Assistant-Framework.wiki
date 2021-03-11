The project is broken in to several distinct modules, each of which can be developed, compiled, and installed separately. 

# Essential Modules 
### Component Framework
The Component Framework is a convenience library that defines a SAF service, and a SAF installation service. Mostly it handles sending data to the core (as a broadcast), convenience methods for manipulating SAF specific intent data, and handling module installation/registration. 

### Core Module
This is the primary module for understanding the project and its organization. It handles the foreground service, communication between modules, SAF module registration, startup and shutdown, and the initial UI. There must be _at least_ one Core Module installed for the framework to function. 

***

# Supporting Modules
Supporting modules are modules that are expected to be installed in some capacity, though the are not limited in scope to the features listed here. A tertiary module should be able to expect thag a supporting module *always exists*, and can be referenced as a variable rather than by an explicit module name. 

### Processor Module
The Processor Module handles the natural language processing, using the Stanford CoreNLP library. It expects simple, plain text data, and passes out a classification for the text. The training data is expected to be passed as an an array of strings each string representing the lines of a file, with a classification label and a training sentence separated by a tab. 

**It is important that it is tab separated, and not just separated by spaces. This is a requirement of the CoreNLP library**

### Multiprocess Module
This is a very unique module, which is meant to start concurrent services, and wait for their returned data. Primarily it is used to aggregate data to pass along to the Processor Module.

### Vosk Speech To Text Module
This module straddles the line between a supporting module, and a tertiary module. It is not inherently needed for the operation of the framework and could be replaced by an other input module, but it is likely that a user or developer expects speech to text functionality to exist. The library used to develop this module is Vosk which is made by Carnegie Mellon University, and is the future of the Pocketsphinx project. Because it uses Vosk language models, it can support any language already supported by the Vosk project. 

***

# Tertiary Modules 
Tertiary modules are modules that are not required for the operation of the Sapphire Framework, but can add functionality or features to the Framework. 

### Calendar Skill Module
This is a proof of concept module, and meant to integrate with Androids Calendar. It adds functions related to time and schedule management, and should be able to launch events based on calendar events. 

### Termux Module
The Termux Module is used to send information to and from Termux using the Sapphire Framework. By doing so, custom modules can be written within Termux that will run using any support programming language. It is intended to use the Termux Module to integrate Mycroft in to the Sapphire Framework. 

### Tasker Module
Similar to the Termux Module, this is used to integrate the Sapphire Framework with Tasker. Because Tasker has an established user and development base, it opens up more functionality to the user and reduces devopment burden on the SF developers. 
