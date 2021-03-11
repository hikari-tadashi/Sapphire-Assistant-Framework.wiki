## What is it?
The Processor Module is used for natural language processing. The module takes plain text data, extracts essential information, and classifies the subject of the data. It is used to determine which route should be loaded, and what important data should be given to each module along the route.

## What library/algorithm does it use?
Stanford's CoreNLP was picked to handle the natural language processing. Being a library written entirely in Java made it easy to integrate to Android, and allows for easy configuration and training of machine learning modules 

NOTE: Stanford CoreNLP expects *TABS* not spaces when reading from training files. this is super important when using an IDE like Android Studios, which does not input tabs by default

## How does it work?
When a new module is installed, or processor hasn't been configured, then the natural language processor inside the processor module needs to be trained on the intents and entities found in each skill. The goal of the SF was to reduce developer complexity and overhead, which was a tricky task to accomplish on Android. The design relies on the Multiprocess module to do most of the heavy lifting. 

When an Android intent is sent to the processor and the processor is untrained, it halts the current intent and dispatches a special intent to the Core module. When the intent is received by the Core module, it triggers a special routine that queries the Android package manager and retrieves all packages/classes that declare the DATA_REQUEST action in their intent filter. The Core module then places all retrieved modules in the ROUTE extra, enclosed in (parentheses). The initial ROUTE data from the processor is appended to the end. The intent then gets dispatched to the Multiprocess module.

The Multiprocess module exists to dispatch multiple concurrent actions/intents and has the ability to wait for all dispatched intents to return before sending it's result to the next module along the route. It loads the ROUTE data, removes the section enclosed in (parentheses) and dispatches a duplicate Android intent to all of the modules that were listed in the enclosed section. Prior to dispatching the multiple intents, the Multiprocessor assigns a group ID, and a unique sequence number to each intent, and logs the group ID and total number of sequences internally. 

Each module receives the intent, loads the intent and entity data (see "Making Skill Modules" for more information on how this works). The skill module takes the name of each entity and intent file and saves them under the key "android.framework.protocol.DATA_KEYS", and then saves the text from each file under a key that is the files name. The skill module then sends the outgoing intent back to the Multiprocess module. 

The Multiprocess module waits for all intents to return, and aggregates the DATA_KEYs, as well as copies their corresponding key,value pair. It then sends the aggregated intent back to the processor for training. The processor loads the DATA_KEY list, iterates through the list to load the training data, using the key name as the classification label for processing, and promptly trains the processor. The training services notifies the processor service when training is finished, and the rest of the route functions in the same way as the simple example referenced earlier