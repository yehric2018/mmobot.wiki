**NOTE:** Originally the plan was to introduce automated end to end testing - however, it is much simpler to create mocks of the bots and contexts for much simpler unit testing. Therefore, we will pivot towards utilizing mocks instead, allowing us to test without an additional discord server being created.

Although some aspects of this project were implemented, most of it will be reconsidered by using mocks, which you can find detailed here: [Mocking Discord elements for unit testing](https://github.com/yehric2018/mmobot/wiki/Mocking-Discord-elements-for-unit-testing)

## Background
Manually testing throughout the development cycle can be a pain. Any change has the potential to break any part of the repository, and it is our hope that any version of the repository pushed onto Github is succeeding. As of now, we verify this by doing end to end testing on the development Discord server, which takes a lot of time and energy. By introducing automated testing, we can significantly reduce the effort by getting rid of the overhead of manual end to end testing.

## Requirements
~~1. Create a personal Discord server/guild specifically for testing that is separate from personal dev server, staging, or production.~~

2. Set up a testing database, then set environment variables specifically for testing.

~~3. The bot used can be the same as dev, since there's no reason for them to run at the same time. If we add this bot to the testing server, it should respond to any command sent to the Discord server. **However, we need to make sure the bot writes to and reads from the testing database instead.**~~

~~4. For each Discord command, we should create a testing bot that is able to run commands within the testing Discord server, as well as read the output from our test bot.~~

~~5. The new testing bot should verify the output of the command bot matches what is expected.~~

~~6. After running any test, we should purge all the messages in the server to start from a fresh state.~~

~~7. We might consider adding some testing utils that will quickly add new items to the database.~~

~~8. Be able to run a quick command that will run all the tests automatically for us.~~

## High Level Design
This will be a multi-stage project that has many pieces. We should aim to split it into several different steps/commits.
### Create a Discord channel setup script
In case we want to add in new individual development or testing servers, it's a pain to have to add all the necessary channels ourselves. The solution is to have a script called setup_server.py that will add these channels for us, as well as the permissions. This assumes we have an empty Discord server just newly created, and we can utilize Discord's client commands to create the necessary channels and set them to the correct permissions.

Once this is set up, we can simply run the setup script whenever someone needs a Discord channel set up with the correct channels. If someone already has the correct channels and the script is run, the script should not make any changes to the server. Any example usage would be `python setup_server.py [SERVER_ID]`

We can have our main command bot turn on to set up the server, though during this time the bot will not respond to any commands.

### Creating the new Discord server
This part should not require much coding. All we need to do is create a new Discord server for testing and add our command bot to listen on the new server. We run the previously created setup script to add all the channels onto it, then try running the command bot and run a few test commands to make sure it's working.

### Setting up and attaching to a testing database
Making the database is pretty simple - just open up MySQL and run a `CREATE DATABASE` command. But if we run setup_static.py, it will setup the dev instance instead of the test instance. So we should add an option to that script to populate the static data for the test database, or create an equivalent setup_static_test.py script that specifically sets up the test database. The first option seems most intuitive, but the problem is that we would have to remember to run the script every time before we are going to run tests. Still, we will use the first option for now, checking if we provide a --test option when running the command. If so, we read in `MYSQL_TEST_DATABASE_NAME` instead of `MYSQL_DATABASE_NAME` from the env file.

~~## Making the test bot~~
~~The main functionality of the test bot is that it should respond to function calls we give to it that causes it to send a message to the desired channel. Then, the bot should be able to read the messages and determine whether the output is correct.~~

~~In order to test different interactions, we need to create at least 3 different mock user bots that will send messages as well. The main testing bot can be one of these mock users, but for testing the !give command that currently exists, we will eventually want to create another bot that can only send 1 message. Because the main testing bot should have the same functionality, we will make it a TestManagerBot, a subclass of TestBot that will give it more permissions to do things besides just sending messages.~~


