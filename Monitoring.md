Які стоять алерти

Using tools provided by Google cloud service, we created three policies to monitor our web application. 

First one monitors the uptime of our application and fires the alert if the app is down.

Second monitors the amount of 4xx responses that are returned to our user's requests.

Third monitors the amount of 5xx responses that are returned.

Both second and third policies fire the alert when the amount of 4xx or 5xx responses surpasses a certain given threshold.

Below are shown the examples of notifications and emails through which we are notified about the incident.
![Notification about incident](https://i.imgur.com/nlTY18q.jpg)
![Incidents report in app](https://i.imgur.com/7e9vdPy.jpg)
![Email notification about incident](https://i.imgur.com/KIe4l5E.jpg)
![Email notification that incident was resolved](https://i.imgur.com/RhgCJPg.jpg)