## THIS HAS BEEN DEPRECATED. PLEASE VIEW THE GRID ZONES DESIGN FOR THE MOST UP-TO-DATE DESIGN FOR ZONES/CHANNELS.

## Background

A 'Minizone' is essentially a zone within another zone. We can implement such a feature using Discord threads, which allows you to have smaller channels within a main Discord text channel.

There are several purposes that minizones can serve in our MMORPG:
- Rooms within a zone, such as bedrooms inside royal-palace, or guild halls in barracks
- Booths within marketplace that shoppers can temporarily enter in order to do business away from the loud chatter in the main marketplace channel
- Tables in the tavern where you can sit down at and enjoy a nice drink with a smaller group of people
- Later if people want a place to live, we can allow people to build their own houses/residences to sleep in safely or store their loot in
- Allow people to create their own public threads for conversations that don't need a minizone, and treat this as if they are still in the main zone

If we are to implement such functionality using threads, there are a various important features regarding threads that will guide our design:
- If a Discord member loses access to the outer channel of the thread, they also lose access to the thread itself
- Threads can have their own private and public permissions, and we can also change permissions to create threads as well
- When a bot is evaluating a command sent in a thread, context.channel.name = the name of the thread, NOT the name of the outer channel of the thread
- If we pin a message within a thread, it pins the message to thread, but not the outer channel
- When inside a thread, the user can still read and send messages to the main channel
- You don't join a thread until you send a message in it (for public threads)
- We can deny a member from sending messages in the outer channel, but still allow them to send messages in the thread at the same time
- **IMPORTANT: You need a level 2 Discord server to create private threads.**

## Requirements

Here is the main functionality we should aim to achieve with zones:
- A player can create their own public thread - this does NOT count as a zone, and should be set up so it has a distinct name that will not overlap with other zones or minizones.
- A player can enter a minizone with the !move command - such a minizone is called an "open minizone". These are represented as private threads in Discord, but anyone can join the thread/enter the minizone.
- A player is able to perform any action in the minizone, and the resulting bot responses should be sent inside the minizone as well.
- Item instances that are dropped in the minizone exist inside the minizone, not the outside zone.
- Some static minizones will exist, getting created with all the other static zones using setup_static.py.
- Minizones can also be crafted (i.e. a house), and finishing the recipe will create a new private thread inside the current zone with a unique name identifying it.
- Players should automatically leave a minizone when they try to enter a new minizone by changing the read/write permissions - one player can only be in one minizone at a time.
- All the minizones need to be displayed when doing a !navigation command, even dynamically created minizones.
- If a player is in a house (locked zone?), or in a zone that is being guarded, players who are not in the zone cannot attack the people in the minizone. Same with the other way around.
- Mock minizones so we can use them in tests.

## Demonstration: Guild Halls
In the barracks zone, I'm hoping to dedicate some minizones as guild halls that the biggest guilds can rent out. Since these are pre-existing guilds, this will be an excellent starting point for reasoning how minizones will work. From here, I can work out the steps needed to make minizones a reality.

First off, these are static minizones. We will begin by creating two guild hall minizones within the barracks, titled guild-hall-a and guild-hall-b. We will need to store these in the database with the other Zones so that entities can exist within a Minizone. We can simply indicate that a zone is a minizone with a 'is_minizone' boolean field. Since each minizone is contained in a larger zone, we can group the minizones under their respective zones when listing them in zones.db. Note this is only for static minizones, and we will need a way to create custom minizones later on.

Once the minizones are in the database, and we've added them to the Discord server as channels (either manually or through setup_server.py), we need to enable moving to and from zones. Therefore, we will modify the !navigation command and the !move command. For !navigation, we need to show which minizones we can navigate to - these zones will be listed separately from the main zones to show they are going to open a thread instead. If they are currently in a main zone, the !move command will cause a user to "join" a thread by calling the thread.add_user function. If they are currently in a minizone, the !move command will cause the user to "leave" the thread by calling the thread.remove_user function. Additionally, joining a minizone will strip the write permissions for the user for the outer channel, and leaving a minizone will give those write permissions back.

