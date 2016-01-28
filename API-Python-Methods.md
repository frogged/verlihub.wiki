Python plugin methods
=====================

A Python script can make Verlihub perform various actions through the use of callbacks. Callbacks are special functions defined in the vh module, so to use them in your script you must first import the vh module (by writing `import vh` at the beginning of your script).

In addition to those functions there are also a few constant properties that you may find useful. Therefore let us have a look at them first:

 -  **vh.botname** returns the nick of hub_security,
 -  **vh.opchatname** returns the nick of opchat,
 -  **vh.path** returns the full path to the running script,
 -  **vh.name** returns just the name of the script (without the path to it),
 -  **vh.myid** returns an id number assigned to this script by the plugin,
 -  **vh.starttime** returns the timeindex at which the hub was started given in seconds from the beginning of year 1970 (the epoch).

You can use `vh.starttime` to calculate how many seconds have passed since the hub was started:

    import time, vh
    def uptime():
        return int(time.time()) - vh.starttime



Messaging methods
=================

SendDataToUser
--------------

**Call:** `vh.SendDataToUser(data, nick)`

**Arguments:** `data` (str), `nick` (str).

This method sends the raw message `data` to a user with the given `nick`. Remember to end `data` with a pipe character ("|"). For example:

    import vh
    vh.SendDataToUser("<HubSecurity> You should change you nick prefix to " + prefix + "|", "Mario")
    vh.SendDataToUser("$ForceMove redirectarray:no-ip.org:3333|", "Mario")


SendDataToAll
-------------

**Call:** `vh.SendDataToAll(data, min_class, max_class)`

**Arguments:** `data` (str), `min_class` (int), `max_class` (int).

This method sends the raw message `data` to all users with class between `min_class` and `max_class` (inclusive) with the sender identified by the nick `as_nick`. You are required to end the message with a pipe character ("|"). For example:

    import vh
    vh.SendDataToAll("$OpList " + oplist + "|", 0, 10)
    vh.SendDataToAll("<Mario>" + message + "|", 5, 10)
    vh.SendDataToAll("$HubName This is my hub- And this is the topic|", 0, 10)


SendPMToAll
-----------

**Call:** `vh.SendPMToAll(data, as_nick, min_class, max_class)`

**Arguments:** `data` (str), `as_nick` (str), `min_class` (int), `max_class` (int).

This method sends the raw message `data` to all users with class between `min_class` and `max_class` (inclusive) with the sender identified by the nick `as_nick`. You are required to end the message with a pipe character ("|"). For example:

    import vh
    vh.SendPMToAll("<" + vh.botname + "> Hello, operators!|", vh.opchatname, 3, 10)


mc
------------

**Call:** `vh.mc(message)`

**Arguments:** `message` (str).

This method sends a new text `message` to the main chat under the name of hub_security (`vh.botname`). For example:

    import vh
    vh.mc("Please write +faq to read our FAQ before you start posting silly questions.")


classmc
-------

**Call:** `vh.classmc(message, min_class, max_class)`

**Arguments:** `message` (str), `min_class` (int), `max_class` (int).

This method is similar to `vh.mc`, but the `message` is shown only to users with class between `min_class` and `max_class` (inclusive). For example:

    import vh
    vh.classmc("Meeting for Chiefs and Admins is scheduled for 8 o'clock.", 4, 5)


usermc
------

**Call:** `vh.usermc(message, nick)`

**Arguments:** `message` (str), `nick` (str).

This method sends a new text `message` in the main chat to the user identified by `nick` using the name of hub_security (`vh.botname`). In the following example this function is used to greet a new user.

    import vh
    def OnUserLogin(nick):
        vh.usermc("Welcome to the hub, %s. To join the game, write +start." % nick, nick)


pm
------

**Call:** `vh.pm(message, nick)`

**Arguments:** `message` (str), `nick` (str).

This method is similar to `vh.usermc`, but the `message` is sent as a private message (PM).

