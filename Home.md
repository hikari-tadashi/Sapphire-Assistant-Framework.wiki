Welcome to the Sapphire Assistant Framework wiki!

## Highlights
* Works fully offline/locally
* Easy to make applications modules and apps for
* Free and Open Source
* Highly modular and customizable

## What the Assistant Framework does.
The Assistant Framework runs as a foreground service, which binds and manages other services, launches applications, pipes data over sockets, and aggregates data. Modules can be installed to augment and increase the functionality, and any feature of the framework can be modified to suit the users needs.

## What is in this repo?
### Core Module
The core module is the central app that ties all other modules together. It manages apps and services that implement the framework, and exposes framework features to other apps and the user.

### Vosk STT Module
This is an offline speech to text module that exposes its services to apps that may need it.

### Parser Module
This module receives text input, and breaks it down to determine what skill or module the text relates to, and it extracts entities that are important for operating that skill or module

### Calendar Skill Module
The Calendar Skill Module illustrates how a skill can interact with the framework, and be used to perform useful actions for the user. 

## How the Assistant Framework works
### Core Module
Upon startup core module queries the package manager for all packages that implement <meta-data> in their manifest, under the <application> tag (not as part of a component). The Core module then logs the package name, and sends it an intent to pass along relevant information to itself or other modules in the system (such as the parser module).