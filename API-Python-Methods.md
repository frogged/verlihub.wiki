Introduction
=====================

A Python script can make Verlihub perform various actions through the use of callbacks. Callbacks are special functions defined in the vh module, so to use them in your script you must first import that module (i.e. by writing `import vh` at the beginning of your script).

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



Sending messages
=================

**General notice:** When we use the name `message` for a function argument, it means normal text. But when we mention `data`, it means a *raw* message that can include NMDC commands (like $ForceMove, for example) and must be terminated by the pipe character ("|"). 


mc
------------

**Call:** `vh.mc(message)`

**Arguments:** `message` (str).

This method sends a new text `message` to the main chat under the name of hub_security (`vh.botname`). For example:

    import vh
    vh.mc("Please write +faq to read our FAQ before you start asking questions.")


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
        vh.usermc("Welcome, %s. To join the game, write +start." % nick, nick)


pm
------

**Call:** `vh.pm(message, nick)`

**Arguments:** `message` (str), `nick` (str).

This method is similar to `vh.usermc`, but the `message` is sent as a private message (PM).


SendDataToUser
--------------

**Call:** `vh.SendDataToUser(data, nick)`

**Arguments:** `data` (str), `nick` (str).

This method sends the *raw* message `data` to a user with the given `nick`. Remember to end `data` with a pipe character ("|"). For example:

    import vh
    vh.SendDataToUser("<BOT> Change you nick prefix to " + prefix + "|", "Mario")
    vh.SendDataToUser("$ForceMove redirectarray:no-ip.org:3333|", "Mario")


SendDataToAll
-------------

**Call:** `vh.SendDataToAll(data, min_class, max_class)`

**Arguments:** `data` (str), `min_class` (int), `max_class` (int).

This method sends the *raw* message `data` to all users with class between `min_class` and `max_class` (inclusive) with the sender identified by the nick `as_nick`. You are required to end the message with a pipe character ("|"). For example:

    import vh
    vh.SendDataToAll("$OpList " + oplist + "|", 0, 10)
    vh.SendDataToAll("<Mario>" + message + "|", 5, 10)
    vh.SendDataToAll("$HubName This is my hub- And this is the topic|", 0, 10)


SendPMToAll
-----------

**Call:** `vh.SendPMToAll(data, as_nick, min_class, max_class)`

**Arguments:** `data` (str), `as_nick` (str), `min_class` (int), `max_class` (int).

This method sends the *raw* message `data` to all users with class between `min_class` and `max_class` (inclusive) with the sender identified by the nick `as_nick`. You are required to end the message with a pipe character ("|"). For example:

    import vh
    vh.SendPMToAll("<" + vh.botname + "> Hello, operators!|", vh.opchatname, 3, 10)



User information
================

GetUserClass

GetUserHost

GetUserIP

GetUserCC

GetMyINFO

SetMyINFO

GetUsersCount

GetTotalShareSize

GetNickList

GetRawNickList

GetOPList

GetRawOPList



Managing users
==============

CloseConnection

KickUser

Ban

UserRestrictions



Controlling the Hub
===================

ParseCommand

SetConfig

GetConfig

AddRobot

DelRobot



Topic
------------------

**Call:** `vh.Topic(topic=None)`

**Arguments:** `topic` (str, optional argument).

This method returns a string with the current topic of the hub or sets a new one (when it is called with an argument).

    import vh
    old_topic = vh.Topic()
    new_topic = vh.Topic("Finally, it's the weekend!")



SQL
------------------

**Call:** `vh.SQL(query, limit=100)`

**Arguments:** `query` (str), `limit` (int, optional argument).

**Returns:** (`success`, `rows`) where `success` is an int and `rows` is a list.

The SQL method executes an SQL `query` and returns a tuple with two elements: an integer `success` (equal 1 if the call was successful or 0 if it wasn't) and a list `rows` (storing the output of the query or being empty if no results were returned). The maximum number of results returned is 100. To change that number you can use the optional second parameter, `limit`.

    import vh
    success, rows = vh.SQL("SELECT `nick`, `class` FROM `reglist` WHERE `nick` LIKE '%Mar%'")
    if success:
        for row in rows:
            nick, cls = row[0], int(row[1])
            # Now do something with nick and cls...



Utility methods
===============

GetIPCC

GetIPCN

encode
-------

This method converts the following characters to their applicable entities for the given `string`:

| Character | Entity |
|-----------|------------|
|? | &amp;#5;|
|$ | &amp;#36;|
|` | &amp;#96;|
|\ | &amp;#124;|
|~ | &amp;#126;|

**Input parameters**: **1=** string

decode
------



