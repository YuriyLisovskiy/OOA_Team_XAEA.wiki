Using tools provided by Google Cloud services, we collect information about the amount of 4xx and 5xx class errors. Using this information we set up a couple of alerts, as described in [Monitoring](https://github.com/YuriyLisovskiy/OOA_Team_XAEA/wiki/Monitoring).

Additionally were set up metrics to monitor retention rates for our app. We monitor the number of users, that visited our front page, scrolled down to see more artworks, and submitted their own works to our site.

# Creating a log-based metric

On a Log Explorer Page we can see all logs collected by Google Cloud Service.

![log explorer](https://i.imgur.com/31QU3zb.jpg)

Query builder allows us to find logs that contain the necessary information.

![query](https://i.imgur.com/HUThNVp.jpg)
![result](https://i.imgur.com/pSBeEPm.jpg)

We can save queries for future use and edit previously saved queries.

![save](https://i.imgur.com/GhQ64Ig.jpg)
![edit](https://i.imgur.com/e6qe4LR.jpg)

"Recent" tab allows to view and run again all of recently ran queries.

![recent](https://i.imgur.com/6VT8ulK.jpg)

Each log entry contains detailed information that can be used in queries.

![entry](https://i.imgur.com/l0BMmMO.jpg)

After we created a query that satisfies us, we can create our metric. On the Log Explorer page in the "Actions", we can find a "Create metric"
![button](https://i.imgur.com/MbcLSlt.jpg)
which leads to the metric creation page

![mcp](https://i.imgur.com/ACvwbL5.jpg)

All created metrics can be viewed on Log-based Metrics page.

![lbmp](https://i.imgur.com/4GB9d5y.jpg)

# Exploring metrics

In the Metrics Explorer tab of Monitoring tool in Google Cloud Platform, we can use previously defined metrics to visualise collected data.

First, we need to construct a query. Let's display data about 4xx class responses. We can either write our query by hand

![hw query](https://i.imgur.com/D5GEgZI.jpg)

or select the parameters suggested by the system

![selected](https://i.imgur.com/j9M1Bl4.jpg)

Here we select resource type and metric that we want to visualise

![empty](https://i.imgur.com/OpLsBQZ.jpg)
![resource](https://i.imgur.com/dY7fWMQ.jpg)
![metric](https://i.imgur.com/XqDb1Y7.jpg) 

Already we can see some results

![results](https://i.imgur.com/OBmr8ZD.jpg)

Next, we need to filter these results, so that they contain only 4xx responses, and group them by the response class so that our chart will consist of a single line for all the 4xx responses.

![filter](https://i.imgur.com/aJBLR4Y.jpg)
![group](https://i.imgur.com/v10cp7A.jpg)

Here we can see a stacked area chart of 4xx responses aggregated by the sum or 99-th percentile. 

![chart](https://i.imgur.com/X9HflDb.jpg) 

Similarly, as a metric, we can use user-defined log-based metric.

![lbmm](https://i.imgur.com/sCehChj.jpg)

In that case, we don't really need to select any of the filters or grouping.

![results](https://i.imgur.com/OvZNOek.jpg)
![zoomed](https://i.imgur.com/IKQBoYh.jpg)

## Summary

Below can be seen graphs depicting 4xx and 5xx response rates in the last 6 days. A spike of 4xx class responses can be seen on Dec 17 at 17:13. Reports regarding this incident can be seen in [Monitoring](https://github.com/YuriyLisovskiy/OOA_Team_XAEA/wiki/Monitoring) section. 

![4xx and 5xx](https://i.imgur.com/2XQLQpV.jpg)

The image below shows rates at which users visit our pages and create artworks in the 6-hour window. Here we can see that fewer visitors are scrolling down to the second page than just enter the website. And even fewer visitors are creating new artworks.

![retention rates](https://i.imgur.com/ChCAdRQ.jpg)

[< Hosted Service](https://github.com/YuriyLisovskiy/OOA_Team_XAEA/wiki/Hosted-Service) | [Monitoring >](https://github.com/YuriyLisovskiy/OOA_Team_XAEA/wiki/Monitoring)