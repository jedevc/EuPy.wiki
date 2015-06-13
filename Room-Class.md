What is the Room class? It's the base class that all classes wishing to do things with euphoria will have to inherit from so it's quite important to know what the different bits do. This is important reading to anyone who wishes to more complex things than the basic examples show.

Here are the fields that are in the Room class and which ones you can use and which ones should just be left alone. If the room is marked as Override-able then you can override it directly. You can even override the methods without that mark but I don't recommend it.

***

    __init__(roomname, password)
**Override-able**

This is the method that is called only once: as soon as the room is directly created. Most likely, you will need to override this function. You're perfectly free to do this but make sure to call super(). Or you will get errors.
***

    join()
This method connects to the room itself and sends an authorization packet if the room is private. 
***

    identify()
Identifies the bot according to self.nickname. 
***

    close()
Closes the connection with the room and gives the instructions for run() to terminate. Called from quit().
***

    ready()
**Override-able**

This method is called every time that the connection is ready to transmit and receive information. It is overridden by classes that directly inherit from Room. Do not use this if you are not directly inheriting from it. 
***

    setup()
**Override-able**

If you want to be able to override something like ready() and your class does not directly extend Room then this method provides the exact same functionality.
***

    quit()
**Override-able**

This function is like ready() in a way. It is only overridden by classes that directly extend Room. It should be used as a way to free all the resources that have been used.

Note:
-You must either call super() or close() here if you override this.
***

    cleanup()
**Override-able**

For classes that do not extend Room directly, this is the way to close resources when the bot is stopped.
***

    run()
Run the bot. It does not stop until multiple connection errors are reached or quit() has been called.