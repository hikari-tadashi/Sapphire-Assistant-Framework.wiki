This is a list of modules I intend to make for the assistant framework. This list may change based on the needs of the project, design considerations, and my personal goals. It can give a good idea about where the project is headed and what features might be useful to people.

* **Reclassify Module:**
The idea behind this module is to allow the user the ability to reclassify a an improperly classified intent. This allows for quick retraining of the processor for a more accurate understanding of the individual user. The goal is to use the framework to make an assistant unique to the user, not generic to the whole world.

* **CommandLine Module:**
This would be a simple module meant to take an intent and convert it to a format that would work on a Linux command line. It also would be capable of receiving information from the command line, and sending it through the framework. This can allow a user to quickly prototype new modules using an language available on the Linux command line.

* **Termux Module:**
This may be the same as the Command Line module, but it's specifically geared towards interfacing with Termux on Android

* **Condition Module:**
This module will offer a way of triggering intents based on a multi-condition situation. For example, a user may want to trigger an intent only if the phone is charging or the sun is up. This can check that all conditions are met before proceeding

* **Tasker Module:**  
Instead of developing a Condition module, Tasker could be an easy drop in replacement that already has an established user and developer base

* **CustomData Module:**
This is a module that would let a user create arbitrary intent sentences and attach them to arbitrary actions and routes. Unlike CommandLine module, this one is designed to be used through voice command by a non-technical user. It's primary purpose is to create a way to track new data on the fly, in a way that is accessible or usable later. A person might no know up front what data is worth tracking or is useful to them. This module would then start tracking the input and data whenever that event occurred, and could be used to augment or transform existing skills and data

* **Chatbot Module:**
This is a module to more nuanced conversation with the user, as well as speaking about contextual information related to the state, actions, decisions, and thoughts of the assistant. This is a major end goal for me