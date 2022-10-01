## Background

In a previous project which was left unfinished, we made steps towards allowing for the easy testing of Discord commands. However before we got to testing the commands, we have decided to pivot towards using a mock Discord server rather than a separate test server. There are several benefits to this:
1. Waiting to send and read Discord messages will likely have high latency, which is not what we want for quick testing checks.
2. Testing the main bot is not really necessary - all we need to test is the commands.
3. Managing an entire server just for testing adds a lot of overhead and extra management, it would be good if developers only need to own a single Discord server.

As a result, we will instead resort to making test files for each command at a time. For example, we will have a test_commands_inventory.py that will contain all tests related to inventory.

## High Level Design

### Concept of !move command

To demonstrate how this would work, I will describe how the !move command would be mocked.

!move takes in 4 arguments: bot, context, args, and engine.
- Bot would be an instance of the MMOBot, however we will create a subclass of that called MockMMOBot - the only thing we need from this bot is the zones. In fact, since the rest of the properties of bot are pretty useless, we can probably just change the function headers for all these commands and just pass in zones instead of bot.
- Context is a MockContext. In this particular !move function, we access context.author, context.channel.name, and context.guild.channels. We can set all of this up as a test fixture, then pass the MockContext into the function call. Additionally, we make several calls to context.send, which is async. To deal with this, we can simply override Context's send function to instead write a message to a stream. We will come up with a particular format to follow when writing to such mock channels.
- Args is simply an array of strings, which should just include the zone name that we need to travel to. This will be relatively simple to include.
- Engine allows us to read from the database. Eventually we might need to write to the database. For now, we will use the actually database since we have already set up a test database. We'll just need to make sure to clean everything up after each test is finished running.

Within the method, we start with some error checks that are mostly straightforward. We will need to create actual Member objects to place inside the context object, then test giving administrator privileges or no administrator privileges.

Next, we establish a session in the database specified by the passed-in engine. We select the Zone to get all the nearby locations, which should be static data. We do simple check on the Zone and Zonepaths to ensure they are adjacent.

Now we need to deal with the channel change. First we send a message to our current channel - this will need to be similar to the context.send that we mocked, so perhaps they can utilize the same test function that causes them to write to a mock stream. To create this version of send on the channels, we will create a mock subclass of TextChannel where we overwrite the send function. We will also need to do this with the destination channel. After this, we need to change the permissions of the channels. We don't need to mock these, since later we can just check the permissions to verify they are set correctly.

### What needs to be mocked?
Basically anything that we can't construct on our own needs to be mocked. Such classes are normally constructed within discord.py by being retrieved from other calls, but since we don't use an actual Discord server, we need to create mocks for those things.
1. TextChannel
2. Context
3. Guild
4. Role (this is optional, since we don't really use this yet)
5. Member
6. Message (likely won't need since we just maintain a list of strings: also send doesn't take in a client, which prevents us from figuring out the message author. Since we are only testing the command functions themselves and not the bot responsiveness, we can assume all messages written to the streams are by the bot)

Note that in the discord.py library, these classes are immutable. We also don't have access to their constructors. This means we unfortunately cannot inherit from them as subclasses because we won't be able to modify many of the fields that need to be accessed. Therefore for now, we will just create new classes that have many of the same properties. Later, we can create a generic MMOMember, MMOContext, etc. that unions the discord type with the mock type, which should hopefully allow us to enforce types later on into the command functions.

### Project steps
We can break this project into several steps.
1. Create all the mock classes.
2. Create tests for the mock classes.
3. Create util functions that can make quick modifications to the test database.
4. Create tests for the !move command.
5. Create tests for the !navigation command.
6. Create tests for the !inventory command.
7. Create tests for the !give command.
8. Create tests for the !name command.
