
# Why Automated Testing?

From a conversation that occurred some time ago:

*  me: "Did you write unit tests?"
* dev: "No. I tested it and it works."
*  me: "It works today. What about next week? Next month? Are you going to be around to test it then? Are you going to test it every time another developer enhances the code or changes a dependency?"
* dev: -> begins the [5 stages of grief](https://en.wikipedia.org/wiki/Five_stages_of_grief).

Purpose

![Testing Triangle](https://private-user-images.githubusercontent.com/294530/407368930-4c732804-6291-47cb-9ff1-aff6368f502d.png)

* Unit tests are very small, test a single method, and run fast. They should account for the majority of your tests.
* Integration tests check an entire (public or internal) API method. They take longer to run. There are far fewer integration tests than unit tests since there are far fewer APIs than methods.
* System integration tests are generally "smoke" tests that verify the system components/apps can talk to one another. Each test can take many seconds to run. There are far fewer system integration tests than integration tests since there are far fewer component connections than APIs.
* Manual tests should be limited to exploratory testing and scenarios that cannot be automated.

