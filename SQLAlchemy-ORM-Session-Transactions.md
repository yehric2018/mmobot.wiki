The purpose of this page is to walk readers through an interactive tutorial to better understand how the SQLAlchemy Session works in handling transactions. This is important because the MMO bot will be dealing with several different threads that may be running database operations concurrently. We need to design the game so these threads can interact without introducing issues with our database consistency, which will be important to keep the game in a playable and fair state.

For this guide, we will utilize a pseudo-banking application. The first versions of the banking application has a few race conditions that will impact the performance of the system, so we will go through a few iterations of the application to eliminate these consistency issues.

## Part 0: Running the Bank App
The lab is located in `simulations/sqlalchemy/transactions`. It is a command line application that allows you to create a shared bank account and update the account's balance. This bank app can be run in multiple windows/sessions, which we will learn later is problematic.

We will begin with `bankapp_v1.py`. After activating the Python virtual environment, you can `cd` into the directory with the script and run it with `python bankapp_v1.py`.

You will be first prompted with entering in a number, which will be the ID of the bank account that you want to create. After this, you can enter in another number which represents how much you want to add/subtract to the account's balance. At the very end, it will display the final balance for your account, before wiping all the data for the table and closing the application.

## Part 1: Integrity Error (bankapp_v1.py)
Now that you have had the chance to play around with a single session of bankapp, open up a second terminal and navigate to the same directory as the first terminal. Whenever you need to press ENTER in the application, this causes the application to pause execution. So by running the same app in different terminals simultaneously, you can cause the two sessions to interact with each other if they are dealing with the same database row.

**Challenge 1:** Can you try and find two interleavings of the applications that will cause the app or database to break? One of these interleavings will lead to an error that crashes the app. The second interleaving doesn't cause the application to break, but it causes the database to store the incorrect information. Try to find these, and think about why such issues might be occurring!

**Issue 1:** The first problematic interleaving can be found by starting the application in two terminals, and entering the following in each of them:
- Terminal 1: Enter in 123, but do NOT press ENTER for creating a bank account
- Terminal 2: Enter in 123
- Terminal 2: Press ENTER to create a bank account
- Terminal 1: Now press ENTER to create a bank account
The result will be a `sqlalchemy.exc.IntegrityError` that crashes the program, stating there is a duplicate entry for 123 in the BankAccounts table.

This error occurs because terminal 1 is trying to create a BankAccount with a unique primary key of 123. Typically to prevent an identical primary key from being created, we do a SELECT statement right before to make sure such an entry does not exists - the banking app actually does this as well, and correctly finds that the row with 123 does not exist. However, row 123 is created by terminal 2 before terminal 1 could create it, and this is where the issue comes in.

We will call this the "primary key violation" issue, which we will resolve in the next section. Note there is also the other concurrency issue that I have not defined yet, but will explain in part 3!