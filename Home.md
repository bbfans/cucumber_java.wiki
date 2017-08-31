Welcome to the cucumber_java wiki!


How to use the project

1. Git pull the project to local folder
2. Import it to Intellij IDEA as Maven project
3. Navigate to Feature/Sample.feature file
4. Right click and select : Run Feature : sample
5. The result will be displayed on the console: 

Testing started at 10:48 AM ...

4 Scenarios (4 passed)
12 Steps (12 passed)
0m0.133s

Process finished with exit code 0


6. Open Maven projects Windows, double click Test on Lifecycle sub-folder
Result:

-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running TestRunner
Feature: Belly
  This is description

  @Regression
  Scenario Outline: a few cukes            # sample.feature:20
    Given I have <cukes> cukes in my belly
    When I wait <hour> hour
    Then My belly should be:<sound>

    Examples: 

  @Regression
  Scenario Outline: a few cukes       # sample.feature:27
    Given I have 32 cukes in my belly # Test_Steps.i_have_cukes_in_my_belly(int)
    When I wait 2 hour                # Test_Steps.i_wait_hour(int)
    Then My belly should be:silent    # Test_Steps.myBellyShouldBeSound(String)

  @Regression
  Scenario Outline: a few cukes       # sample.feature:28
    Given I have 45 cukes in my belly # Test_Steps.i_have_cukes_in_my_belly(int)
    When I wait 4 hour                # Test_Steps.i_wait_hour(int)
    Then My belly should be:growl     # Test_Steps.myBellyShouldBeSound(String)

2 Scenarios (2 passed)
6 Steps (6 passed)
0m0.104s

Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.555 sec
