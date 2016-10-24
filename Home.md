![](https://github.com/Lusito/ecstasy/blob/develop/ecstasy.png)

## What is ecstasy?

A tiny entity framework written in C++. It is a port of Ashley from LibGDX.
ecstasy tries to be a high-performance entity framework  without the use of black-magic
and thus making the API easy and transparent to use.

You do not know what an Entity Component System (ECS) is? Read this [GameDev.net Article](http://www.gamedev.net/page/resources/_/technical/game-programming/understanding-component-entity-systems-r3013) first. 

## About this wiki

Throughout this wiki, we will cover the entirety of ecstasy, the fundamentals of Entity Systems and how to design games following this approach.

This is a manual, for a comprehensive API reference, check the [official doxygen documentation](http://lusito.github.io/ecstasy/annotated.html).

## Technical considerations

ecstasy uses a couple of C++11 features, which means you will need a compiler that supports at least C++11.

Thanks to its [Apache 2.0](https://github.com/Lusito/ecstasy/blob/master/LICENSE) license, users have the freedom to use it, modify it and redistribute as they please. Commercial purposes are perfectly allowed.

We ported all of the unit tests from Ashley and added a couple of new ones to ensure good Quality.
