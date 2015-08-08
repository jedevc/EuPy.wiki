Architecture. One of the most tricky things to get right in programming. This project has gone through several major architectural changes but it should stay fairly consistent from now on.

![Diagram of architecture](https://github.com/jedevc/euphoria-python/blob/master/pictures/Architecture.png)

At the top of the hierarchy we have Executable. An Executable is simply something that can be run and then stopped again. It has no implementation and exists solely as a base class.

Inheriting from that we have the Room class. This class adds some basic things like a connection to the room and a run method. Then inheriting from the Room class we have more rooms: PingRoom, ChatRoom, NickRoom, UserRoom and StandardRoom. You can use these when you create your bots by extending them.

Also inheriting from Executable we have ExecGroup. This is simply a group of executables held together by a single class. They can be run just as a normal Executable. Each child of the ExecGroup is run in it's own thread. When all the children of the ExecGroup terminate, so does the ExecGroup itself.