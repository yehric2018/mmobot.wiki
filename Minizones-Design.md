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