#Feature Index

##Deployment

###Apache2
This repository comes with a WSGI script `index.wsgi` and Apache2 configuration file `queue.conf` for deployment with Apache2. Simply symlink or copy the apache configuration file into `/etc/apache2/sites-available/`, and then activate the queue's configuration using `sudo a2ensite queue`.

###Heroku
This repository comes with a `Procfile` and `runtime.txt` for immediate deployment to Heroku. With a local installation of the Heroku client library, run `heroku create` and `git push heroku master` to deploy.

##Conveniences

###Estimated Wait
Based on past wait times, the queue offers an estimated wait time. Staff can use this to gauge the amount of help needed.

###Live Updates
All public-facing queues and the admin help screen will show live updates, polling silently and updating when necessary.

###"Delay" Option
If a staff member feels ill-equipped to address an inquiry, he/she may click "delay" a request to defer it to the next staff member tending to the queue. Students may also request to be delayed.

##Security

###Google Login
This allows users to sign in using Google. No registration required.

###Default Login
This is a misnomer; it is disabled by default. This is the built-in login and registration system that comes with the application.

###Require Login
Require users to login before submitting requests. This is disabled by default, so user can get started submitting requests without logging in.

###Application Secret
See `config.cfg` (or the original [`default-config.cfg`](https://github.com/CS70/ohquu/blob/master/default-config.cfg)) to change the application secret.

##Request Configuration

###Inquiry Types
If enabled, students will be able to select a request type when submitting a request. Staff can then prioritize certain types of requests over others. During the help process, staff will be prompted with a selection of types, to determine which type to help next.

###Assignment (Restrictions)
Enable to restrict the assignments that students can place a request for. For example, to limit all requests to `hw0` and `hw1`:

```
hw0,hw1
```

Whether or not "Inquiry Types" is enabled, all requests will be restricted by this list of assignments. If you would like to configure assignment restrictions by inquiry type - for example, if `quiz` can only request `hw0` and `hw1` but `question` can request any:

```
question:*
quiz:hw0,hw1
```

###Location Selection
Enable to allow users to select a location for each request.

###Locations
Manually specify a list of locations. Only takes effect if "Location Selection" is enabled. Otherwise, users can enter any location. This could be useful if students, say, specify the different parts of the Woz Lounge.

##Basic Configuration

###Name
This is your application name.

###Description
This is your application description. If the "Large Banner" option is enabled, this will be displayed on the queue's home page.

###URL
This is your course website URL. If the "Large Banner" option is enabled, this will be displayed on the queue's home page.

###Large Banner
This is a relatively large banner on the frontpage including your course description and URL. It's largely an unnecessary aesthetic, so it is disabled by default.