All minizones should probably be guardable by default. But whether or not they are locked will depend on if there's a locked door. Nevertheless, since we are guaranteeing that there is only one zone from which each minizone can be accessed, we don't really need to create zone-paths, but we do need to have some foreign key that indicates what the outer zone is.

Finally, we will need to run through to make sure we are accounting for minizones in all of our commands. This includes reviewing all our tests and adding new cases that will generalize for minizones (although we probably only need to do this for the !move and !navigation commands). Note that we will likely need to change some of our logic to utilize the "zone" field rather than just seeing who is in the channel, since we don't want to allow people to be attacked from a main zone if they are in a minizone.

## Dependencies
This is going to be the next project that we implement, however some smaller features should be implemented before we add minizones:
- The !drop command allows us to assign an item instance to a zone rather than to a player/entity. This will allow us to test if items are being assigned to minizones rather than zones when doing a drop.
- The !get command allows a player to pick up an item instance in the zone that is not assigned to a player.
- Rather than checking zone.names at the start of each command, we should instead do a more comprehensive check to see if the zone they are looking for exists.
- We need the Player.zone to change every time we call the !move command.

## High Level Design

### Static Minizones generation
We will start by introducing three default minizones: guild-hall-a, guild-hall-b, and royal-bedroom. guild-hall-a and guild-hall-b are attached to the barracks, while royal-bedroom is attached to the royal palace. We will add these as part of zones.db underneath their corresponding outer zones, then they will be parsed as minizones in setup_static.py, added to the Zones table in the database. We will also modify setup_server.py, which will populate the Discord server with the threads which will represent the minizones.

### Minizones in MySQL Database
Minizones will be listed with all the other zones, however they will have a field called minizone_parent. This field will be null for normal zones, but for minizones it should point exactly to one non-minizone field. Then, we can add a relation on Zones called "minizones" which can expand all the minizones we can travel to from that particular location.

### !navigation and !move commands
Since we changed our code to check for category, all individual commands are already currently working under threads - we will only need to change the !navigation and !move commands.

For the !navigation command, we also want to list out the minizones/subzones that we can travel to. Since we added the minizones relationship to the Zone model, we can easily just iterate through these. But if we are in a minizone, we should do this differently, since we don't utilize ZonePaths. We check if a Zone's minizone_parent field is NULL: If it is, we read both the minizones and navigation fields. If it is not null, we only list out the parent-zone field, since it's the only place we can go to from within the minizone.

For the !move command, we need to support moving from the zone to the minizone and back. Note that we don't have access to private threads yet, so we sort of have to mock this functionality. For moving from a zone to a minizone, we simply lock the write functionality of the main zone channel, and add the user to the thread so they can write in the thread. Note that with this, they can still read messages in the main channel, which is what we want. However, users in the main channel cannot interact with members in the minizone thread unless they also move to the minizone thread. For moving from a minizone to a zone, we can simply remove the moving user from the thread and grant them write access. Moving will also move the player's zone name as always.

### !give command
In the previous section, I mentioned that players in a the main zone should not be able to interact with the players in a minizone (though mentions will still be ok). The only command that allows for two player interaction as of now is the give command, which checks the channel's members to see if interaction is possible rather than comparing the player's zone field. If we change the functionality to the latter, it will automatically disable zone to minizone interactions since the zone name will be different. So we should complete this as a first step before moving towards introducing minizones.

### Modifying on_thread_join and on_thread_leave
Since we aren't able to support private threads yet, for now we will support players joining and leaving threads. Joining a thread should invoke functionality identical to moving from a zone to a minizone, and leaving a thread should invoke the opposite functionality. This type of functionality should continue to exist even when we bring in private threads.

### !zzcreateminizone command
In order to test being able to create a minizone, we will add a command that grants the ability to create a non-static zone. This command will simply take the name of a zone, and if that zone doesn't exist yet, we will create a thread with the corresponding name in the channel that can be joined.