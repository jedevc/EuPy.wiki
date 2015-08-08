What is the Room class? It's the base class that all classes wishing to do things with euphoria will have to inherit from so it's quite important to know what the different bits do. This is important reading to anyone who wishes to more complex things than the basic examples show.

Here are the fields that are in the Room class and which ones you can use and which ones should just be left alone. If the room is marked as Override-able then you can override it directly. You can even override the methods without that mark but you will have to call super.

***

# \_\_init\_\_(roomname, password)
**Override-able**

This is the method that is called only once: as soon as the room is directly created. Most likely, you will need to override this function. You're perfectly free to do this but make sure to call super(). This is the only place you should be calling super() while using this library.
***
# join()
This method connects to the room itself and sends an authorization packet if the room is private. 
***
# identify()
Identifies the bot according to self.nickname. 
***
# quit()

This function closes the connection and terminates the bot's long running run() method.
***
# ready()
**Override-able**

This method is called every time that the connection is ready to transmit and receive information. 
***
# cleanup()
**Override-able**

This is the place to close resources when the bot is terminated.
***
# run()
Run the bot. It does not stop until multiple connection errors are reached or quit() has been called.