The [Mockito API docs](https://www.javadoc.io/static/org.mockito/mockito-core/2.12.0/org/mockito/Mockito.html) provide basic usage information.

# Good Practices 

## Arguments Should Be Specific

When calling `when()` and `verify()` arguments passed to the mocked method should be as specific as possible.

Since the `methodUnderTest` is providing the arguments to the mocked method, verifying the values, contents, etc. of the arguments has same importance as asserting the results of the `methodUnderTest`.

Some examples:

```java
@Test
public void methodUnderTest_givenX_thenY {
    // given
    ...
    when(mockService.getTenant("source-db", "1")).thenReturn(dummyTenant);              // good
    when(mockService.getTenant(isA(String.class), eq("1"))).thenReturn(dummyTenant);    // bad: what if arg 1 is an empty String?
    when(mockService.getTenant(any(), any())).thenReturn(dummyTenant);                  // terrible! avoid using any(); reject PRs using any().
 
    // And remember: if one argument uses a Mockito Argument Matcher, then all the arguments must!
    when(mockService.getTenant(contains("test"), eq("1"))).thenReturn(dummyTenant);     // 2nd arg must use eq() since first arg uses contains()
 
...
 
    // then
    ... results verified
    verify(mockService).getTenant("source-db", "1");            // good
    verify(mockService).getTenant(isA(String.class), eq("1"));  // bad!
    verify(mockService).getTenant(any(), any());                // horrible! Reject any PR looking like this.
}
```
There may be some cases where `any()` must be used, but I'd request a good, detailed explanation from the author telling me why.

## verify() Only When Needed

If the returned values from a mocked method become part of the values which are asserted, then calling `verify()` may not be necessary. For example:

```java
@Test
public void getStepDetails_givenStepHasOneStartAndOneComplete_thenStepDetailsReturned() {
    // given
    String step = "Step1";
    List<StepLogDto> stepLogs = buildStepLogsWithOneStartAndComplete(step); // internal test method to build a test Step Log data structure
    doReturn(stepLogs).when(stepService).getStepLogsForStep(step);
    ...
 
    // when
    StepDetailsDto stepDetails = stepService.getStepDetails(step);   // method uses stepLogs above to generate Step Detail information
 
    // then                                                                         
    StepDetailDto stepDetail = stepDetails.get(0);                   // no need to call verify() on mocked method getStepLogsForStep()
    assertThat(stepDetail.getOperation(), is("OP1"));                // these assertions will fail if stepLogs was not returned by the mock call         
    ...
    assertThat(step.getLastCompleteTime(), is(Instant.parse("2022-06-20T02:00:01.00Z")));
}
```

When your mocked call does not participate in the final results that are asserted upon (especially when a mock has a `void` return type), then `verify()` is needed.

# Useful Patterns

## Argument Matcher For Generic Classes

Matching a class when that class has generics requires a specific syntax. In the example below, the class `Select<T>` needs to match `Select<Signatures>`.

```java
...
    @Mock
    CqnService mockSignatureRepository;
    @Mock
    Result mockResult;
 
    @Test
    public void methodUnderTest_givenX_thenY {
        // given
        List<Signatures> signatures = ...;
        doReturn(mockResult).when(mockSignatureRepository).run(ArgumentMatchers.<Select<Signatures>>any());
        doReturn(signatures).when(mockResult).listOf(Signatures.class);
        ...
    }
```

## Mocking Method to Return Different Results With Different Arguments

Example is pretty self-explanatory:

```java
@Test
public void methodUnderTest_givenX_thenY {
    // given
    String tenantId = "tenant-1";
    String sourceService = "source-db";
    String destService = "dest-db";
    ...
    DbServiceInstance mockDbServiceInstance = mock(DbServiceInstance.class);
    ...
    when(mockDbManagerService.getTenantDataSource(sourceService, tenantId)).thenReturn(sourceDb.getDataSource());
    when(mockDbManagerService.getTenantDataSource(destService, tenantId)).thenReturn(null);
 
    // when
    ... methodUnderTest called
 
    // then
    ... results verified
    verify(mockDbManagerService).getTenantDataSource(sourceService, tenantId);
    verify(mockDbManagerService).getTenantDataSource(destService, tenantId);
}
```

## Mocking Method to Return Different Results With Same Arguments

There are cases where you want to mock a method but want the method to return different results during the calls. When setting up mocks, think of each call to `when()` as recording your desired behavior which will be played back - in sequence - when the mocked method is called.

In the example below, the `methodUnderTest` uses the `ManagedServiceInstance` class to get the status of some underlying service. The `methodUnderTest` is supposed to wait until the status of the service is `OperationStatus.CREATION_SUCCEEDED`. We want to test the case where the initial calls to `getStatus()` return a pending status of `OperationStatus.CREATION_IN_PROGRESS` before returning the `OperationStatus.CREATION_SUCCEEDED` status. We create a mock of `ManagedServiceInstance` and tell it that the first three calls to `getStatus()` should return `OperationStatus.CREATION_IN_PROGRESS` and the last call should return `OperationStatus.CREATION_SUCCEEDED`.

```java
@Test
public void methodUnderTest_givenX_thenY {
    // given
    ...
    ManagedServiceInstance mockManagedServiceInstance = mock(ManagedServiceInstance.class);
    ...
    when(mockManagedServiceInstance.getStatus())
        .thenReturn(OperationStatus.CREATION_IN_PROGRESS)
        .thenReturn(OperationStatus.CREATION_IN_PROGRESS)
        .thenReturn(OperationStatus.CREATION_IN_PROGRESS)
        .thenReturn(OperationStatus.CREATION_SUCCEEDED);
 
    // when
    ... methodUnderTest called
 
    // then
    ... results verified
    verify(mockManagedServiceInstance, times(4)).getStatus();
}
```

# Class-Specific Examples

## Mocking and Verifying Spring JdbcTemplate

### Perils of Hamcrest Matchers and Mockito Argument Matchers

> NOTE:
> This may not be an issue any more with the latest Hamcrest and Mockito releases as they seemed to have coordinated 
> their classes to have better compatiability.

There are two unique challenges to mock/verify Spring's `JdbcTemplate`:

1. Matching the generic `RowMapper<T>`
2. Organizing the imports of Mockito and Hamcrest matchers

Because `JdbcTemplate.query()` is so overloaded, you can't easily use `any()` everywhere - and as noted above - you don't want to. Additionally, because Mockito borrows some static method names from Hamcrest, you may end up using a Hamcrest `Matcher` when you meant to use a Mockito `ArgumentMatcher`. This will often result in a confusing runtime error:

```bash
org.mockito.exceptions.misusing.InvalidUseOfMatchersException: 
Invalid use of argument matchers!
3 matchers expected, 2 recorded:
```

This is the error you get when you attempt to mock a method but you've used a combination of actual arguments and `ArgumentMatchers`. For example:

```java
when(myMock.doStuff("123", any()))   // Can't combine real arguments with ArgumentMatchers
    .thenReturn(something);
```

The above example is fairly obvious, but how about this example:
```java
when(myMock.doStuff(eq("123"), any(Object[].class)))   // eq() and any() are both ArgumentMatchers, right? Wrong...
    .thenReturn(something);
```

Above, `any(Object[].class)` is a Hamcrest `Matcher`. The correct Mockito `ArgumentMatcher` would be `any()`.

If all else fails, you can explicitly call `ArgumentMatcher.any()` or `Matcher.any(...)` but I find that simply importing Hamcrest `Matchers` after Mockito's `ArgumentMatchers` works - see the examples below.

### Mocking JdbcTemplate

This first example is not ideal since it doesn't validate the final `varags` to `JdbcTemplate.query()`:

---
*Non-Ideal Solution*
---

```java
...
import static org.mockito.ArgumentMatchers.*;          // import Mockito ArgumentMatchers before Hamcrest matchers
import static org.mockito.Mockito.doReturn;
import static org.hamcrest.MatcherAssert.assertThat;  
import static org.hamcrest.Matchers.*;                 // import Hamcrest Matchers after Mockito
 
...
    @Test
    public void getStepDetails_givenStep_andOneStepRouter_thenStepDetailsReturned() {
        // given
        String step = "Step1";
        List<StepLogDto> stepLogs = buildStepLogs(step); // internal test method to build a test Step Log data structure
        doReturn(stepLogs).when(jdbcTemplate)
            .query(eq(QUERY_STEP_LOG_BY_STEP), ArgumentMatchers.<StepLogRowMapper>any(), any()); // any() for varargs matcher not good
 
        // when
        StepDetails stepDetails = stepService.getStepDetails(step);
 
        // then
        assertThat(stepDetails.getName(), is(step));
        assertThat(stepDetails.getSteps(), hasSize(1));
        assertThat(stepDetails.getSteps().get(0).getOperation(), is("OP1"));
    }
```

Note the really odd syntax for the second argument to `query()`:
```java
        ArgumentMatchers.<StepLogRowMapper>any()
```
This is how you match a generic argument with Mockito. If you had just used `any()` you'd get a compilation error for an ambiguous reference to `query()` because it is so overloaded.

A better example for mocking/verifying `JdbcTemplate.query()` would be to use an `ArgumentCaptor` to verify the query parameters `vararg`:

---
*Good Solution*
---

```java
...
import static org.mockito.ArgumentMatchers.*;          // import Mockito ArgumentMatchers before Hamcrest matchers
import static org.mockito.Mockito.doReturn;
import static org.hamcrest.MatcherAssert.assertThat;  
import static org.hamcrest.Matchers.*;                 // import Hamcrest Matchers after Mockito
 
...     
    @Test
    public void getStepDetails_givenStep_andOneStepRouter_thenStepDetailsReturned() {
        // given
        String step = "Step1";
        List<StepLogDto> stepLogs = buildStepLogs(step); // internal test method to build a test Step Log data structure
        ArgumentCaptor<Object[]> queryParams = ArgumentCaptor.forClass(Object[].class);
        doReturn(stepLogs).when(jdbcTemplate)
            .query(eq(QUERY_STEP_LOG_BY_STEP), ArgumentMatchers.<StepLogRowMapper>any(), queryParams.capture()); // use ArgumentCaptor for final varargs
 
        // when
        StepDetails stepDetails = stepService.getStepDetails(step);
 
        // then
        assertThat(queryParams.getAllValues().size(), is(1));
        assertThat(queryParams.getAllValues().get(0), is(step));  // verify varargs sent to JdbcTemplate.query()
        assertThat(stepDetails.getName(), is(step));
        assertThat(stepDetails.getSteps(), hasSize(1));
        assertThat(stepDetails.getSteps().get(0).getOperation(), is("OP1"));
    }
```
There is one minor caveat with this solution. It won't work well if you want to mock multiple calls to `JdbcTemplate.query()` and verify the varargs to all the calls. This is because `ArgumentCaptor.getAllValues()` can't differentiate which arguments go with which call. For example, if your first call to `query()` uses two `varargs` and the second call uses one, then `getAllValues().size()` is three. Instead, if your first call uses one `vararg` and the second call uses two, you again get three results from `getAllValues()`. It's a minor point, but worth remembering.
