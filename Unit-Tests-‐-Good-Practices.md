# Motivation

This page is intended to be a list of good[^1] practices when writing Java unit tests. One of the prime motivations of these practices is readability of unit tests. As Uncle Bob states, "the ratio of time spent reading (code) versus writing is well over 10 to 1." Therefore, putting effort into making your tests readable will save developers time later on.

# Test Method Structure

BDD-style structure and comments can help readers quickly understand what the test is doing without needing to read every line of code. BDD uses the "given-when-then" structure of tests. While a simple test can get by with simple comments:

```java
@Test
public void replaceParameter_givenMaterialNameReplaceableParameter_thenMaterialNameInResult() {  
    // given                                                                                     // OK
    Context context = new Context("material", buildMaterial("MAT1", "A"));
    String prefix = "123-{MATERIAL_NAME}-";
 
    // when                                                                                      // OK
    String result = service.replaceParameters(prefix, context);
 
    // then                                                                                      // OK
    assertThat(result, is("123-MAT1-"));
}
```

## Good Practice

As tests get more complex with many lines of setup and assertions, it's very helpful to add information to the given-when-then comments:

```java
@Test
public void execute_givenPrefixSuffixHasUnrecognizedParams_thenTheyRemainAsIs() throws LiquibaseException, SQLException {  
    // given - when PREFIX/SUFFIX has unrecognized replaceable parameters (and a couple good ones)                          // GOOD PRACTICE !
    initializeDatabase("jdbc:h2:mem:test1", TEST_2005_CHANGELOG, T_2005);
    ... many lines snipped ...
 
    // when - migration run                                                                                                 // GOOD PRACTICE !
    Liquibase liquibase = new Liquibase(MASTER_CHANGELOG, new ClassLoaderResourceAccessor(), database);
    liquibase.update(T_2011, new Contexts(), new LabelExpression());
 
    // then - they are "converted" by replacing %% with {}                                                                  // GOOD PRACTICE !
    ... several lines snipped ...
    assertThat(rec.get("PREFIX"), is("{UNKNOWN}-{FOO_BO.(2)}-{DATE[xyz]}-{PLANT}-"));
    assertThat(rec.get("SUFFIX"), is("-{MATERIAL_NAME}-{X}"));
}
```

# Test Method Naming Convention

Readability of tests is very important to help others understand the how the productive code works. Readability starts with a good method name. Generally we put the name of the method-under-test first in the method name:

```java
@Test
public void getTenantDatabaseConnection {  // OK IF WE HAVE ONLY 1 TEST METHOD
    ...
}
```

This allows them to be easily grouped together to see all the ways this particular method is being tested. But if you are testing the same method many different ways, what do you do? Don't do this:

```java
@Test
public void getTenantDatabaseConnection() {  // OK...
    ...
}
@Test
public void getTenantDatabaseConnection2() {  // TERRIBLE PRACTICE !
    ...
}
```

## Good Practice

To get around this problem and enhance the readability of tests, use a BDD-style naming convention. Recall BDD tests are structured in the "given-when-then" fashion, where "given" is the test setup, "when" is calling the method-under-test, and "then" are the assertions of functional correctness. This can be summarized by the name of the test. It's also nice to keep the method-under-test first so that the tests are grouped in the IDE's structured view of the class. The test name would follow "`<when>_given<Conditions>_then<Results>`". For example:

```java
@Test
public void getTenantDatabaseConnection_givenTenantIsValid_thenDatabaseConnectionReturned() {  // GOOD PRACTICE !
    ...
}
@Test
public void getTenantDatabaseConnection_givenTenantIsNotValid_thenExceptionThrown() {  // GOOD PRACTICE !
    ...
}
```

# Use Hamcrest to Improve Readability

The [Hamcrest](http://hamcrest.org/JavaHamcrest/) library makes tests easier to read.

## Avoid assertEquals()

Example:

```java
assertEquals(result.getValue(), testValue);  // which is the result and which is the expected value? Are you sure?
```

Instead use:
```java
assertThat(result.getValue(), is(testValue)); // easy to read and unambiguous
```

Of course there is much, much more to Hamcrest than `assertThat()`.


[^1]: Agile Software Engineering tries to avoid the term "best practice" because practices change - sometimes rapidly. Therefore a practice can never be assumed to be "best" - only "good".