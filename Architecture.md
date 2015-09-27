![Diagram of architecture](https://github.com/jedevc/euphoria-python/blob/master/pictures/Architecture.png)

The top of the hierarchy is the Executable. It contains no implementation and exists only to be extended.

The Room class extends Executable. It adds some basic things like a connection to the room and a run method. Then inheriting from the Room class we have more rooms: PingRoom, ChatRoom, NickRoom, UserRoom and StandardRoom. You can use these when you create your bots by extending them.

ExecGroup also extends Executable. This is simply a group of executables held together by a single class. They can be run just as a normal Executable. Each child of the ExecGroup is run in it's own thread. 

ForeverCall extends Executable as well. It calls a function until it quits at a given interval.