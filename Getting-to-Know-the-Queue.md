#Getting to Know the Queue
> This is effectively a list of questions of you may have, with my answers. If you're instead looking for a list of features, here is the [feature index](https://github.com/CS70/ohquu/wiki/Feature-Index)?

##Why?

For both the students and the course staff, this app features a few benefits:

- Everyone can sign in with Google and immediately start using the app, without having to register an account. Students and staff alike.
- Everyone can see an estimated wait time, based on staff members present and activity in the past 3 hours. This can be used to determine how many more staff members are needed.
- Students can see which and how many staff members are actively processing requests.
- Staff can configure request categories and have the option to prioritize some request types over others.
- Staff can enable (enabled by default) locations, so that the queue can be used in multiple locations concurrently.

##Usage

###Is it a hassle?
In Fall 2015, 1400+ students took CS61A. Office hours often ended up overcrowded, with 50-60 students at a time in a tiny room in Evans. The alternative to a queue app was lists of names on the whiteboard, which wasn't sustainable after a while. The app definitely wasn't a hassle. I've kept this app as simple as the original one was. Click "start helping" in the bottom-right of any page to start helping, right away.

###I logged in, but how do I request help?
Only non-admin users can request help. Anonymous users may or may not be able to request help, depending on how your app's settings are configured. By default, anonymous users *may* request help. Click on the "request help" button in the bottom-right of your screen.

###How do I process the queue?
After logging in, click on the "start helping" button in the bottom-right of your screen. If your app has the locations option enabled, you'll be greeted with a list of locations. Select your location to start helping requests at that location.

###Do I need to configure anything to get it working?
The only requirement is a Google Client ID for Google signins. If we're already in touch, I will get this setup for you. If we're not in touch, feel free to email me at alvinwan[at]ischool.berkeley.edu.

##Getting Started

###I'm not convinced. I'd like to try it.
You can find a working installation at [http://ohquu.herokuapp.com](http://ohquu.herokuapp.com)! If I've already added you as an admin, you can login with Google to start using the admin features. Just make sure the email you authenticate with, is the email I specified in the email. No additional verification required.

###How do I get it setup?
If you're a sysadmin or a professor with some time, the README contains [instructions](https://github.com/CS70/ohquu#installation). Otherwise, email me at alvinwan[at]ischool.berkeley.edu, and I'll get it setup for your course.