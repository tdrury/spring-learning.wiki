
# Why Automated Testing?

From a conversation that occurred some time ago:

*  **me**: "Did you write unit tests?"
* **dev**: "No. I tested it and it works."
*  **me**: "It works today. What about next week? Next month? Are you going to be around to test it then? Are you going to test it every time another developer enhances the code or changes a dependency?"
* **dev** -> begins the [5 stages of grief](https://en.wikipedia.org/wiki/Five_stages_of_grief).

# Testing Triangle

![Testing Triangle](https://private-user-images.githubusercontent.com/294530/407368930-4c732804-6291-47cb-9ff1-aff6368f502d.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzgwNzc0ODcsIm5iZiI6MTczODA3NzE4NywicGF0aCI6Ii8yOTQ1MzAvNDA3MzY4OTMwLTRjNzMyODA0LTYyOTEtNDdjYi05ZmYxLWFmZjYzNjhmNTAyZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwMTI4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDEyOFQxNTEzMDdaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0zZmY2MGYyYmE3M2FjNGUzMzM1MGFlNTdmNjUzYWM4NWRlYWVjOGQ0YzUzOWEzYTY0MjhjM2VhNWRmNzVhNmE5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.Qc-B99dOyb8w6Y6OMhIaIOb5_t-4yWU2ZbvFjOLirqQ)

* Unit tests are very small, test a single method, and run fast. They should account for the majority of your tests.
* Integration tests check an entire (public or internal) API method. They take longer to run. There are far fewer integration tests than unit tests since there are far fewer APIs than methods.
* System integration tests are generally "smoke" tests that verify the system components/apps can talk to one another. Each test can take many seconds to run. There are far fewer system integration tests than integration tests since there are far fewer component connections than APIs.
* Manual tests should be limited to exploratory testing and scenarios that cannot be automated.

# Test Types

Each level of the testing pyramid contains tests of similar scope, but might utilize different technology/tools to verify the behavior of the code under test.

## Unit Tests

Unit tests verify the smallest possible callable code - typically a method/function. If that code collaborates with other components, then the collaborating component should be replaced by a [test double](https://martinfowler.com/bliki/TestDouble.html).

Unit tests are run at build time and, preferably during PR builds. Running during a PR build ensures that code which breaks a test is not merged into the main branch.

## Integration Tests

Integration tests (IT) should cover testing code which is not already under test by unit tests. Examples:

* Messaging service (e.g. Kafka) is down - do microservice behave properly? PO should define behavior when a service is not available.
* Microservice calls another microservice: what if the called microservice is not responding? Does caller behave as defined by PO/architect/design?
* Roles and Authorizations and licensing

Integration Tests (IT) are run against the deployed application which separates them from unit tests which are executed at build time. OPA is used for UI integration tests and Cucumber is used for API integration tests. Both OPA and Cucumber use Gherkin to specify test cases, allowing non-developers such as product owners and QA to use a single language in both layers.

### API Functional Tests

Integration tests verify the functionality of a single API method. Integration tests are run after deployment to the integration testing space. 

### API Contract Validation Tests

API contract validation tests verify the documented API interface is not broken.

more tbd

### UI Tests

UI tests exercise the user interface and mocks back-end service calls. UI tests can also validate accessibility features of the UI. UI tests are run after deployment to the integration testing space.

## System Integration Tests

System integration tests (SIT) should cover testing code that is not already under test by unit tests and integration tests. Example might be:

* Do the correct tiles/menus/features appear based on the roles/scopes of the test user?
* Are business objects created in ERP and sent to the microservice(s) processed correctly?
* Are business objects created in the microservices sent and processed correctly in the ERP?

### System Tests

tbd

### Load/Performance Tests

tbd

## Manual Tests

Manual tests should be limited to [exploratory testing](https://www.guru99.com/exploratory-testing.html) and scenarios that are not possible to automate.

