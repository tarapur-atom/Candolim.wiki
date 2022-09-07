A common stack for batch could be:

A data warehouse for central access to data (e.g. [Snowflake](https://www.linkedin.com/company/snowflake-computing/) or [Databricks](https://www.linkedin.com/company/databricks/))
A data modeling tool to express feature logic (e.g. [dbt Labs](https://www.linkedin.com/company/dbtlabs/))
A scheduler to orchestrate feature computation (e.g. Airflow)

With this stack, scheduled jobs (~daily) kick off the materialization of feature tables, which can be consumed on demand by ML models.

![image](https://user-images.githubusercontent.com/106875161/188926673-01e4c618-ff34-462b-aa34-b5040ce45116.png)

Then comes the first hurdle. **Online Model Inference.**

Suddenly machine learning models need very fast access to feature data. Like SLAs of 100ms fast.

The code you wrote to read features from your data warehouse won’t cut it anymore.

So just throw some [Redis](https://www.linkedin.com/company/redisinc/) at it and you're all good right? Wrong!

Now you've got standing infra to maintain. S*** fails and you are facing dreaded downtime my friend.

And then, it all really hits the fan when you start to need fresh features.

Why is that hard? Well, the first challenge is simply figuring out where fresh data will come from!

Some common sources are:
Streaming data (e.g. Kafka)
Third-party APIs (e.g. Plaid)
Transactional databases (e.g. Postgres)
Internal APIs managed by other teams
Application context

Simply hunting down all of these sources of data (to match what was available in your data warehouse) makes you reach for the aspirin bottle.

Making it worse, you’ll often need a unique set of tooling to query and transform each of these sources of data into features.

Now, congrats you just got yourself more standing infrastructure to monitor - microservices, stream processing jobs, and transactional databases.

This means more monitoring to build and more on-call burden.
