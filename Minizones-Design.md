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