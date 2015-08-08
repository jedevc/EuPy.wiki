# PingRoom
This room is just meant to be there. Every time euphoria sends a "ping-event" out, the client must respond with a "ping-reply". This room manages that. You shouldn't need to mess with this room too much.

***
# ChatRoom
What's the point of connecting if you can't do anything? The ChatRoom handles messages as they come in and can send some out in response to them. Pretty simple. 

### Override
    handle_chat(message) -> None
### Callable
    send_chat(content, parent="") -> None

***
# StandardRoom
StandardRoom is intended as a replacement for ChatRoom. It does everything that ChatRoom does but also implements the bot standards as shown [here](https://github.com/jedevc/botrulez). Change the variables below to alter the behaviour of the bot.

### Variables
    ping_text -> String
    short_help_text -> String
    help_text -> String
***
# NickRoom
In the event that you need to change the name of a bot while it is running, then this class has methods for that.

### Callable
    change_nick(nick) -> None

***
# UserRoom
This room is pretty handy sometimes. It contains a list with the names of all the users that are currently in the room.

### Variables
    people -> List

***
# Room
Are these rooms not enough for what you need? You can make a room yourself by extending the base Room class.
