
* **Utterance:**
Spoken words converted to text
* **Route:**
The pipeline or path that data takes from the input module to the terminating module. It's saved in an Android Intent using a predefined keyword
* **Postage:**
The smallest amount of data needed to run a module. Analogue to run time configuration on a Unix command line
* **Message:**
The data being passed between modules in a route
* **Core:**
The central module that coordinates the rest of the Sapphire Assistant Framework
* **Multiprocessor:**
A module used for dispatching multiple intents, and can be used to wait for their results
* **Processor:**
A module that is used to make a decision based on data
* **Terminating module:**
The final module in a route. Most often this is a skill, but it could also be a module that passes the data off to a separate system such as an alternative assistant or the command line
* **Input module:**
The module that originated data for processing. In the default setup this will be the speech to text module, but it could also be something such as camera data, or an Android broadcast
* **Skill:**
This is an action that your assistant can perform explicitly. The terminology originated in the Mycroft project, and a used here for the same purpose
* **Module:**
An Android app that offers some feature or functionality to the Sapphire Assistant Framework. The framework is broken into modules so that it can be adaptable to unforseen future use cases, and so that parts can be upgraded or replaced without breaking the framework.
* **Android Intent:**
A core feature of the Android operating system, used to send data and signals between unrelated apps
* **SAF intent (or just Intent):**
The goal of a user, based on their input data. Normally some kind of context determines what the route and terminating module will be. Often it is the role of the processor to take the raw input data and determine what the intent data is, to produce the desired user result