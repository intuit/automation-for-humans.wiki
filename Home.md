## Abstract
[automation-for-humans](https://github.com/intuit/automation-for-humans) is an open source tool and an ecosystem of apps that help to automate flows in Web and Desktop applications using natural english statements.
[automation-for-humans](https://github.com/intuit/automation-for-humans) is an open source tool supported with an ecosystem of app/plugins which help to automate user flows for Web and Desktop applications. It works on all the 3 platforms, Windows, Mac, Linux and also runs on docker and also works in Native Mac OSX and Windows apps

## What is automation-for-humans ?

[automation-for-humans](https://github.com/intuit/automation-for-humans) is different from most of the existing tools in place because, the automation statements can be written in English-like language which is easily readable by humans. [automation-for-humans](https://github.com/intuit/automation-for-humans) does not store XPaths or any absolute paths which are prone to rapid change as the application evolves. This makes the tests unstable and the developers have to rely on automation-id's and other things to get the tests working and makes the whole process time time consuming. Instead, [automation-for-humans](https://github.com/intuit/automation-for-humans) relies on the text that the user see's on the screen to automatically identify the objects on the screen powered by a fuzzy search which helps to locate elements in non-trivial ways. This way the tests are much more stable and only change when the user-experience changes.

[automation-for-humans](https://github.com/intuit/automation-for-humans) also provides a recorder tool for easily recording the test-cases so that people don't have to type the test cases. For advanced use cases, the tool also supports hard-coding XPaths or finding elements by properties which are not visible to the user where there is no text involved.

[automation-for-humans](https://github.com/intuit/automation-for-humans) is completely open source and has an ecosystem of apps : 
- A Compiler written in C++ for the DSL : https://github.com/automation-for-humans/dsl
- Efficient and Optimized Docker Container : https://github.com/automation-for-humans/docker-image