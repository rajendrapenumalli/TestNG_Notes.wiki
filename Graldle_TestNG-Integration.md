### Graldle TestNG Integration

#### 1. Gradle Command To Run
* gradle clean build
* gradle clean test

#### 2. build.gradle file


#### 3. TestNg Annotations
###### Priority
* @Test(priority=0)

###### Grouping
* @Test(groups=”SanityTestSuite”)
* @Test(groups = { "SanitySuite", "SystemTestSuite" })

###### Priority & Grouping
* @Test(priority=2, groups={"Smoke"})