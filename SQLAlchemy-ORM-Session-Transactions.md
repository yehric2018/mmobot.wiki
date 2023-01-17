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

This error occurs because terminal 1 is trying to create a BankAccount with a unique primary key of 123. Typically to prevent an identical primary key from being created, we do a SELECT statement right before to make sure such an entry does not exists - the banking app actually does this as well, and correctly finds that the row with 123 does not exist. However, row 123 is created by terminal 2 before terminal 1 could create it, and this is where the issue comes in. We will call this the **primary key violation** issue, which we will resolve in the next section.

**Issue 2:** There is another more subtle concurrency issue when updating the balance. You may have noticed it when you ran this sequence of inputs:
- Terminal 1: Enter in 123 and press ENTER to create a bank account
- Terminal 2: Enter 123, bank account should already be created
- Terminal 1: Enter 11, but do NOT press ENTER for verifying the current balance
- Terminal 2: Enter 16, and note that the current balance is still 0
- Terminal 2: Press ENTER to verify the current balance and add the amount
- Terminal 1: Press ENTER to verify the current balance and add the amount
- Terminal 1: If we press ENTER one more time, we will see the current balance is $11
- Terminal 2: If we press ENTER one more time, we will see the current balance is $11
This is off. If we have two transactions both adding money, and we have indicated they were successful, then we should expect the final balance to be the sum of what we added, $11 + $16 = $27. However, this does not occur, and it is because we had a "lost write".

In this scenario, terminal 2 actually added $16 to the account, and it did get entered into the database. What we would expect to happen after this is that terminal 1 sees that the account has $16 already, and then updates the balance to 16 + 11 rather than 0 + 11. However, terminal 1 already read the old balance, and it believes that the current balance is 1. As a result, it will update the balance to 11, ignoring what terminal 2 already wrote. Therefore, we say that terminal 2's write was "lost". So this error didn't crash our application, but in a sense it is even worse than our first error: Customers of the bank app would freak if their $10000 deposit got erased by a $1 deposit.

Because both read statements utilize the same code, and we have refactored that into a separate method, we can actually fix both of these issues - killing two birds with one stone. But we will focus on the "primary key violation" issue and how to fix that, then explain why that fixes the "lost write" issue in part 3 of this guide.

## Part 2: Resolving the primary key violation (bankapp_v2.py)
Our issue is that once we run the select statement in transaction 1 to verify the BankAccount with the account ID we want does NOT exist, we want to add the row before any other transaction can run it. However, we have no control over how transaction 2 runs, so we cannot simply tell transaction 2 to interleave differently!

Instead, we are going to attempt to resolve our issue using a lock. Since we cannot prevent the second transaction from trying to read/write in between transaction 2's read and write, we can prevent the second transaction from reading/writing successfully by putting a lock on the row. The idea is that when transaction 1 reads the row, it will put a lock on it, which denies any other transactions from reading/writing to it until transaction 1 is done. Once transaction 1 is done doing the write and commits, the lock will be released, allowing transaction 2 to proceed with its read/write, which will not add any new rows because it finds the row from transaction 1 already exists.

So to add this lock, I have made an improvement - bankapp_v2.py. The only change is on **line 71** of the script, which adds a `with_for_update()` clause to the select statement. This indicates that an update will follow this read, causing the database to put a lock on the resource until the transaction ends (commit or rollback).

**Challenge 2:** Try rerunning the two terminals at the same time and see if you get the same error (or a different error?).

Upon running the terminals in the same way, now terminal 2 should get blocked when attempting to add the new row. This is what we want, because we want transaction 1 to be the one that adds the row. A question here becomes: If transaction 1 and 2 both do the SELECT statement before writing anything, doesn't that mean they both see the row as not existing, causing them both to add a new row still? This leads us to our next issue.

