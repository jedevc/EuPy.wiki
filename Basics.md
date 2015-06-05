So. You want to make a euphoria bot of some sort but you have absolutely no idea how (or you may have some idea, I don't know). So, this page is simply here to show you how to use the library.

First, create a class that inherits from all the Room classes that you need. You'll definitely need a PingRoom in there so that the bot will stay connected to the server. You'll also probably want a ChatRoom for sending and receiving messages that other people in the room send. This is basically what the first few lines of code should like then:
```python
import euphoria as eu

class DemoBot(eu.ping_room.PingRoom, eu.chat_room.ChatRoom):
```
Next, we'll need to write the constructor.
```python
    def __init__(self, room, passcode=None):
        super().__init__(room, passcode)
        self.nickname = "DemoBot"
```
You'll notice the super call. This is important and calls the __init__ methods of the classes that you have inherited from. The method accepts 2 arguments: the roomname and the password to that room (None if not supplied). Below that, we set the name of the bot. You can only set the name of the bot here. If you want to change it while the bot is running you can inherit from the NickRoom class which has methods for doing that.

This bot at the moment will simply sit in the room and do nothing. Kind of boring. Let's get it to say something when someone says "!ping" (the generally agreed upon method for bot roll call).
```python
    def handle_chat(self, m):
        if m["content"] == "!ping":
            self.send_chat("Pong!", m["id"])
```

This bit of code overrides the handle_chat method from ChatRoom. It has one argument: a message. This is a message packet from euphoria. We simply access the "content" attribute from it which contains the body of it. Another important attribute is "sender" which is pretty self-explanatory. 

We then send off another chat message to the server. It sends it with the parent being m["id"] which is the id of the original method. This will make it appear under the first post. 

The last part in our simple bot is to run it. Each bot contains a run method but it has several problems. In the case of a SIGTERM or SIGINT then the bot will just quit without doing any proper cleanup. This isn't good so there is a method to help out.

```python
def main():
    bot = DemoBot("test")
    eu.executable.start(bot)
```

Very simple. Here's all the code together:
```python
import euphoria as eu

class DemoBot(eu.ping_room.PingRoom, eu.chat_room.ChatRoom):
    def __init__(self, room, passcode=None):
        super().__init__(room, passcode)
        self.nickname = "DemoBot"

    def handle_chat(self, m):
        if m["content"] == "!ping":
            self.send_chat("Pong!", m["id"])

def main():
    bot = DemoBot("test")
    eu.executable.start(bot)
```

So, hopefully, you've got the basics of how to put together a euphoria bot. It shouldn't be too hard. Have fun!