![warmane-analytics-architecture](https://user-images.githubusercontent.com/11894935/232941623-847e106a-0b8f-44c4-b768-47322c532633.png)

## Crawler Concurrency

Suppose two users are visiting the site at the same time. They both want to look at the stats of two different players, and neither of those players are in the Dynamo table(s) yet. Also suppose that both players have multiple thousands of games played. Let's suppose 2500 games for each player.


We know that to get all of the data that we need, we would need to make an API request for every single game played. If we were naive, we could have our lambda function look like this:

```TypeScript
// get all games played in serial
const games = []
for(const id of matchIds) {
  const game = await crawler.crawl(id)
  games.push(game)
}
```

The above could work work, but it would be painfully slow. If a user has 2500 games played and it takes 1 second on average to get game data, this would take (2500 games * 1 second / 60) === 41 minutes. Fun fact: Lambda execution max time limit is 15 minutes.

```TypeScript
// get all of the games played in parallel
const allGames = await Promise.all(
  player.matchIds.map(id => crawler.crawl(id))
)
```
While in theory this code would get all 2500 games in 1 second, it has some major drawbacks.


The above code makes all 2500 requests _in parallel_ to warmane.com. Without restricting the lambda concurrency, both of the site visitors could make their requests in parallel too. This would result in making a total of 5,000 requests all at once to warmane.com. This runs the risk of two major issues:
1. Invoking a denial of service attack that could break warmane.**com**
2. Being detected and blocked which could break warmane.**dog**

Therefore it is important to impose restrictions on how many requests that can be made.

### Lambda code concurrency restrictions
Using a library like bottleneck or perhaps even coding it ourselves, we can limit the number of requests made at once to a specific number. Instead of asking for all of a given players games played all at once, we want to ask for a certain number of games at a time. Since we don't know what the limitations and architecture of warmane, we are going to conservatively guess a low number of 64 or 32.

### Lambda reserved concurrency restrictions.
Even with the code restrictions, although the risks are smaller we still have the same issues as we will never limit the number of concurrent site visitors. For example, 10 users all request to see the stats for different players all with tons of games played. With the code limited to 32 concurrent requests, we will be running 10 * 32 or 320 requests in parallel.

If we set the Lambda account reserved concurrency to `1` on the crawler lambda, it limits it to run only one invocation at a time. In other words, we can only crawl data for one player at a time. So now we're down to 1 * 32 max concurrent requests to warmane.com

### SQS queue
So now that we're down to 32 max concurrent requests to warmane, we still have one more problem. If two people want to request data at the same time for different players, what do we tell one of the users? 

* "Sorry error! max concurrency exceeded!"
* "Try again later"
* "This player has been queued for data collection. Try again in a few minutes"

The best answer is C. And ideally when they try again in a few minutes, there is almost no wait because we've already done the job. SQS is a way to solve this problem.

If SQS is set as the trigger for a lambda, internally AWS will have lambda poll for jobs in the queue and execute them as they come in. If for some reason the lambda execution (crawler in this case) fails, it will put the job back on the queue to try again

### Dynamo and Crawls per player restriction
Once all of the data has been collected, we store it in Dynamo in a more convenient format which also effectively caches it. When we serve data to the front end, this is where it comes from. Consider that players don't need accurate data down to the second. Up to the hour or even day is probably fine. We can pretty safely impose a **restriction of crawls per player per day** as well.

Dynamo will save a metadata type field that describes the when the crawler last ran, and the current status of the crawl. We can use this to help us impose that restriction.

### Configuration and monitoring.

All of these concurrency restrictions should be configurable, so we can monitor performance and adjust as needed.