**Issue 3:** If you ran challenge 2 on bankapp_v2, you should notice there is a new `sqlalchemy.exc.OperationalError` regarding a deadlock being found when trying to get a lock. A deadlock is when 2 transactions lock each other's resource, which puts them both in a lingering state and prevents either of them from moving forward.

Why does this happen? When we added `with_for_update`, this actually adds a shared "gap lock" to the table before we add it. A shared lock is one that permits other transactions from reading. A shared lock can be upgraded to an "exclusive lock" if a transaction needs to perform a write on the resource, but this upgrade can only occur if that transaction is the only one holding that shared lock. Since we are acquiring a gap lock, no other transaction can add a row with the predicate we provided (in this case, account_id = 123).

So in our current scenario, both terminal sessions get ahold of the shared lock on the BankAccounts table. Then, transaction 2 is waiting for transaction 1 to release the shared lock before it can get an exclusive lock on the table add the new row. However, transaction 1 then tries to write to finish the transaction, which means it is waiting on transaction 2 to release its shared lock on the table so it can get the exclusive lock. Both transactions are waiting on each other, so the first transaction breaks with a deadlock. You may notice that after terminal 1's app crashed, terminal 2 was able to proceed, since the lock by transaction 1 was freed.

Obviously, something like might happen in our actual application, and we would want to prevent something like this from crashing our program. There are 2 ways to fix this. The first way is to set a new isolation level for our table - isolation levels describe the kinds of locking schemes that occur on a table. The default isolation level for MySQL is REPEATABLE READ, but moving it up a level would change the shared locks on reads to exclusive locks. The main disadvantage to this is that it prevents concurrent reads, which is something we very much would like to keep. Additionally, this might not entirely solve our deadlock problem - we might have transactions with multiple resources that can still result in a deadlock.

So we will take a more "braindead"-ish approach: If we get a deadlock, we are just going to retry the transaction.

## Part 3: Retry the transaction when deadlocks occur (bankapp_v3.py)
It's time for our next attempt. This time in bankapp_v3.py, we will move the create account transaction into a separate method. This is so we can do a recursive call on the transaction method if a deadlock occurs. You can find this new method on line 77.

If we try the original sequence of inputs that led to the deadlock, things should be resolved with the error messages. You may notice the "whoops" statement that got printed out - in a real system, such a cringe statement would never actually be printed out since we wouldn't be so foolish to intentionally pause mid-transaction. One thing to note is that we are checking the error code 1213, which should indicate if a deadlock has occurred or not. If another error shows up in a production system, we would still want to rollback and log what error happened.

You might notice that our "lost read" issue from earlier went away as well. This is because the problem is inherently from a resource reading an old value, which was prohibited when we added the `with_for_update()` clause to the select statement. One thing that strikes as odd, however, is that we never result in a deadlock from interleaving these statements. It appears as if there is already an exclusive lock on the first read, whereas when inserting a row, there was a shared lock.

The reason for this is that we did, indeed, acquire an exclusive lock instead of a gap lock when doing `with_for_update()`. In the first scenario for creating an account, we acquired a shared gap lock on rows that didn't exist. However in this case, since we are acquiring the lock for a row that DOES exist, an exclusive lock is acquired to ensure no other transactions can read the row until the current transaction commits with its write. We typically want to use a `with_for_update()` clause whenever we want to do a read followed by an update for a given row.

We could add deadlock handling to our balance updating transaction just like how we did to the account creation transaction. It depends on if a deadlock would be expected - in this case, we can optimistically expect no such event would occur. But it's important to consider what cases will lead to a deadlock when designing a command so we can issue a retry when necessary.

## Takeaways
From this lab, we successfully studied I banking application and how its session object interacts with the database. The patterns for WITH UPDATE and deadlock retries are important to keep in mind when dealing with multiple threads accessing the same data. There are definitely tradeoffs for upgrading a shared lock to an exclusive lock during a read, so we should consider whether we can be optimistic about concurrency over a specific row (for example, a single user it unlikely to more than one command at a single instant), or if we should be safe and assume threads can interleave.