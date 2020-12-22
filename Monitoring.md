Using tools provided by Google cloud service, we created three policies to monitor our web application. 

First one monitors the uptime of our application and fires the alert if the app is down.

Second monitors the amount of 4xx responses that are returned to our user's requests.

Third monitors the amount of 5xx responses that are returned.

Both second and third policies fire the alert when the amount of 4xx or 5xx responses surpasses a certain given threshold.

# Creating an alerting policy

To create an alerting policy first we need to figure out which metrics should be tracked. Then we can add them to the conditions of our policy. Let's create a policy to alert us when the amount of 4xx class responses surpasses a certain threshold

![create](https://i.imgur.com/3cM0RFE.jpg)

In the target, we enter a query, that we described in [Telemetry](https://github.com/YuriyLisovskiy/OOA_Team_XAEA/wiki/Telemetry) section of our report. In the configuration, we put conditions to trigger our alert

![condition](https://i.imgur.com/2TgUheu.jpg)

Next, we need to define who needs to be notified about a policy violation. How to manage notification channels we will describe later.

![alert](https://i.imgur.com/ezmyWV2.jpg)

As the last step, we need to put the name of our policy, so that it is easy identifiable what it monitors.

![name](https://i.imgur.com/jQo8LCr.jpg)

We can see all defined policies and view their details as shown below.

![policies](https://i.imgur.com/oHv8QoQ.jpg)
![details](https://i.imgur.com/tPkBLX7.jpg)

Let's look into the last one - uptime failure. This one uses the usual kind of metrics, that we described in [Telemetry](https://github.com/YuriyLisovskiy/OOA_Team_XAEA/wiki/Telemetry), but an uptime check

![utc](https://i.imgur.com/ww1q0aS.jpg)

Here are the details of this check, as can be seen in the Edit tab.

![name](https://i.imgur.com/7B3LsLM.jpg)
![target](https://i.imgur.com/swHOmco.jpg)
![rv](https://i.imgur.com/Itli4Bb.jpg)

Last but not least, we need to have the notification channels set up. We chose to use email notification and Cloud Console Mobile App notification as our notification channels.

![nc](https://i.imgur.com/T9sP4oO.jpg)

Here is how to register a device to receive notifications about incidents.

<img height="900" src="https://i.imgur.com/SSSBTLL.jpg" alt="subs1"/>
<img height="900" src="https://i.imgur.com/qOnahy8.jpg" alt="subs2"/>

Below are shown the examples of notifications and emails through which we are notified about the incident.

<img height="900" src="https://i.imgur.com/nlTY18q.jpg" alt="Notification about incident"/>
<img height="900" src="https://i.imgur.com/7e9vdPy.jpg" alt="Incidents report in app"/>
<img src="https://i.imgur.com/KIe4l5E.jpg" alt="Email notification about incident"/>
<img src="https://i.imgur.com/RhgCJPg.jpg" alt="Email notification that incident was resolved"/>

Google Cloud stores information about the incident, and it can be reviewed later on.

![inc det](https://i.imgur.com/3PNCm6e.jpg)

[< Telemetry](https://github.com/YuriyLisovskiy/OOA_Team_XAEA/wiki/Telemetry)