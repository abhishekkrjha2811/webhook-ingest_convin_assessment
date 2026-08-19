# Solution

## What was broken

The service first checked if an event already existed. It then saved the event in a separate step.

If two copies arrived at the same time, both could pass the check. This caused duplicate records and increased the account count more than once.

## What I changed

I used Postgres to prevent duplicates:

- `event_id` must now be unique in the `events` table.
- The insert uses `ON CONFLICT DO NOTHING`.
- The service checks if the insert was new.
- Only a new event updates the call and account statistics.
- Added a test to check that duplicate events are ignored.

Now, sending the same event more than once does not increase the call count more than once.

## Why I chose this solution

Postgres already stores the events and account statistics. Its unique rule is safe even when many requests arrive at the same time.

Using Redis alone could lose the duplicate check when a key expires. An application lock would also be harder to use correctly when the service runs on multiple servers.

## If we handle 10,000 webhooks per second

I would keep the Postgres unique rule because it guarantees correctness. I would add a reliable queue so the HTTP handler can save the event and respond quickly.

Separate workers would process calls, statistics, and recordings. I would also add retries, batching, database connection tuning, and monitoring for errors, delays, and duplicate events.
