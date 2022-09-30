## Background
Manually testing throughout the development cycle can be a pain. Any change has the potential to break any part of the repository, and it is our hope that any version of the repository pushed onto Github is succeeding. As of now, we verify this by doing end to end testing on the development Discord server, which takes a lot of time and energy. By introducing automated testing, we can significantly reduce the effort by getting rid of the overhead of manual end to end testing.

## Requirements
1. Create a personal Discord server/guild specifically for testing that is separate from personal dev server, staging, or production.
2. The bot used can be the same as dev, since there's no reason for them to run at the same time. If we add this bot to the testing server, it should respond to any command sent to the Discord server.
3. For each Discord command, we should create a testing bot that is able to run commands within the testing Discord server, as well as read the output from our test bot.
4. The new testing bot should verify the output of the command bot matches what is expected.
5. After running any test, we should purge all the messages in the server to start from a fresh state.
6. We might consider adding some testing utils that will quickly add new items to the database.
7. Be able to run a quick command that will run all the tests automatically for us.

## Design
This will be a multi-stage project that has many pieces. We should aim to split it into several different steps/commits.