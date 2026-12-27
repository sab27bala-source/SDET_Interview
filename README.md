# SDET / QA Automation Interview Question Bank

![Blue and white banner for the SDET interview question bank](./readme-banner.svg)

<div align="center">

**Cumulative Interview Bank: 572 Questions**

</div>

| Guide section | Questions | Coverage |
|---|---:|---|
| Original five-company bank | 122 | TCS, L&T, CGI, Adobe, Publicis Sapient |
| Additional PDF company sets | 450 | 21 company and interview sets |
| Experience-based answers | 5 | Separate canonical answers |

**Note:** The 572-question figure includes the original 122 questions and the 450 additional PDF entries. The five experience-based answers are separate and are not included in the question totals.

**Reading format:** Each question is followed by an **Answer** that provides the interview-ready explanation, with normal and built-in approaches, code examples, framework context, or implementation details where relevant.

| Company | Java | Selenium | Automation & Framework | API Testing | Others | Total |
|---|---:|---:|---:|---:|---:|---:|
| TCS | 10 | 7 | 5 | 2 | 2 | 26 |
| L&T | 2 | 4 | 12 | 2 | 3 | 23 |
| CGI | 1 | 19 | 6 | 0 | 4 | 30 |
| Adobe | 5 | 4 | 5 | 0 | 5 | 19 |
| Publicis Sapient | 9 | 1 | 10 | 0 | 4 | 24 |
| LTIMindtree | 1 | 7 | 6 | 2 | 7 | 23 |
| CGI - Playwright | 2 | 17 | 0 | 3 | 1 | 23 |
| CGI - QA Automation | 1 | 13 | 3 | 0 | 13 | 30 |
| Publicis Sapient - SDET | 7 | 6 | 9 | 0 | 2 | 24 |
| Publicis Sapient - Test Automation | 5 | 4 | 0 | 4 | 7 | 20 |
| Capgemini | 4 | 15 | 5 | 8 | 4 | 36 |
| HCLTech | 1 | 15 | 3 | 7 | 5 | 31 |
| Deloitte | 0 | 1 | 0 | 0 | 13 | 14 |
| Mphasis | 2 | 3 | 1 | 4 | 12 | 22 |
| EPAM | 0 | 0 | 0 | 18 | 0 | 18 |
| Accenture | 0 | 15 | 2 | 0 | 5 | 22 |
| Barclays | 1 | 11 | 3 | 1 | 8 | 24 |
| Honeywell Technologies | 0 | 5 | 1 | 13 | 9 | 28 |
| Infosys | 0 | 10 | 0 | 1 | 2 | 13 |
| L&T Technology Services | 0 | 5 | 1 | 6 | 6 | 18 |
| Virtusa | 0 | 6 | 3 | 3 | 7 | 19 |
| ITC Infotech | 1 | 10 | 2 | 4 | 2 | 19 |
| Sutherland | 1 | 6 | 3 | 3 | 6 | 19 |
| Happiest Minds | 1 | 4 | 4 | 3 | 3 | 15 |
| Coforge | 0 | 4 | 1 | 3 | 4 | 12 |
| Mallow Technologies | 2 | 6 | 3 | 4 | 5 | 20 |
| **Five-company total** | **27** | **35** | **38** | **4** | **18** | **122** |
| **Additional-company total** | **29** | **163** | **50** | **87** | **121** | **450** |
| **Combined total** | **56** | **198** | **88** | **91** | **139** | **572** |

## Quick Navigation

| Section | Jump to |
|---|---|
| Experience-based answers | [Introduction](#experience-introduction), [Project framework](#experience-framework), [Roles and responsibilities](#experience-responsibilities), [POM](#experience-pom), [PageFactory](#experience-pagefactory) |
| TCS (26) | [Company](#tcs), [Java](#tcs-java), [Selenium](#tcs-selenium), [Framework](#tcs-framework), [API testing](#tcs-api), [Others](#tcs-others) |
| L&T (23) | [Company](#lt), [Java](#lt-java), [Selenium](#lt-selenium), [Framework](#lt-framework), [API testing](#lt-api), [Others](#lt-others) |
| CGI (30) | [Company](#cgi), [Java](#cgi-java), [Selenium](#cgi-selenium), [Framework](#cgi-framework), [Others](#cgi-others) |
| Adobe (19) | [Company](#adobe), [Java](#adobe-java), [Selenium](#adobe-selenium), [Framework](#adobe-framework), [Others](#adobe-others) |
| Publicis Sapient (24) | [Company](#publicis-sapient), [Java](#publicis-java), [Selenium](#publicis-selenium), [Framework](#publicis-framework), [Others](#publicis-others) |
| LTIMindtree (23) | [Company](#ltimindtree), [Java](#ltimindtree-java), [Selenium](#ltimindtree-selenium), [Framework](#ltimindtree-automation-and-framework), [API testing](#ltimindtree-api-testing), [Others](#ltimindtree-others) |
| CGI - Playwright (23) | [Company](#cgi-playwright), [Java](#cgi-playwright-java), [Selenium](#cgi-playwright-selenium), [API testing](#cgi-playwright-api-testing), [Others](#cgi-playwright-others) |
| CGI - QA Automation (30) | [Company](#cgi-qa-automation), [Java](#cgi-qa-automation-java), [Selenium](#cgi-qa-automation-selenium), [Framework](#cgi-qa-automation-automation-and-framework), [Others](#cgi-qa-automation-others) |
| Publicis Sapient - SDET (24) | [Company](#publicis-sapient-sdet), [Java](#publicis-sapient-sdet-java), [Selenium](#publicis-sapient-sdet-selenium), [Framework](#publicis-sapient-sdet-automation-and-framework), [Others](#publicis-sapient-sdet-others) |
| Publicis Sapient - Test Automation (20) | [Company](#publicis-sapient-test-automation), [Java](#publicis-sapient-test-automation-java), [Selenium](#publicis-sapient-test-automation-selenium), [API testing](#publicis-sapient-test-automation-api-testing), [Others](#publicis-sapient-test-automation-others) |
| Capgemini (36) | [Company](#capgemini), [Java](#capgemini-java), [Selenium](#capgemini-selenium), [Framework](#capgemini-automation-and-framework), [API testing](#capgemini-api-testing), [Others](#capgemini-others) |
| HCLTech (31) | [Company](#hcltech), [Java](#hcltech-java), [Selenium](#hcltech-selenium), [Framework](#hcltech-automation-and-framework), [API testing](#hcltech-api-testing), [Others](#hcltech-others) |
| Deloitte (14) | [Company](#deloitte), [Selenium](#deloitte-selenium), [Others](#deloitte-others) |
| Mphasis (22) | [Company](#mphasis), [Java](#mphasis-java), [Selenium](#mphasis-selenium), [Framework](#mphasis-automation-and-framework), [API testing](#mphasis-api-testing), [Others](#mphasis-others) |
| EPAM (18) | [Company](#epam), [API testing](#epam-api-testing) |
| Accenture (22) | [Company](#accenture), [Selenium](#accenture-selenium), [Framework](#accenture-automation-and-framework), [Others](#accenture-others) |
| Barclays (24) | [Company](#barclays), [Java](#barclays-java), [Selenium](#barclays-selenium), [Framework](#barclays-automation-and-framework), [API testing](#barclays-api-testing), [Others](#barclays-others) |
| Honeywell Technologies (28) | [Company](#honeywell-technologies), [Selenium](#honeywell-technologies-selenium), [Framework](#honeywell-technologies-automation-and-framework), [API testing](#honeywell-technologies-api-testing), [Others](#honeywell-technologies-others) |
| Infosys (13) | [Company](#infosys), [Selenium](#infosys-selenium), [API testing](#infosys-api-testing), [Others](#infosys-others) |
| L&T Technology Services (18) | [Company](#l-t-technology-services), [Selenium](#l-t-technology-services-selenium), [Framework](#l-t-technology-services-automation-and-framework), [API testing](#l-t-technology-services-api-testing), [Others](#l-t-technology-services-others) |
| Virtusa (19) | [Company](#virtusa), [Selenium](#virtusa-selenium), [Framework](#virtusa-automation-and-framework), [API testing](#virtusa-api-testing), [Others](#virtusa-others) |
| ITC Infotech (19) | [Company](#itc-infotech), [Java](#itc-infotech-java), [Selenium](#itc-infotech-selenium), [Framework](#itc-infotech-automation-and-framework), [API testing](#itc-infotech-api-testing), [Others](#itc-infotech-others) |
| Sutherland (19) | [Company](#sutherland), [Java](#sutherland-java), [Selenium](#sutherland-selenium), [Framework](#sutherland-automation-and-framework), [API testing](#sutherland-api-testing), [Others](#sutherland-others) |
| Happiest Minds (15) | [Company](#happiest-minds), [Java](#happiest-minds-java), [Selenium](#happiest-minds-selenium), [Framework](#happiest-minds-automation-and-framework), [API testing](#happiest-minds-api-testing), [Others](#happiest-minds-others) |
| Coforge (12) | [Company](#coforge), [Selenium](#coforge-selenium), [Framework](#coforge-automation-and-framework), [API testing](#coforge-api-testing), [Others](#coforge-others) |
| Mallow Technologies (20) | [Company](#mallow-technologies), [Java](#mallow-technologies-java), [Selenium](#mallow-technologies-selenium), [Framework](#mallow-technologies-automation-and-framework), [API testing](#mallow-technologies-api-testing), [Others](#mallow-technologies-others) |

## My Experience-Based Interview Answers

<a id="experience-introduction"></a>

### 1. Tell me about yourself.

**Answer:**

Good morning, and thank you for giving me this opportunity to introduce myself.

I'm a QA Automation Engineer at TCS with 3 years of experience in software testing, primarily in the Banking and Financial Services domain.

My software testing experience covers three areas: UI testing, API testing, and Batch testing with database validation.

I have experience in both manual and automation testing, including functional, regression, and end-to-end testing.

Coming to my automation skills, I have hands-on experience with Selenium WebDriver using Java for UI automation, REST Assured with Java for API automation, and SQL for database validation in batch testing.

For UI automation, we follow the Page Object Model (POM) design pattern and use TestNG as our testing framework.

I also have experience raising Pull Requests for peer review, using Jenkins for CI/CD pipeline execution, and Git/Bitbucket for version control.

Additionally, I have experience working in an Agile/Scrum environment and actively participating in Agile ceremonies, including daily stand-up meetings, sprint planning, sprint reviews or demos, and sprint retrospectives.

That's a brief introduction about me. Thank you.

<a id="experience-framework"></a>

### 2. Explain my project framework.

**Answer:**

In my current project, I work on automating the PF2 (Participant Fund System) application at DTCC.

We follow a Hybrid Automation Framework, which combines Data-Driven Testing and the Page Object Model (POM) design pattern.

Our framework is developed using Java 17, Maven for dependency management, and TestNG as the test execution framework.

Our framework supports three types of testing:

1. **UI Testing:** For UI automation, we use Selenium WebDriver with Java. We follow the Page Object Model (POM) design pattern and use PageFactory to initialize WebElements declared using the `@FindBy` annotation.
2. **API Testing:** For API automation, we use REST Assured with Java. We use POJO classes and DTOs to deserialize JSON responses into Java objects. We then compare the API response data against the corresponding database records.
3. **Batch Testing:** For batch testing, we use Java and SQL to validate batch job functionality and verify business calculations against database records.

**Execution:** We use Jenkins with Selenium Grid to execute our automation test suites in parallel.

**Reporting:** We generate Extent Reports for local execution. In the Jenkins pipeline, we generate both Extent Reports and Allure Reports. We also use SonarQube to maintain code quality.

**Code management:** We use Git and Bitbucket for version control. Whenever we make code changes, we raise Pull Requests for peer review. After the review and approval process, the changes are merged into the respective branch. We also follow team coding standards to maintain code quality.

That's the overall framework and execution process of our project.

<a id="experience-responsibilities"></a>

### 3. What are my roles and responsibilities?

**Answer:**

In my current role at TCS, I support the PF2 Participant Fund System at DTCC, handling both manual and automation testing.

For manual testing, I analyze requirements and user stories, prepare test scenarios and test cases, and review them with the client for coverage. Then I execute functional test cases and update results in ALM/AQM.

For automation, I build and maintain UI tests with Selenium WebDriver and Java, API tests with REST Assured, and batch validations using SQL/JDBC.

I manage code in Git/Bitbucket, raise pull requests for peer review, run suites in Jenkins—often with Selenium Grid—and also participate in regression and end-to-end testing.

I actively take part in Agile ceremonies like sprint planning, daily stand-ups, sprint reviews/demos, and retrospectives.

<a id="experience-pom"></a>

### 4. Explain POM with an example from the project.

**Answer:**

Page Object Model (POM) is a design pattern in Selenium where each web page in the application has a corresponding Java class that contains the locators and methods to interact with the elements of that page.

Coming to our project implementation:

1. We have a common `BasePage` class that contains reusable methods such as `click()`, `sendKeys()`, `getText()`, and `getAttribute()`. It also initializes common objects like `WebDriver`, `WebDriverWait`, and `Actions`.
2. Every page class extends `BasePage`. For example, `LoginPage`, `HomePage`, and `DebitCapMonitorPage`. All WebElements are declared as private using the `@FindBy` annotation, and `PageFactory.initElements(driver, this)` initializes them. We define reusable page-level methods to perform UI interactions.
3. Our test classes never interact with WebElements directly. They simply call the methods defined in the respective page classes.

**Benefits of POM:**

- **Maintainability:** If a locator changes, we update it only in the corresponding page class.
- **Reusability:** Common methods from BasePage can be reused across multiple page classes.
- **Readability:** Test classes remain clean and focus on test scenarios and business logic.

This is how we implement the Page Object Model in our automation framework.

<a id="experience-pagefactory"></a>

### 5. What is PageFactory in Selenium, and how do you use it?

**Answer:**

PageFactory is a class provided by Selenium that is used to initialize WebElements declared with the `@FindBy` annotation in a Page Object class.

Without PageFactory, we need to locate elements manually using `driver.findElement()`. PageFactory simplifies this process by initializing the WebElements automatically.

The key method is `PageFactory.initElements(driver, this)`. It scans the page class for fields annotated with `@FindBy` and initializes them with the corresponding WebElements.

**How we use it in our project:**

In our framework, we call `PageFactory.initElements(driver, this)` inside the `BasePage` constructor. So, whenever a page class extends `BasePage` and its constructor calls `super(driver)`, its WebElements are initialized automatically.

**Key benefits:**

1. **Cleaner code:** Avoids repeated manual element initialization.
2. **Centralized initialization:** We initialize WebElements in `BasePage`, so the page classes can reuse this mechanism.
3. **Maintainability:** Element locators are managed within their respective page classes.

<a id="tcs"></a>

## TCS - 26 Questions

<a id="tcs-java"></a>

### 1. Java - 10 Questions

#### 1. Explain OOP concepts (Inheritance, Abstraction, Polymorphism, etc.).

OOP stands for Object-Oriented Programming. It is a programming approach based on objects and classes. Java supports four main OOP concepts: Encapsulation, Inheritance, Polymorphism, and Abstraction.

**1. Encapsulation**

Encapsulation is the process of hiding internal data and exposing it through controlled access methods. In Java, we achieve it by declaring variables as `private` and providing public getter and setter methods to access or modify them.

**Project example:** In our Page Object Model, we declare WebElements as private, locate them using the `@FindBy` annotation, and expose the required functionality through public methods. This ensures that test classes interact with page objects without accessing WebElements directly.

**2. Inheritance**

Inheritance is the process by which a child class acquires the properties and methods of a parent class using the `extends` keyword.

Common types of inheritance are:

- **Single-level:** One child class inherits from one parent class.
- **Multilevel:** A child class inherits from another child class.
- **Hierarchical:** Multiple child classes inherit from the same parent class.

Java does not support multiple inheritance through classes, but it can be achieved using interfaces.

**Project example:** In our Selenium framework, we use inheritance in the Page Object Model. A `BasePage` class contains reusable methods such as `click()`, `sendKeys()`, and `getText()`. Individual page classes, such as `LoginPage` and `HomePage`, extend `BasePage` and reuse those methods.

**3. Polymorphism**

Polymorphism means one method name or reference can represent different behaviors depending on the context.

**Compile-time polymorphism - method overloading:** Method overloading occurs when a class contains multiple methods with the same name but different parameter lists. The compiler determines which method to execute based on the arguments.

**Project example:** In our `BaseTest` class, we have two `executeQuery()` methods. One executes a simple SELECT query without parameters, while the other accepts parameters to execute a parameterized SELECT query.

**Runtime polymorphism - method overriding:** Method overriding occurs when a child class provides its own implementation of a method inherited from its parent, using the same method signature. The JVM determines which implementation to execute at runtime based on the actual object.

**Java example:** If `BasePage` defines `getPageTitle()` and `LoginPage` overrides it with the same method signature, calling the method through a `BasePage` reference that holds a `LoginPage` object runs the `LoginPage` implementation at runtime.

In a typical POM, a page-specific action such as clicking the sign-on button is usually a separate method, such as `clickSignOn()`, that calls the shared `click()` helper. It is method overriding only if the child class actually provides a method with the same signature as the parent method.

**4. Abstraction**

Abstraction is the process of hiding implementation details and showing only the essential functionality to the user. In Java, it can be achieved using abstract classes and interfaces.

**Abstract class:**

- Declared using the `abstract` keyword.
- Can contain both abstract methods and concrete methods.
- An abstract method has no implementation in the abstract class; a concrete child class must implement it.
- Can have instance variables and constructors.
- Cannot be instantiated directly.

**Interface:**

- Defines a contract that implementing classes agree to follow.
- A class implements an interface using the `implements` keyword.
- A class must implement its abstract methods unless the class itself is abstract.
- Cannot have constructors or ordinary instance variables. It can contain constants and, in modern Java, default, static, and private methods.

**Java example:** The `WebDriver` interface defines methods like `get()`, `findElement()`, and `quit()`. Classes like `ChromeDriver` provide browser-specific implementations. We use a `WebDriver` reference without needing to know the internal details.

**Project example:** In our Selenium POM, `BasePage` exposes reusable methods like `click()` and `sendKeys()`. Test classes can call methods such as `loginPage.enterUsername("Sabari")` and `loginPage.clickSignOn()` without handling low-level WebDriver operations.

These four OOP concepts help us develop applications that are reusable, maintainable, flexible, and easier to manage. In our Selenium automation framework, we use them to improve code reusability, maintainability, and framework design.

#### 2. What is the difference between Abstract Class and Interface?

| Abstract Class | Interface |
|---|---|
| Declared using `abstract class` | Declared using `interface` |
| Supports abstract and concrete methods | Primarily defines abstract behavior; Java interfaces can also have default/static/private methods |
| Supports constructors | Does not support constructors |
| A class can extend only one abstract class | A class can implement multiple interfaces |
| Can have instance variables | Fields are public, static, and final by default |
| Suitable for classes with shared implementation and common state | Suitable for defining a contract or capability |

Use an abstract class for a common base implementation and an interface for loosely coupled contracts.

#### 3. Write Java code to reverse a String.

**Manual loop approach:**

```java
public static String reverseManually(String input) {
    StringBuilder result = new StringBuilder(input.length());
    for (int i = input.length() - 1; i >= 0; i--) {
        result.append(input.charAt(i));
    }
    return result.toString();
}

```

**Java built-in approach:**

```java
String reversed = new StringBuilder(input).reverse().toString();

```

#### 4. Perform array manipulation using Java.

**Manual approach:** Sort with nested loops, calculate the sum with a loop, and copy values into a larger array to append an item.

```java
int[] numbers = {5, 2, 8, 1, 9};

for (int i = 0; i < numbers.length - 1; i++) {
    for (int j = 0; j < numbers.length - 1 - i; j++) {
        if (numbers[j] > numbers[j + 1]) {
            int temp = numbers[j];
            numbers[j] = numbers[j + 1];
            numbers[j + 1] = temp;
        }
    }
}

int sum = 0;
for (int number : numbers) {
    sum += number;
}

int[] expanded = new int[numbers.length + 1];
for (int i = 0; i < numbers.length; i++) {
    expanded[i] = numbers[i];
}
expanded[expanded.length - 1] = 10;

```

**Java built-in approach:**

```java
import java.util.Arrays;

int[] numbers = {5, 2, 8, 1, 9};
Arrays.sort(numbers);
int sum = Arrays.stream(numbers).sum();
int[] expanded = Arrays.copyOf(numbers, numbers.length + 1);
expanded[expanded.length - 1] = 10;

```

Arrays have a fixed size, so adding an element requires creating a new array or using a collection such as `ArrayList`. The built-in sort is generally more efficient than the nested-loop example.

#### 5. Explain HashMap and HashSet.

- `HashMap<K, V>` stores key-value pairs. Keys must be unique, while values can be duplicated.
- `HashSet<E>` stores unique values and internally uses a `HashMap`.
- Both generally use hashing and do not guarantee insertion order.
- Use `HashMap` for lookup by key and `HashSet` for membership or duplicate removal.

```java
Map<String, Integer> users = new HashMap<>();
users.put("QA", 10);
users.put("Dev", 5);

Set<String> browsers = new HashSet<>();
browsers.add("Chrome");
browsers.add("Chrome");
System.out.println(browsers.size()); // 1

```

#### 6. What is the difference between Array and ArrayList?

| Array | ArrayList |
|---|---|
| Fixed size | Dynamic size |
| Supports primitive types and objects | Stores objects only |
| Syntax: `int[] data` | Syntax: `ArrayList<Integer> data` |
| Less memory overhead | Higher memory and object-wrapper overhead |

```java
int[] array = new int[3];
ArrayList<Integer> list = new ArrayList<>();
list.add(10);
list.remove(0);

```

#### 7. What is Collection in Java?

`Collection` is the root interface of Java's Collection Framework for groups of objects. Common subinterfaces include `List`, `Set`, and `Queue`.

- `ArrayList`: ordered, allows duplicates
- `LinkedList`: ordered, efficient insertion/removal
- `HashSet`: unique values, no guaranteed order
- `LinkedHashSet`: unique values with insertion order
- `PriorityQueue`: elements ordered by priority

The framework provides iteration, search, sorting, insertion, removal, and duplicate management.

#### 8. Why is String immutable in Java?

`String` is immutable because its value cannot be changed after creation. Operations such as concatenation return a new `String` object.

This provides string pool reuse, thread safety, safe use as hash keys, and protection from accidental modification.

#### 9. What is the difference between Collection and Collections?

- `Collection` is a Java interface that represents a group of objects.
- `Collections` is a final utility class containing static methods for collections.

```java
List<Integer> numbers = new ArrayList<>();
Collections.addAll(numbers, 3, 1, 2);
Collections.sort(numbers);
Collections.reverse(numbers);
Collections.shuffle(numbers);

```

#### 10. What is the difference between StringBuffer and StringBuilder?

| StringBuffer | StringBuilder |
|---|---|
| Synchronized/thread-safe | Not synchronized |
| Slower | Faster |
| Suitable for shared multi-threaded use | Suitable for single-threaded use |
| Available since earlier Java versions | Available since Java 5 |

Use `StringBuilder` for normal test automation code. Use `StringBuffer` only if the same mutable string is shared across threads.

<a id="tcs-selenium"></a>

### 2. Selenium - 7 Questions

#### 1. What is the difference between Implicit Wait and Explicit Wait?

| Implicit Wait | Explicit Wait |
|---|---|
| Global timeout applied to the WebDriver session | Applied to a specific element or condition |
| Polls during element lookup | Polls until a specified expected condition is met |
| Simple configuration | More flexible |

```java
driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));

WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(15));
WebElement loginButton = wait.until(
    ExpectedConditions.elementToBeClickable(By.id("login"))
);

```

Avoid mixing implicit and explicit waits when possible because it can cause unpredictable timeout behavior.

#### 2. Write XPath for a given web element.

```xpath
//button[@id='login']
//input[@name='username']
//a[text()='Sign Out']
//button[contains(text(),'Submit')]
//div[@class='menu']//a[normalize-space()='Dashboard']
(//input[@type='checkbox'])[1]
//label[text()='Remember me']/following-sibling::input

```

Prefer stable attributes such as `id` or `name`. Use relative XPath rather than full HTML-path XPath.

#### 3. What is the use of Actions class and Select class?

`Actions` handles mouse and keyboard interactions:

- Mouse hover
- Drag and drop
- Double-click
- Right-click
- Keyboard key press and key release

```java
Actions actions = new Actions(driver);
actions.moveToElement(menu).perform();
actions.keyDown(Keys.CONTROL).sendKeys("a").keyUp(Keys.CONTROL).perform();

```

`Select` handles standard HTML `<select>` dropdown elements:

```java
Select dropdown = new Select(driver.findElement(By.id("country")));
dropdown.selectByVisibleText("India");
dropdown.selectByValue("IN");
dropdown.selectByIndex(2);

```

#### 4. Explain five exceptions faced while working with Selenium.

1. **NoSuchElementException:** Locator did not find an element.
2. **TimeoutException:** An explicit wait or page operation exceeded its timeout.
3. **StaleElementReferenceException:** The element is no longer attached to the DOM.
4. **ElementClickInterceptedException:** Another element blocks the click.
5. **InvalidSelectorException:** The XPath or CSS selector syntax is invalid.

Other common exceptions include `ElementNotInteractableException`, `NoAlertPresentException`, and `SessionNotCreatedException`.

Use correct locators, dynamic waits, re-location after DOM refresh, and clear exception logs.

#### 5. What is the difference between `findElement()` and `findElements()`?

| `findElement()` | `findElements()` |
|---|---|
| Returns the first matching `WebElement` | Returns a list of matching elements |
| Throws `NoSuchElementException` if no match exists | Returns an empty list if no match exists |

```java
WebElement button = driver.findElement(By.id("submit"));
List<WebElement> links = driver.findElements(By.tagName("a"));
System.out.println("Link count: " + links.size());

```

#### 6. How do you handle alerts in Selenium?

```java
Alert alert = driver.switchTo().alert();
System.out.println(alert.getText());
alert.accept(); // OK
// alert.dismiss(); // Cancel
// alert.sendKeys("Test");
// alert.accept();

```

Wait for the alert before switching:

```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
Alert alert = wait.until(ExpectedConditions.alertIsPresent());
alert.accept();

```

#### 7. Write Selenium code to take a screenshot.

```java
import java.io.File;
import java.nio.file.Files;
import org.openqa.selenium.OutputType;
import org.openqa.selenium.TakesScreenshot;
import org.openqa.selenium.WebDriver;

public void takeScreenshot(WebDriver driver, String fileName) throws Exception {
    File source = ((TakesScreenshot) driver).getScreenshotAs(OutputType.FILE);
    File destination = new File("test-output/screenshots/" + fileName + ".png");
    destination.getParentFile().mkdirs();
    Files.copy(source.toPath(), destination.toPath(),
               java.nio.file.StandardCopyOption.REPLACE_EXISTING);
}

```

<a id="tcs-framework"></a>

### 3. Automation and Framework Related - 5 Questions

#### 1. Explain your roles and responsibilities.

Use the canonical [roles and responsibilities answer](#experience-responsibilities) in the experience-based section above.

#### 2. What is the priority in TestNG?

The `priority` attribute controls the execution order of test methods. Lower numeric values execute before higher values. The default priority is `0`.

```java
@Test(priority = 1)
public void loginTest() {
}

@Test(priority = 2)
public void dashboardTest() {
}

```

Priority should not be used to encode dependencies. Use `dependsOnMethods` or `dependsOnGroups`.

#### 3. What reports do you use in your framework?

In our project, local execution generates Extent Reports. CI/CD pipeline execution publishes both Extent Reports and Allure Reports. Maven/Surefire output and Jenkins build artifacts can also provide execution evidence.

A useful report should include:

- Overall pass/fail/skipped counts
- Test name, suite, class, and execution time
- Browser and environment details
- Error stack traces
- Screenshots for failed UI tests
- API request/response information where appropriate

In Jenkins or Azure DevOps, reports can be published and archived as build artifacts.

#### 4. Explain the framework you are currently working on.

Use the canonical [project framework answer](#experience-framework) in the experience-based section above.

#### 5. How do you manage test data in your framework?

Test data can be maintained separately using:

- Properties or environment configuration
- JSON, YAML, or CSV files
- Excel files
- TestNG `@DataProvider`
- Databases
- APIs
- Random/generated test data

```java
@DataProvider(name = "loginData")
public Object[][] loginData() {
    return new Object[][] {
        {"validUser", "ValidPassword"},
        {"invalidUser", "InvalidPassword"}
    };
}

@Test(dataProvider = "loginData")
public void loginTest(String username, String password) {
}

```

Sensitive values should come from environment variables or a secret manager. Test data should be isolated and cleaned up to avoid dependency and order issues.

<a id="tcs-api"></a>

### 4. API Testing - 2 Questions

#### 1. Explain API status codes (200, 201, 400, 401, etc.).

| Code | Meaning |
|---|---|
| 200 OK | Request succeeded |
| 201 Created | A new resource was created |
| 202 Accepted | Processing may be asynchronous |
| 204 No Content | Success without a response body |
| 400 Bad Request | Request data or syntax is invalid |
| 401 Unauthorized | Authentication is missing or invalid |
| 403 Forbidden | Authenticated user lacks permission |
| 404 Not Found | Resource or endpoint does not exist |
| 409 Conflict | Request conflicts with current state |
| 422 Unprocessable Entity | Request cannot be processed |
| 429 Too Many Requests | Rate limit exceeded |
| 500 Internal Server Error | Unexpected server-side failure |
| 502 Bad Gateway | Invalid response from an upstream server |
| 503 Service Unavailable | Server is temporarily unavailable |

API testing should validate status code, response headers, JSON structure, field values, data types, error messages, and side effects.

#### 2. What is the difference between PUT and PATCH requests?

| PUT | PATCH |
|---|---|
| Usually replaces or creates the complete resource | Applies a partial update |
| Omitted fields may be cleared or reset | Only supplied fields are changed |
| Usually idempotent | May or may not be idempotent |

PUT example:

```json
{
  "name": "Sabari",
  "email": "sabari@example.com",
  "role": "SDET"
}

```

PATCH example:

```json
{
  "role": "Senior SDET"
}

```

PATCH should update only `role`, while PUT sends the complete resource. Check the API contract because real implementation behavior can differ.

<a id="tcs-others"></a>

<a id="5-tcs-others"></a>

### 5. Others - 2 Questions

#### 1. What is the difference between Scenario and Scenario Outline in Cucumber BDD?

A `Scenario` defines one example of behavior with fixed values. A `Scenario Outline` defines a reusable scenario template and supplies multiple sets of values through `Examples` rows.

```gherkin
Scenario: Login with one valid account
  Given a valid user exists

Scenario Outline: Login with multiple accounts
  Given user "<username>" is available
  When the user logs in
  Examples:
    | username |
    | validUser |
    | adminUser |

```

Use a Scenario for one specific case and a Scenario Outline for data-driven variations of the same behavior.

#### 2. What are Tags in Cucumber?

Tags are labels added to features or scenarios to organize, filter, and select test execution. Common tags include `@smoke`, `@regression`, `@api`, `@ui`, and environment-specific tags.

```gherkin
@smoke @login
Scenario: Successful login
  Given the login page is open
  When valid credentials are submitted
  Then the dashboard is displayed

```

Run tags from Maven or a runner, for example `-Dcucumber.filter.tags="@smoke and not @wip"`.

<a id="lt"></a>

## L&T - 23 Questions

<a id="lt-java"></a>

<a id="l-t-java"></a>

### 1. Java - 2 Questions

#### 1. Remove all vowels from a string, for example, `automation` -> `tmtn`.

**Definition:** Filter characters by checking whether each character belongs to `a, e, i, o, u`.

**Manual approach:**

```java
public static String removeVowelsManually(String value) {
    StringBuilder result = new StringBuilder();
    for (char character : value.toCharArray()) {
        if ("aeiouAEIOU".indexOf(character) == -1) {
            result.append(character);
        }
    }
    return result.toString();
}

```

**Java built-in approach:**

```java
public static String removeVowels(String value) {
    return value.replaceAll("[aeiouAEIOU]", "");
}

```

Both approaches return `tmtn` for `automation`. The built-in approach uses a regular expression; the manual approach makes the character-by-character logic explicit.

#### 2. Find the maximum element in an array, for example, `[14, 82, 5, 63]` -> `82`.

**Definition:** Initialize the result with the first element, then compare every remaining element and keep the largest value.

**Manual approach:**

```java
public static int findMaximumManually(int[] values) {
    if (values == null || values.length == 0) {
        throw new IllegalArgumentException("values must not be null or empty");
    }

    int maximum = values[0];
    for (int value : values) {
        maximum = Math.max(maximum, value);
    }
    return maximum;
}

```

**Java built-in approach:**

```java
import java.util.Arrays;

public static int findMaximum(int[] values) {
    if (values == null || values.length == 0) {
        throw new IllegalArgumentException("values must not be null or empty");
    }
    return Arrays.stream(values).max().getAsInt();
}

```

<a id="lt-selenium"></a>

<a id="l-t-selenium"></a>

### 2. Selenium - 4 Questions

#### 1. How do you handle StaleElementReferenceException in Selenium?

**Definition:** This exception occurs when an element was located but became detached after a page or DOM refresh.

Use a short retry loop or the `ExpectedConditions.refreshed` condition, and re-locate the element on each attempt:

```java
WebElement button = wait.until(ExpectedConditions.refreshed(
    ExpectedConditions.elementToBeClickable(By.id("submit"))
));
button.click();

```

Fix the root cause with stable locators and explicit waits before adding retries.

#### 2. How do you interact with dynamic web tables in WebDriver?

**Definition:** Locate table rows and columns with XPath/CSS and map matching cell values to test data.

```java
List<WebElement> rows = driver.findElements(
    By.xpath("//table[@id='users']/tbody/tr")
);

for (WebElement row : rows) {
    String name = row.findElement(By.xpath("./td[1]")).getText();
    if (name.equals("Sabari")) {
        row.findElement(By.xpath("./td//button")).click();
    }
}

```

Use stable row identifiers, avoid full absolute XPath, and wait for table content.

#### 3. How do you switch across nested frames and back to the parent?

**Definition:** Selenium frame navigation is based on the current frame context.

```java
driver.switchTo().defaultContent();
driver.switchTo().frame("outerFrame");
driver.switchTo().frame("innerFrame");
// Interact with inner frame
driver.switchTo().parentFrame(); // Back to outer frame
driver.switchTo().defaultContent(); // Back to main document

```

Use `parentFrame()` for the nearest parent and `defaultContent()` for the main document.

#### 4. How do you handle multi-window tabs using `getWindowHandles()`?

**Definition:** `getWindowHandles()` returns the unique identifiers of all open browser windows/tabs.

```java
String originalWindow = driver.getWindowHandle();

for (String window : driver.getWindowHandles()) {
    if (!window.equals(originalWindow)) {
        driver.switchTo().window(window);
        break;
    }
}
// Perform work
driver.close();
driver.switchTo().window(originalWindow);

```

Wait for a new window before switching and close child windows when no longer needed.

<a id="lt-framework"></a>

<a id="l-t-automation-and-framework"></a>

### 3. Automation and Framework - 12 Questions

#### 1. Give a self-introduction and framework architecture overview.

Use the canonical [self-introduction](#experience-introduction) and [project framework answer](#experience-framework) in the experience-based section above. Together, they cover your background and framework architecture.

#### 2. Explain Page Object Model (POM) design patterns used.

Use the canonical [POM answer with the project example](#experience-pom) in the experience-based section above.

#### 3. Compare Playwright auto-waiting with Selenium explicit waits.

**Definition:** Playwright automatically waits for actionable conditions during many operations. Selenium uses explicit or implicit waits that must be defined in code.

Both aim to synchronize tests with dynamic applications. Playwright actionability checks are built in; Selenium uses `WebDriverWait` plus `ExpectedConditions` or custom conditions for precise control.

#### 4. How do you execute DB queries via JDBC and verify row counts?

**Definition:** JDBC establishes a database connection, executes SQL, and reads the returned result set.

```java
Connection connection = DriverManager.getConnection(url, username, password);
Statement statement = connection.createStatement();
ResultSet result = statement.executeQuery(
    "SELECT COUNT(*) AS total FROM users WHERE status='ACTIVE'"
);
result.next();
int count = result.getInt("total");

```

Close the connection, statement, and result set in `finally` or using try-with-resources.

#### 5. What is your strategy for flaky tests failing intermittently in pipeline?

**Definition:** Flaky tests are not consistently reproducible and may pass locally but fail in automation runs.

Investigate reruns, logs, screenshots, network timing, shared test data, stale elements, race conditions, environment stability, and parallel-resource conflicts. Use stable locators and explicit synchronization, isolate data, add observability, and fix or quarantine tests rather than repeatedly retrying without diagnosis.

#### 6. How do you configure TestNG `IRetryAnalyzer` for automatic retries?

**Definition:** `IRetryAnalyzer` decides whether a failed test should run again.

```java
public class RetryAnalyzer implements IRetryAnalyzer {
    private int count = 0;
    private final int maxRetryCount = 2;

    public boolean retry(ITestResult result) {
        if (count < maxRetryCount) {
            count++;
            return true;
        }
        return false;
    }
}

```

Attach it using `@Test(retryAnalyzer = RetryAnalyzer.class)` or a TestNG listener. Retries should be limited and used only to stabilize known transient failures.

#### 7. Explain the E2E execution lifecycle when a Jenkins build is triggered.

**Definition:** Jenkins triggers build preparation, test execution, reporting, notifications, and artifact cleanup.

A typical flow includes SCM checkout, dependency installation/build, environment setup, test suite selection, Selenium/API execution, report and screenshot publication, result evaluation, notifications, and artifact archival.

#### 8. How do you ensure `ThreadLocal` safety during parallel test runs?

**Definition:** `ThreadLocal` isolates mutable values such as WebDriver and test data for each test execution thread.

Create and remove objects per thread:

```java
private static final ThreadLocal<WebDriver> driver = new ThreadLocal<>();

public static void setDriver(WebDriver value) {
    driver.set(value);
}

public static void quitDriver() {
    driver.get().quit();
    driver.remove();
}

```

Always call `remove()` after quitting to prevent memory leaks and cross-test contamination.

#### 9. How do you capture screenshots on test failure using TestNG listeners?

**Definition:** A TestNG listener can run framework actions after a test result is available.

Implement `ITestListener.onTestFailure(ITestResult result)`, obtain the WebDriver, call `TakesScreenshot`, save the image, and attach it to Allure or Extent Reports.

#### 10. What test data isolation strategies do you use for QA vs Staging environments?

**Definition:** Test data isolation ensures tests do not depend on or modify shared records unexpectedly.

Use environment-specific configuration, separate credentials/databases, unique generated IDs, resource factories, cleanup hooks, mocks for unavailable dependencies, and namespaces or tenant identifiers.

#### 11. How do you debug scripts that pass locally but fail on CI?

**Definition:** Compare the local and CI environments, execution timing, and artifacts.

Review browser versions, OS differences, timezone/locales, viewport size, network access, proxies, secrets, screen resources, timeouts, logs, screenshots, videos, and application deployment state. Run the CI image/container locally or reproduce CI browser and parallel settings.

#### 12. How do you clean up test DB records after script execution?

**Definition:** Test cleanup removes or restores records created or modified by automated tests.

Use test transactions where supported, unique records, teardown methods, SQL cleanup scripts, API delete calls, database snapshots, or test data factories. Verify cleanup and avoid deleting shared or production data.

<a id="lt-api"></a>

<a id="l-t-api-testing"></a>

### 4. API Testing - 2 Questions

#### 1. How do you extract JWT auth tokens from response headers?

**Definition:** Read the header value from the HTTP response and use it in authenticated requests.

```java
Response response = RestAssured.get("/auth");
String token = response.getHeader("Authorization");
// Remove "Bearer " if the header stores the scheme and token

```

Never log or commit the actual token. Use it in the `Authorization: Bearer <token>` header.

#### 2. How do you mock 404 API responses in Playwright route handlers?

**Definition:** Route handlers intercept matching requests and provide a controlled response.

```javascript
await page.route('**/api/users/999', route =>
  route.fulfill({
    status: 404,
    contentType: 'application/json',
    body: JSON.stringify({ message: 'User not found' })
  })
);

```

Verify the user-facing error and that no unintended real API request is sent.

<a id="lt-others"></a>

<a id="l-t-others"></a>

### 5. Others - 3 Questions

#### 1. Write a SQL query to count employees grouped by department.

```sql
SELECT department_id, COUNT(*) AS employee_count
FROM employees
GROUP BY department_id;

```

Add `HAVING COUNT(*) > 1` to return only departments with more than one employee.

#### 2. How do you handle requirement changes mid-sprint effectively?

**Definition:** Changes should be assessed for scope, priority, impact, ownership, and test coverage.

Discuss the change with the Product Owner and team, update acceptance criteria, estimate impact, re-plan test coverage, communicate risks/dependencies, and update regression automation without silently dropping existing commitments.

#### 3. How do you resolve Git rebase conflicts during active sprint merges?

**Definition:** A rebase conflict occurs when Git cannot automatically combine overlapping changes.

Review both conflict sections, edit the file to preserve intended behavior, run `git add`, continue with `git rebase --continue`, and stop with `git rebase --abort` if the rebase cannot safely proceed. Re-run tests after resolving conflicts.

<a id="cgi"></a>

## CGI - 30 Questions

<a id="cgi-java"></a>

### 1. Java - 1 Question

#### 1. Which open-source tools allow us to read and write MS Excel files using Java?

Common libraries include Apache POI and JExcelAPI. Apache POI is widely used for `.xls` and `.xlsx` files.

Example:

```java
Workbook workbook = new XSSFWorkbook();
Sheet sheet = workbook.createSheet("TestData");
Row row = sheet.createRow(0);
row.createCell(0).setCellValue("UserName");

```

Close the workbook and file stream after use.

<a id="cgi-selenium"></a>

### 2. Selenium - 19 Questions

#### 1. Among all locators, which locator is fastest?

Locator speed depends on the browser and DOM, but `id` is commonly the fastest and most reliable when it is unique. `name`, CSS, XPath, and link text are alternatives when stable IDs are unavailable.

#### 2. If a method fails to find the element, which of the two methods throws an exception?

`findElement()` throws `NoSuchElementException` if no match is found. `findElements()` returns an empty list.

#### 3. What is Selenium?

Selenium is an open-source suite for browser automation. Selenium WebDriver allows test scripts to interact with browsers using browser-specific drivers.

#### 4. Which method allows you to change control from one window to another?

Use `driver.switchTo().window(windowHandle)`. The window handle identifies the target window or tab.

#### 5. How many types of XPath are there in Selenium?

Selenium uses two common XPath forms:

- Absolute XPath, starting from `/html`.
- Relative XPath, starting from `//`.

Relative XPath is preferred because it is less affected by DOM structure changes.

#### 6. In Selenium 4, which method allows you to take a screenshot of a specific web element?

Use `getScreenshotAs(OutputType.FILE)` or `getScreenshotAs(OutputType.BYTES)` on the specific `WebElement`.

```java
File image = element.getScreenshotAs(OutputType.FILE);

```

#### 7. When you only want to access a single element, which method will you use?

Use `findElement(By.locator)`.

#### 8. Which class is used for drop-downs in Selenium?

Use the `Select` class for standard HTML `<select>` elements.

#### 9. Which component of Selenium is most important?

Selenium WebDriver is generally the central component used to automate browsers.

#### 10. How many locators does Selenium have?

Selenium commonly supports eight locator strategies:

`id`, `name`, `className`, `tagName`, `linkText`, `partialLinkText`, `cssSelector`, and `xpath`.

#### 11. Which exception is shown when element loading is delayed?

An element lookup may throw `NoSuchElementException`; an explicit wait may end with `TimeoutException`.

#### 12. Write the correct syntax for an absolute XPath.

```xpath
/html/body/div/form/input[@id='username']

```

Absolute XPath is fragile and should generally be avoided in automation.

#### 13. Which XPath searches dissimilar nodes from the current node in an XML document?

Use the `following` axis to select nodes that appear after the current node in document order, excluding descendants:

```xpath
following::tagName

```

Use `following-sibling::tagName` when you want only later siblings under the same parent. The `//` abbreviation selects descendants; it is not the `following` axis.

#### 14. Which browsers support Selenium?

Selenium WebDriver supports major modern browsers such as Chrome, Firefox, Chromium-based Microsoft Edge, and Safari through their respective drivers. Internet Explorer is legacy and is supported only through older, limited driver setups; legacy Edge is discontinued.

#### 15. Which wait command waits for a certain time before throwing an exception?

An explicit wait, such as `WebDriverWait` or `FluentWait`, waits for a specified condition up to its timeout and throws `TimeoutException` if the condition is not met. An implicit wait applies only to element lookups; if no element is found before its timeout, the lookup throws `NoSuchElementException`.

#### 16. Which XPath starts with a double forward slash?

Relative XPath starts with `//`.

#### 17. Which XPath starts with a single forward slash?

Absolute XPath starts with `/`.

#### 18. How many types of wait commands does Selenium WebDriver provide?

Selenium mainly provides implicit waits, explicit waits, and fluent waits.

#### 19. Which wait takes timeout and polling frequency as parameters?

`FluentWait` takes timeout and polling interval settings, along with ignored exceptions and a custom polling condition.

```java
FluentWait<WebDriver> wait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(20))
    .pollingEvery(Duration.ofMillis(500));

```

<a id="cgi-framework"></a>

<a id="cgi-automation-and-framework"></a>

### 3. Automation and Framework - 6 Questions

#### 1. Give a self-introduction.

Use the canonical [self-introduction answer](#experience-introduction) in the experience-based section above.

#### 2. Explain your project.

Use the canonical [project framework answer](#experience-framework) in the experience-based section above.

#### 3. How do you execute multiple test cases at a time in TestNG?

Use suites, XML suite configuration, parallel attributes, classes, groups, or Maven Surefire/Failsafe. Example:

```xml
<suite name="Regression" parallel="methods" thread-count="5">
  <test name="AutomatedTests">
    <classes>
      <class name="tests.LoginTest"/>
    </classes>
  </test>
</suite>

```

#### 4. Which annotations are executed first?

For a simple suite, common setup order is:

1. `@BeforeSuite`
2. `@BeforeTest`
3. `@BeforeClass`
4. `@BeforeMethod`
5. `@Test`

`@BeforeGroups` runs before the first test method in the specified group, and `@AfterGroups` runs after the last matching method; their position depends on when those group methods execute. Corresponding `@After...` methods run during teardown, generally in reverse order.

#### 5. Which methods are present in POM to locate a `WebElement`?

POM page classes commonly use `By` locators and methods that find or interact with elements. Example:

```java
private By username = By.id("username");

public void enterUsername(String value) {
    driver.findElement(username).sendKeys(value);
}

```

POM methods are page interactions, while Selenium provides the element lookup mechanism.

#### 6. Which tool will you use to manage and organize JARs and libraries in automation?

Use Maven or Gradle. Maven manages dependencies through `pom.xml`, downloads JARs, and runs build/test lifecycle commands.

<a id="cgi-others"></a>

### 5. Others - 4 Questions

#### 1. Which language is used in Gherkin?

Gherkin syntax is plain, structured, natural-language text with keywords. It is not a programming language and is available in multiple spoken-language configurations.

#### 2. Which keywords are used in Gherkin?

Common keywords include `Feature`, `Scenario`, `Scenario Outline`, `Given`, `When`, `Then`, `And`, `But`, `Background`, `Examples`, and tags.

#### 3. What is UI testing?

UI testing validates what users see and interact with, including layout, navigation, controls, responsiveness, content, accessibility, and browser behavior.

#### 4. What do you mean by open source software?

Open source software provides source code that is available for use or modification under a license. Users should follow the applicable license terms.

<a id="adobe"></a>

## Adobe - 19 Questions

<a id="adobe-java"></a>

### 1. Java - 5 Questions

#### 1. Explain functional interfaces and multithreading basics.

A functional interface has exactly one abstract method and can be used with lambdas. Common examples are `Runnable`, `Callable`, `Predicate`, and `Function`.

Multithreading allows tasks to execute concurrently. Java implementations can extend `Thread`, implement `Runnable` or `Callable`, or use an `ExecutorService`.

#### 2. Write Java code to print all permutations of a given string.

**Manual backtracking approach:**

```java
public static void permute(String value, int index) {
    if (index == value.length()) {
        System.out.println(value);
        return;
    }

    char[] chars = value.toCharArray();
    for (int i = index; i < chars.length; i++) {
        swap(chars, index, i);
        permute(new String(chars), index + 1);
        swap(chars, index, i);
    }
}

private static void swap(char[] chars, int left, int right) {
    char temp = chars[left];
    chars[left] = chars[right];
    chars[right] = temp;
}

```

This recursive implementation prints duplicate permutations if the input contains repeated characters. Collect the results in a `Set<String>` when unique output is required. Java has no direct built-in API for generating string permutations.

#### 3. Find the Kth largest and Kth smallest element in an array.

**Manual approach:** Repeatedly scan for the next largest value, marking each selected index so duplicate values are counted as separate array elements. This takes `O(n * k)` time and `O(n)` extra space.

```java
public static int kthLargestManually(int[] values, int k) {
    if (values == null || k < 1 || k > values.length) {
        throw new IllegalArgumentException("k must be between 1 and the array length");
    }

    boolean[] selected = new boolean[values.length];
    int result = 0;
    for (int rank = 0; rank < k; rank++) {
        int bestIndex = -1;
        for (int i = 0; i < values.length; i++) {
            if (!selected[i] && (bestIndex == -1 || values[i] > values[bestIndex])) {
                bestIndex = i;
            }
        }
        selected[bestIndex] = true;
        result = values[bestIndex];
    }
    return result;
}

```

For the Kth smallest value, change the comparison from `>` to `<`.

**Java built-in approach:** Sort a copy with `Arrays.sort()` and use the corresponding index. This takes `O(n log n)` time and `O(n)` extra space.

```java
import java.util.Arrays;

public static int[] kthValues(int[] values, int k) {
    if (values == null || k < 1 || k > values.length) {
        throw new IllegalArgumentException("k must be between 1 and the array length");
    }

    int[] sorted = values.clone();
    Arrays.sort(sorted);
    return new int[] {sorted[k - 1], sorted[sorted.length - k]};
    // Result order: Kth smallest, Kth largest.
}

```

For better performance when `k` is small, use a heap in `O(n log k)` time; Quickselect has average `O(n)` selection time.

#### 4. Sort an array of 0, 1, 2 in O(n) time.

**Manual O(n) approach:** Use the Dutch National Flag algorithm with low, middle, and high pointers.

This assumes the input contains only `0`, `1`, and `2`.

```java
public static void sort012(int[] values) {
    int low = 0, middle = 0, high = values.length - 1;
    while (middle <= high) {
        if (values[middle] == 0) {
            swap(values, low++, middle++);
        } else if (values[middle] == 1) {
            middle++;
        } else {
            swap(values, middle, high--);
        }
    }
}

private static void swap(int[] values, int left, int right) {
    int temp = values[left];
    values[left] = values[right];
    values[right] = temp;
}

```

**Java built-in alternative:**

```java
import java.util.Arrays;

Arrays.sort(values);

```

`Arrays.sort()` is concise but takes `O(n log n)`, so it does not meet the question's required `O(n)` time. Use the manual three-pointer approach when the complexity requirement is strict.

#### 5. Explain palindromic substrings (LeetCode-style question).

**Definition:** Find or count substrings that read the same forward and backward.

**Manual optimized approach:** Expand around each character and each pair of adjacent characters. This counts all palindromic substrings in `O(n^2)` time and `O(1)` extra space.

```java
public static int countPalindromicSubstrings(String value) {
    int count = 0;
    for (int center = 0; center < 2 * value.length() - 1; center++) {
        int left = center / 2;
        int right = left + center % 2;
        while (left >= 0 && right < value.length()
                && value.charAt(left) == value.charAt(right)) {
            count++;
            left--;
            right++;
        }
    }
    return count;
}

```

**Java built-in alternative:** Java has no direct API that returns all palindromic substrings. A simple, slower alternative is to enumerate substrings and compare each with its reversed value using `StringBuilder.reverse()`. This takes `O(n^3)` time.

```java
public static int countPalindromicSubstringsBuiltIn(String value) {
    int count = 0;
    for (int start = 0; start < value.length(); start++) {
        for (int end = start + 1; end <= value.length(); end++) {
            String candidate = value.substring(start, end);
            String reversed = new StringBuilder(candidate).reverse().toString();
            if (candidate.equals(reversed)) {
                count++;
            }
        }
    }
    return count;
}

```

<a id="adobe-selenium"></a>

### 2. Selenium - 4 Questions

#### 1. How do you run Selenium scripts on an already opened browser?

Selenium normally starts a browser through WebDriver. Reattaching to an existing browser is not a standard cross-browser workflow; Chrome can use remote debugging and a separate `ChromeDriver` session, but this setup is browser-dependent and not usually preferred for CI.

#### 2. How do you handle multiple windows, dynamic dropdowns, and shadow DOM elements?

- Multiple windows: store the original handle and switch using `getWindowHandles()`.
- Dynamic dropdown: wait for options, then select or click based on stable text/value.
- Shadow DOM: use Selenium 4 locators such as `getShadowRoot()` or CSS piercing locators if supported.

```java
SearchContext shadow = host.getShadowRoot();
shadow.findElement(By.cssSelector("input"));

```

#### 3. How do you print all customer salary values from a given graph using Selenium?

Inspect the graph DOM and read tooltip labels, SVG text, data attributes, or API-backed values. Locate each graph point or bar and extract the displayed text or underlying attribute after waiting for it to render.

#### 4. How would you write XPaths for disappearing elements?

Use a stable relative XPath and locate it again inside a wait or retry. XPath based on visible text or a nearby stable container is better than brittle numeric paths.

```xpath
//div[contains(@data-testid,'customer')]//span[contains(@class,'salary')]

```

Avoid relying on an element reference after the DOM changes.

<a id="adobe-framework"></a>

<a id="adobe-automation-and-framework"></a>

### 3. Automation and Framework - 5 Questions

#### 1. Explain the Selenium framework in depth.

Use the canonical [project framework answer](#experience-framework). For more detail, refer to the [POM project example](#experience-pom) and explain how those components fit into the framework.

#### 2. Where have you used OOP concepts in your framework?

Examples include inheritance in `BaseTest/BasePage`, encapsulation in page fields and methods, abstraction in utility interfaces, and polymorphism in different browser or API implementations.

#### 3. How do you do parallel testing with TestNG and use `IRetryAnalyzer`?

Configure `parallel="methods"`, `classes`, or `tests` in `testng.xml`, use thread-safe `ThreadLocal` WebDriver, and attach `IRetryAnalyzer` to repeated-failure tests. The listener or test annotation decides whether a failed test is retried.

#### 4. Write code and explain the Singleton design pattern.

**Definition:** Singleton ensures a class has only one instance and provides a shared access point.

```java
public class ConfigReader {
    private static ConfigReader instance;

    private ConfigReader() {
    }

    public static synchronized ConfigReader getInstance() {
        if (instance == null) {
            instance = new ConfigReader();
        }
        return instance;
    }
}

```

Use double-checked locking or eager/static initialization where appropriate.

#### 5. How would you set up the framework with Jenkins?

Store Jenkins pipeline configuration in Jenkinsfile or Freestyle/Multibranch pipeline, check out source code, install dependencies, pass browser/environment parameters and secrets, run Maven/TestNG suites, collect reports/screenshots, and archive or publish results.

<a id="adobe-others"></a>

### 5. Others - 5 Questions

#### 1. Explain the bug life cycle and bug severity/priority.

**Definition:** A defect moves through states such as New, Assigned, Open, Fixed, Retest, Closed, or Reopened.

- Severity describes technical/business impact.
- Priority describes urgency for resolution.

High severity and high priority may indicate a login/payment blocker, while low severity and high priority could be a visible release-date label change.

#### 2. Write code for a database connection.

```java
String url = "jdbc:mysql://localhost:3306/testdb";
try (Connection connection = DriverManager.getConnection(url, "user", "password");
     Statement statement = connection.createStatement()) {
    ResultSet result = statement.executeQuery("SELECT * FROM users");
}

```

Use properties or secret managers instead of hardcoded credentials.

#### 3. Explain Git fetch, pull, and clone.

- `git clone`: create a local repository copy.
- `git fetch`: download remote references/objects without merging.
- `git pull`: fetch and integrate remote changes, commonly equivalent to fetch plus merge or rebase.

#### 4. Explain Linux commands commonly used in automation.

Examples include `ls`, `cd`, `pwd`, `mkdir`, `cp`, `mv`, `rm`, `grep`, `find`, `cat`, `tail`, `chmod`, `ps`, `top`, `curl`, and `df`.

Use shell pipelines and logs to inspect test execution and environment state.

#### 5. Explain a few JavaScript basics.

Relevant basics include variables (`let`, `const`, `var`), functions, arrays/objects, promises, async/await, DOM selection, events, and strict equality.

<a id="publicis"></a>

<a id="publicis-sapient"></a>

## Publicis Sapient - 24 Questions

<a id="publicis-java"></a>

<a id="publicis-sapient-java"></a>

### 1. Java - 9 Questions

#### 1. Does Map support null keys in Java?

Support depends on the implementation:

- `HashMap` supports one null key and multiple null values.
- `LinkedHashMap` also supports null keys.
- `TreeMap` does not allow a null key for natural ordering or if its comparator cannot compare null.
- `Hashtable` does not allow null keys or values.

#### 2. Can a constructor be declared static?

No. Constructors cannot be `static`, `abstract`, or `final`.

A constructor initializes an object instance and therefore runs without static context. Use a static factory or static initialization block for static setup.

#### 3. Can static methods be overridden or overloaded?

Static methods can be overloaded. They cannot be overridden in the object-polymorphism sense because they are resolved by the class, not the runtime object. Re-declaring the same static method in a subclass is method hiding.

#### 4. Is it valid to declare public static final variables in Java?

Yes.

```java
public static final int RETRY_COUNT = 3;

```

If the variable is a primitive or `String` initialized with a constant expression, it can be a compile-time constant. For other object types, `final` prevents reassignment of the reference but does not make the referenced object immutable.

#### 5. How do you invoke constructors from the same class and other classes?

- `this(...)` invokes another constructor in the same class.
- `super(...)` invokes a parent constructor.

```java
class BasePage {
    BasePage() {
    }

    BasePage(String name) {
    }
}

class LoginPage extends BasePage {
    LoginPage() {
        super();
    }

    LoginPage(String name) {
        this();
    }
}

```

Constructor chaining must be the first executable statement.

#### 6. Can a constructor be private? Explain the use cases.

Yes. Private constructors restrict direct object creation.

Common use cases are Singleton classes, utility classes with only static methods, factories, and builder patterns.

#### 7. Given two interfaces, one with 4 methods and another with 2, how can you selectively implement only a few methods?

A concrete class must implement all abstract methods of both interfaces, unless it is declared abstract or the methods are inherited/default methods. You can use an abstract adapter class or separate interfaces into smaller capability contracts.

```java
interface Login {
    void submit();
    void forgotPassword();
}

abstract class PartialLogin implements Login {
    public void submit() {
    }

    // forgotPassword remains abstract
}

```

Interface Segmentation Principle favors smaller interfaces.

#### 8. Sort a HashMap using keys, where one key is null.

**Manual approach:** Copy the entries to a list, then use a comparison function that places null before non-null keys. A manual sort takes `O(n^2)` time.

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

Map<String, Integer> data = new HashMap<>();
data.put("B", 2);
data.put(null, 1);
data.put("A", 3);

List<Map.Entry<String, Integer>> entries = new ArrayList<>(data.entrySet());
for (int i = 0; i < entries.size() - 1; i++) {
    for (int j = 0; j < entries.size() - 1 - i; j++) {
        String left = entries.get(j).getKey();
        String right = entries.get(j + 1).getKey();
        int comparison = left == null ? (right == null ? 0 : -1)
                : right == null ? 1 : left.compareTo(right);
        if (comparison > 0) {
            Map.Entry<String, Integer> temp = entries.get(j);
            entries.set(j, entries.get(j + 1));
            entries.set(j + 1, temp);
        }
    }
}

```

**Java built-in approach:** Use a `TreeMap` with a null-safe comparator to keep keys sorted as entries are added.

```java
import java.util.Comparator;
import java.util.HashMap;
import java.util.Map;
import java.util.TreeMap;

Map<String, Integer> data = new HashMap<>();
data.put("B", 2);
data.put(null, 1);
data.put("A", 3);

Map<String, Integer> sorted = new TreeMap<>(
    Comparator.nullsFirst(Comparator.<String>naturalOrder())
);
sorted.putAll(data);

```

#### 9. Given 3 stairs, find the number of ways to reach the top from ground level.

Assume a person can climb either 1 or 2 stairs at a time.

**Normal recursive approach:** This directly follows the recurrence but takes exponential time.

```java
public static int countWaysRecursive(int stairs) {
    if (stairs < 0) return 0;
    if (stairs <= 1) return 1;
    return countWaysRecursive(stairs - 1) + countWaysRecursive(stairs - 2);
}

```

**Optimized dynamic-programming approach:** Java has no direct built-in API for this counting problem. This iterative version takes `O(n)` time and `O(1)` extra space.

```java
public static int countWays(int stairs) {
    if (stairs < 0) {
        throw new IllegalArgumentException("stairs must not be negative");
    }
    if (stairs <= 1) return 1;
    int previous = 1, current = 1;
    for (int step = 2; step <= stairs; step++) {
        int next = previous + current;
        previous = current;
        current = next;
    }
    return current;
}

```

For 3 stairs, the answer is 3: `[1,1,1]`, `[1,2]`, and `[2,1]`.

<a id="publicis-selenium"></a>

<a id="publicis-sapient-selenium"></a>

### 2. Selenium - 1 Question

#### 1. What are the different types of waits and where do you use them?

- Implicit wait: global element lookup timeout.
- Explicit wait: wait for one specific condition or element.
- Fluent wait: explicit wait with custom polling interval and ignored exceptions.
- Page load timeout: maximum browser page-load time.
- Script timeout: maximum asynchronous script execution time.
- `Thread.sleep`: fixed sleep; generally avoid for synchronization.

Use explicit or fluent waits for dynamic elements and avoid mixing implicit and explicit waits.

<a id="publicis-framework"></a>

<a id="publicis-sapient-automation-and-framework"></a>

### 3. Automation and Framework - 10 Questions

#### 1. What is the purpose of constructors in Selenium frameworks?

Constructors initialize framework objects or page classes and accept dependencies such as WebDriver.

```java
public class LoginPage {
    private WebDriver driver;

    public LoginPage(WebDriver driver) {
        this.driver = driver;
        PageFactory.initElements(driver, this);
    }
}

```

#### 2. How can you run a test method/class 100 times in TestNG?

Use `invocationCount = 100` for a method:

```java
@Test(invocationCount = 100)
public void repeatedTest() {
}

```

For a class or suite, use XML suite execution with repetition or a loop; keep independent tests and unique test data.

#### 3. Can priority in TestNG be zero or negative?

Yes. Priority is an integer and may be zero or negative. Lower values run first. The default priority is `0`.

Use negative priorities only when clearly understood, and avoid priority for dependencies.

#### 4. How do you implement parameterized testing in TestNG?

Use `@Parameters` with XML or `@DataProvider` for multiple data sets.

```xml
<parameter name="browser" value="chrome"/>

```

```java
@Parameters("browser")
@Test
public void browserTest(String browser) {
}

```

#### 5. What is the difference between `@BeforeTest` and `@BeforeClass`?

- `@BeforeTest`: runs before any test method in a `<test>` XML block.
- `@BeforeClass`: runs once before the first test method in a Java class.

Use `@BeforeTest` for suite-test configuration and `@BeforeClass` for class-wide setup.

#### 6. How do you create and use a `DataProvider`?

```java
@DataProvider(name = "loginData")
public Object[][] loginData() {
    return new Object[][] {
        {"validUser", "ValidPassword"},
        {"invalidUser", "InvalidPassword"}
    };
}

@Test(dataProvider = "loginData")
public void loginTest(String username, String password) {
}

```

Use `parallel = true` only with thread-safe test state.

#### 7. What are Groups in TestNG?

Groups categorize tests for selective execution.

```java
@Test(groups = {"smoke"})
public void loginTest() {
}

```

Groups can be included/excluded in XML or Maven configuration. They support smoke, regression, API, UI, environment, or feature labels.

#### 8. Explain OOP concepts and relevance in Selenium frameworks.

OOP improves reuse and separation:

- **Encapsulation:** Page classes keep WebElements private, use `@FindBy` for their locators, and expose public page methods so tests do not access the elements directly.
- **Inheritance:** Page classes such as `LoginPage` and `HomePage` extend `BasePage` and reuse its common methods, such as `click()`, `sendKeys()`, and `getText()`.
- **Abstraction:** Test classes call high-level page methods such as `loginPage.enterUsername()` without handling low-level WebDriver operations. The `WebDriver` interface also lets the framework use browser-specific implementations such as `ChromeDriver`.
- **Polymorphism:** Method overloading allows methods such as `executeQuery()` to support queries with or without parameters. Method overriding allows a child page class to provide a specialized implementation of a parent method.

#### 9. How do you achieve parallel test execution in Selenium?

Configure TestNG parallel modes and use a thread-safe WebDriver strategy, such as `ThreadLocal`.

```xml
<suite name="ParallelSuite" parallel="methods" thread-count="4"/>

```

Keep test data isolated and ensure browser, server, and CI resources can support the configured concurrency.

#### 10. How do you integrate and run Selenium tests in Jenkins?

Add Maven/TestNG execution to a Jenkins pipeline, pass parameters and credentials, start Selenium Grid or an appropriate browser environment, run tests, collect Allure/Extent/Surefire reports and screenshots, and set build health based on test results.

Example pipeline stages include Checkout, Build, Test, Publish Reports, and Notify.

<a id="publicis-others"></a>

<a id="publicis-sapient-others"></a>

### 5. Others - 4 Questions

#### 1. Is `git push origin feature-branch` correct? Why?

Yes, in most cases. It pushes the local `feature-branch` to the remote named `origin`.

Before pushing, ensure the branch name exists locally and remote policies permit the push. Use `git push -u origin feature-branch` to set an upstream for future pushes.

#### 2. What does `git stash` do?

`git stash` temporarily saves uncommitted tracked changes and reverts the working tree to the current HEAD state.

Use `git stash pop` to restore and remove the stash, or `git stash apply` to restore while keeping the stash entry.

#### 3. What is the use case of `git cherry-pick`?

`git cherry-pick <commit>` applies the changes from a specific commit onto the current branch.

Common cases include applying a bug fix from another branch without merging the whole branch or recovering a small change.

#### 4. What are Git branching strategies?

Common strategies include:

- GitHub Flow: short-lived feature branches and pull requests.
- Gitflow: `main`, `develop`, `release`, `hotfix`, and `feature` branches.
- Trunk-based development: small frequent merges to one main branch.

Choose the strategy based on release frequency, team size, environment needs, and risk.

<a id="ltimindtree"></a>

## LTIMindtree - 23 Questions

<a id="ltimindtree-java"></a>

### 1. Java - 1 Question

#### 1. Remove all vowels from a string e.g. 'automation' -> 'tmtn'.

**Answer:**

I remove vowels by scanning every character once and building the result only for characters that are not `a, e, i, o, u`, ignoring case.

**Normal approach:**

```java
String input = "automation";
StringBuilder result = new StringBuilder();
for (char ch : input.toLowerCase().toCharArray()) {
    if (ch != 'a' && ch != 'e' && ch != 'i' && ch != 'o' && ch != 'u') {
        result.append(ch);
    }
}
System.out.println(result); // tmtn

```

**Built-in approach:**

```java
String result = input.replaceAll("(?i)[aeiou]", "");

```

The loop is useful when the interviewer expects the algorithm and edge cases. The regex is concise for a real utility method.

<a id="ltimindtree-selenium"></a>

### 2. Selenium - 7 Questions

#### 1. Self intro & framework architecture overview.

**Answer:**

Use [Tell me about yourself](#experience-introduction). In the interview, add the two or three tools most relevant to this company and briefly state how you contributed to UI, API, and batch testing.

#### 2. Explain Page Object Model (POM) design patterns used.

**Answer:**

Use [Explain POM](#experience-pom). Emphasize private locators, reusable page methods, BasePage utilities, constructor initialization, and separation of test logic from UI interaction.

#### 3. How do you handle StaleElementReferenceException in Selenium?

**Answer:**

A stale element exception means the DOM node previously located is no longer attached or has been replaced. I do not repeatedly reuse an old WebElement reference.

**Recommended approach:**

1. Define a stable locator.
2. Wait for the desired element state.
3. Re-locate the element immediately before the action.
4. Retry the interaction only for a bounded, known stale-reference failure.
5. Refresh or navigate when the page identity has genuinely changed.

```java
wait.until(driver -> {
    try {
        driver.findElement(By.id("submit")).click();
        return true;
    } catch (StaleElementReferenceException e) {
        return false;
    }
});

```

I investigate the application or framework behavior rather than hiding every failure behind a large retry count.

#### 4. How do you interact with dynamic web tables in WebDriver?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 5. How do you switch across nested frames & back to parent?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 6. Playwright auto-waiting vs Selenium explicit waits.

**Answer:**

I prefer explicit waits for known UI conditions. An implicit wait is a global setting applied to element lookup, while an explicit wait evaluates a specific condition for a given timeout. Fluent wait adds polling and ignored-exception configuration.

```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(20));
wait.pollingEvery(Duration.ofMillis(500))
    .ignoring(NoSuchElementException.class)
    .until(ExpectedConditions.visibilityOfElementLocated(By.id("status")));

```

I avoid mixing implicit and explicit waits in the same framework because their timeout interactions can be unpredictable. Page-specific conditions are more readable and debuggable.

#### 7. Capturing screenshots on test failure using TestNG listeners.

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

<a id="ltimindtree-automation-and-framework"></a>

### 3. Automation and Framework - 6 Questions

#### 1. Strategy for flaky tests failing intermittently in pipeline.

**Answer:**

I use Jenkins or CI/CD to turn automation into a repeatable build-quality gate. A pipeline normally checks out code, resolves dependencies, starts or selects the grid, runs the test suite, generates reports, archives evidence, and publishes pass/fail status.

**Typical Jenkins steps:**

1. Checkout branch and dependencies.
2. Run Java/TestNG or Playwright tests in isolated workers.
3. Capture screenshots, traces, logs, and reports on failure.
4. Upload artifacts and publish Extent/Allure or CI-native results.
5. Fail or warn based on an agreed threshold.

For cloud grids, I pass browser/platform credentials securely and do not hardcode credentials in the pipeline or source code.

#### 2. Configuring TestNG IRetryAnalyzer for automatic retries. Round 2: Advanced Automation

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 3. E2E execution lifecycle when Jenkins build gets triggered.

**Answer:**

I use Jenkins or CI/CD to turn automation into a repeatable build-quality gate. A pipeline normally checks out code, resolves dependencies, starts or selects the grid, runs the test suite, generates reports, archives evidence, and publishes pass/fail status.

**Typical Jenkins steps:**

1. Checkout branch and dependencies.
2. Run Java/TestNG or Playwright tests in isolated workers.
3. Capture screenshots, traces, logs, and reports on failure.
4. Upload artifacts and publish Extent/Allure or CI-native results.
5. Fail or warn based on an agreed threshold.

For cloud grids, I pass browser/platform credentials securely and do not hardcode credentials in the pipeline or source code.

#### 4. Ensuring ThreadLocal safety during parallel test runs.

**Answer:**

I use `ThreadLocal<WebDriver>`, `ThreadLocal<TestData>`, and isolated browser contexts or workers to prevent test leakage. Shared mutable objects should be avoided.

```java
private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
void setDriver(WebDriver driver) { DRIVER.set(driver); }
WebDriver getDriver() { return DRIVER.get(); }
void removeDriver() {
    if (DRIVER.get() != null) DRIVER.get().quit();
    DRIVER.remove();
}

```

I remove each thread-local value in teardown, verify reports and shared counters are thread-safe, and keep credentials/configuration immutable.

#### 5. Test data isolation strategies for QA vs Staging envs.

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 6. Resolving Git rebase conflicts during active sprint merges.

**Answer:**

I use a short-lived feature branch and keep commits focused. The normal workflow is fetch, create/update the branch, commit changes, pull or rebase carefully, push, and raise a pull request.

- `git stash` temporarily stores uncommitted work.
- `git cherry-pick` applies one commit onto another branch.
- `git fetch` downloads remote metadata; `git pull` fetches and merges or rebases.
- `git clone` creates a local repository from a remote.

I resolve rebase conflicts file by file, run tests, and use `git add` before continuing. I do not use force-push on a shared branch.

<a id="ltimindtree-api-testing"></a>

### 4. API Testing - 2 Questions

#### 1. How do you extract JWT auth tokens from response headers?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 2. Mocking 404 API responses in Playwright route handlers.

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

<a id="ltimindtree-others"></a>

### 5. Others - 7 Questions

#### 1. LTIMindtree SDET Round 1: Technical 1

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 2. How do you execute DB queries via JDBC & verify row counts?

**Answer:**

I use JDBC try-with-resources, a parameterized `PreparedStatement`, and a `ResultSet`. This prevents SQL injection and ensures connection resources close after success or failure.

```java
try (Connection con = DriverManager.getConnection(url, user, password);
     PreparedStatement ps = con.prepareStatement(
         "SELECT COUNT(*) FROM employees WHERE department = ?")) {
    ps.setString(1, "QA");
    try (ResultSet rs = ps.executeQuery()) {
        rs.next();
        assertEquals(10, rs.getInt(1));
    }
}

```

For cleanup, I seed only isolated test records, track created IDs, and remove them in `@After*` hooks or a finally block. I never leave test data that can affect later suites.

#### 3. SQL query to count employees grouped by department.

**Answer:**

I use JDBC try-with-resources, a parameterized `PreparedStatement`, and a `ResultSet`. This prevents SQL injection and ensures connection resources close after success or failure.

```java
try (Connection con = DriverManager.getConnection(url, user, password);
     PreparedStatement ps = con.prepareStatement(
         "SELECT COUNT(*) FROM employees WHERE department = ?")) {
    ps.setString(1, "QA");
    try (ResultSet rs = ps.executeQuery()) {
        rs.next();
        assertEquals(10, rs.getInt(1));
    }
}

```

For cleanup, I seed only isolated test records, track created IDs, and remove them in `@After*` hooks or a finally block. I never leave test data that can affect later suites.

#### 4. Find maximum element in an array e.g. [14, 82, 5, 63] -> 82.

**Answer:**

I scan the array once, initialize the result from the first element, and update it whenever I find a better value.

**Normal approach:**

```java
int[] values = {14, 82, 5, 63};
int maximum = values[0];
for (int value : values) {
    if (value > maximum) maximum = value;
}
System.out.println(maximum); // 82

```

**Built-in approaches:**

```java
int maximum = Arrays.stream(values).max().orElseThrow();
int minimum = Arrays.stream(values).min().orElseThrow();
Arrays.sort(values);
int kthLargest = values[values.length - k];
int kthSmallest = values[k - 1];

```

I add an empty-array check and integer/Kth bounds before using the values. Complexity is O(n) for a single maximum or minimum and O(n log n) when sorting for multiple Kth selections.

#### 5. Handling multi-window tabs using driver.getWindowHandles().

**Answer:**

I store the parent window handle, trigger the new tab/window, wait for a new handle, and switch explicitly.

```java
String parent = driver.getWindowHandle();
openLink.click();
wait.until(d -> d.getWindowHandles().size() > 1);
for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(parent)) {
        driver.switchTo().window(handle);
        break;
    }
}
// validate, close child
window.close();
driver.switchTo().window(parent);

```

I close the child before returning to the parent and verify both the handle count and application state.

#### 6. Debugging scripts passing on local machine but failing on CI.

**Answer:**

I first reproduce and isolate the failure, then compare browser version, environment, test data, timing, network, and CI infrastructure. I collect screenshots, traces, browser console logs, API responses, and framework logs.

**Triage sequence:**

1. Confirm that the failure is repeatable.
2. Check if it is tied to a browser/worker/environment.
3. Replace fixed sleeps with explicit conditions.
4. Stabilize locators and isolate test data.
5. Verify API/database dependencies and cleanup.
6. Re-run the exact worker count used in CI.

I remove bounded retries only after confirming a stable fix. Retrying without investigation can hide genuine defects and make the suite unreliable.

#### 7. Handling requirement changes mid-sprint effectively.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

<a id="cgi-playwright"></a>

## CGI - Playwright - 23 Questions

<a id="cgi-playwright-java"></a>

### 1. Java - 2 Questions

#### 1. Find unique and duplicate characters in your name without using Collections in Java.

**Answer:**

I choose the algorithm from the question: a `Set` or boolean array for uniqueness, a `Map` or `LinkedHashMap` for counts, and consecutive-character iteration for run-length compression.

**Example - compressed string:**

```java
String input = "aabcccccaaa";
StringBuilder result = new StringBuilder();
int count = 1;
for (int i = 1; i <= input.length(); i++) {
    if (i < input.length() && input.charAt(i) == input.charAt(i - 1)) {
        count++;
    } else {
        result.append(input.charAt(i - 1)).append(count);
        count = 1;
    }
}
System.out.println(result); // a2b1c5a3

```

For duplicates, I preserve encounter order when `LinkedHashMap` is allowed and document whether case sensitivity and whitespace are significant.

#### 2. Find the longest substring.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

<a id="cgi-playwright-selenium"></a>

### 2. Selenium - 17 Questions

#### 1. CGI Playwright Round 1: Playwright Basics

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 2. How do you take screenshots and videos in Playwright?

**Answer:**

I capture failure evidence from a TestNG listener or Playwright/Selenium hook, because evidence should be collected independently of individual test success.

```java
TakesScreenshot screenshot = (TakesScreenshot) driver;
byte[] image = screenshot.getScreenshotAs(OutputType.BYTES);

```

For a single element, Selenium 4 supports `element.getScreenshotAs(OutputType.BYTES)`. Playwright can capture a full page or element screenshot. I attach evidence to Extent/Allure and archive it in Jenkins/CI.

#### 3. How do you configure retries and test retries in Playwright? Round 2: Advanced Playwright

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 4. What strategies do you use to debug flaky Playwright tests?

**Answer:**

I first reproduce and isolate the failure, then compare browser version, environment, test data, timing, network, and CI infrastructure. I collect screenshots, traces, browser console logs, API responses, and framework logs.

**Triage sequence:**

1. Confirm that the failure is repeatable.
2. Check if it is tied to a browser/worker/environment.
3. Replace fixed sleeps with explicit conditions.
4. Stabilize locators and isolate test data.
5. Verify API/database dependencies and cleanup.
6. Re-run the exact worker count used in CI.

I remove bounded retries only after confirming a stable fix. Retrying without investigation can hide genuine defects and make the suite unreliable.

#### 5. How do you optimize execution speed in Playwright?

**Answer:**

I profile the suite first and reduce fixed waits, redundant setup, repeated login/API calls, long UI sequences, and serial external dependencies. Then I split P1/P2 smoke tests, parallelize independent classes/workers, use Selenium/Playwright grids, and shift stable checks to API or database layers.

I also remove duplicate coverage, split long end-to-end scenarios, keep data isolated, cache only safe setup, and publish per-test duration trends so slow tests remain visible.

#### 6. How do you handle dynamic elements in Playwright?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 7. What is the difference between locators and page methods?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 8. How do you use Trace Viewer in Playwright for debugging?

**Answer:**

I capture failure evidence from a TestNG listener or Playwright/Selenium hook, because evidence should be collected independently of individual test success.

```java
TakesScreenshot screenshot = (TakesScreenshot) driver;
byte[] image = screenshot.getScreenshotAs(OutputType.BYTES);

```

For a single element, Selenium 4 supports `element.getScreenshotAs(OutputType.BYTES)`. Playwright can capture a full page or element screenshot. I attach evidence to Extent/Allure and archive it in Jenkins/CI.

#### 9. Share a scenario where Playwright is a better choice than Selenium.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 10. How do you implement Page Object Model (POM) in Playwright?

**Answer:**

Use [Explain POM](#experience-pom). Emphasize private locators, reusable page methods, BasePage utilities, constructor initialization, and separation of test logic from UI interaction.

#### 11. How do you manage test data in Playwright?

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 12. What are Playwright's parallel execution capabilities?

**Answer:**

I use `ThreadLocal<WebDriver>`, `ThreadLocal<TestData>`, and isolated browser contexts or workers to prevent test leakage. Shared mutable objects should be avoided.

```java
private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
void setDriver(WebDriver driver) { DRIVER.set(driver); }
WebDriver getDriver() { return DRIVER.get(); }
void removeDriver() {
    if (DRIVER.get() != null) DRIVER.get().quit();
    DRIVER.remove();
}

```

I remove each thread-local value in teardown, verify reports and shared counters are thread-safe, and keep credentials/configuration immutable.

#### 13. What is the difference between Page, Browser, and BrowserContext in Playwright?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 14. How do you launch a browser in headless and headed modes?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 15. What are Playwright fixtures, and how are they useful?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 16. How do you handle dropdowns, frames, and alerts in Playwright?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 17. How does Playwright handle waits differently compared to Selenium? Round 3: Coding + Managerial

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

<a id="cgi-playwright-api-testing"></a>

### 4. API Testing - 3 Questions

#### 1. How do you capture network requests and responses in Playwright?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 2. How can you mock API responses using Playwright?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 3. How do you handle authentication in Playwright: Basic Auth, Token-based Auth, and OAuth?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

<a id="cgi-playwright-others"></a>

### 5. Others - 1 Question

#### 1. Count and print the number of consonants in your name.

**Answer:**

I split the text into words, normalize case and punctuation as required, and use `LinkedHashMap<String, Integer>` to preserve the order of first appearance.

```java
Map<String, Integer> counts = new LinkedHashMap<>();
for (String word : text.toLowerCase().split("\\s+")) {
    counts.put(word, counts.getOrDefault(word, 0) + 1);
}
counts.forEach((word, count) -> System.out.println(word + ":" + count));

```

If duplicate words are only to be counted and order is not relevant, `HashMap` is sufficient.

<a id="cgi-qa-automation"></a>

## CGI - QA Automation - 30 Questions

<a id="cgi-qa-automation-java"></a>

### 1. Java - 1 Question

#### 1. Which open source tools allow us to read and write MS Excel files using Java?

**Answer:**

I wait for the file control or download event, use `sendKeys` or Playwright `setInputFiles` for standard file inputs, and use browser download APIs or AWT/Robot only when a native control is unavoidable.

I verify file name, format, size, content, and cleanup location. For non-file-type controls, I inspect the JavaScript input handler and trigger the real file-control behavior only if the application contract allows it.

<a id="cgi-qa-automation-selenium"></a>

### 2. Selenium - 13 Questions

#### 1. Among all the given locators, which locator is fastest?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 2. What is Selenium?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 3. How many types of XPath are there in Selenium?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 4. In Selenium 4, which method allows you to take a screenshot of a specific web element?

**Answer:**

I capture failure evidence from a TestNG listener or Playwright/Selenium hook, because evidence should be collected independently of individual test success.

```java
TakesScreenshot screenshot = (TakesScreenshot) driver;
byte[] image = screenshot.getScreenshotAs(OutputType.BYTES);

```

For a single element, Selenium 4 supports `element.getScreenshotAs(OutputType.BYTES)`. Playwright can capture a full page or element screenshot. I attach evidence to Extent/Allure and archive it in Jenkins/CI.

#### 5. Which class is used for drop-downs in Selenium?

**Answer:**

For an HTML `<select>`, I use Selenium `Select` or Playwright `selectOption`. For custom dropdowns, I wait for the option list, select the visible/unique label, and verify the displayed value or resulting state.

```java
new Select(driver.findElement(By.id("country"))).selectByVisibleText("India");

```

I avoid selecting by a position unless the requirements explicitly depend on order, and I validate that the choice was applied.

#### 6. Which component of Selenium is most important?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 7. How many locators does Selenium have?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 8. Which exception is shown in Selenium when there is a delay in the loading time of elements?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 9. Which XPath searches dissimilar nodes in an XML document from the current node?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 10. Which of the following browsers support Selenium?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 11. Which type of XPath starts with a double forward slash?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 12. Which type of XPath starts with a single forward slash?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 13. How many types of wait commands does Selenium WebDriver provide?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

<a id="cgi-qa-automation-automation-and-framework"></a>

### 3. Automation and Framework - 3 Questions

#### 1. How to execute multiple test cases at a time in TestNG?

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 2. Which language is used in Gherkin?

**Answer:**

Gherkin feature files describe behavior; step definitions connect text to automation code. Scenario outlines use an Examples table for data-driven scenarios.

```gherkin
Scenario Outline: Valid login
  Given a user opens the login page
  When they enter "<username>" and "<password>"
  Then the dashboard is displayed
Examples:
  | username | password |

```

Hooks manage setup/teardown, tags control suite selection, and parallel execution requires isolated state. I keep step definitions thin and delegate to page/API objects.

#### 3. Which keywords are used in Gherkin?

**Answer:**

Gherkin feature files describe behavior; step definitions connect text to automation code. Scenario outlines use an Examples table for data-driven scenarios.

```gherkin
Scenario Outline: Valid login
  Given a user opens the login page
  When they enter "<username>" and "<password>"
  Then the dashboard is displayed
Examples:
  | username | password |

```

Hooks manage setup/teardown, tags control suite selection, and parallel execution requires isolated state. I keep step definitions thin and delegate to page/API objects.

<a id="cgi-qa-automation-others"></a>

### 5. Others - 13 Questions

#### 1. CGI QA Automation

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 2. Self intro.

**Answer:**

Use [Tell me about yourself](#experience-introduction). In the interview, add the two or three tools most relevant to this company and briefly state how you contributed to UI, API, and batch testing.

#### 3. Project explanation.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 4. If a method fails to find the element, which of the two methods throws an exception?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 5. Which method allows you to change control from one window to another?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 6. Which annotations are executed first?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 7. When you only want to access a single element on a webpage, which method will you use?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 8. Write the correct syntax for an absolute path.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 9. What is UI testing?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 10. What do you mean by open source software?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 11. Which methods are present in POM to locate a WebElement?

**Answer:**

Use [Explain POM](#experience-pom). Emphasize private locators, reusable page methods, BasePage utilities, constructor initialization, and separation of test logic from UI interaction.

#### 12. Which type of wait command waits for a certain amount of time before it throws an exception?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 13. Which tool will you use to manage and organise jars and libs in automation?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

<a id="publicis-sapient-sdet"></a>

## Publicis Sapient - SDET - 24 Questions

<a id="publicis-sapient-sdet-java"></a>

### 1. Java - 7 Questions

#### 1. Does Map support null keys in Java?

**Answer:**

A `HashMap` supports one null key and multiple null values. To sort entries while a null key is possible, I separate null handling from the normal comparison.

```java
List<Map.Entry<String, Integer>> entries = new ArrayList<>(map.entrySet());
entries.sort((left, right) -> {
    if (left.getKey() == null) return right.getKey() == null ? 0 : -1;
    if (right.getKey() == null) return 1;
    return left.getKey().compareTo(right.getKey());
});

```

A `TreeMap` can also work with a null-safe comparator. The selected null position should be stated explicitly so the behavior is predictable.

#### 2. Can a constructor be declared as static?

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

#### 3. Is it valid to declare public static final variables in Java?

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

#### 4. How do you invoke constructors from the same class and other classes?

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

#### 5. Can a constructor be private? Explain the use cases.

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

#### 6. Given two interfaces, one with 4 methods and another with 2, how can you selectively implement only . a few methods? Java Coding Challenges

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

#### 7. Sort a HashMap using keys, where one key is null.

**Answer:**

A `HashMap` supports one null key and multiple null values. To sort entries while a null key is possible, I separate null handling from the normal comparison.

```java
List<Map.Entry<String, Integer>> entries = new ArrayList<>(map.entrySet());
entries.sort((left, right) -> {
    if (left.getKey() == null) return right.getKey() == null ? 0 : -1;
    if (right.getKey() == null) return 1;
    return left.getKey().compareTo(right.getKey());
});

```

A `TreeMap` can also work with a null-safe comparator. The selected null position should be stated explicitly so the behavior is predictable.

<a id="publicis-sapient-sdet-selenium"></a>

### 2. Selenium - 6 Questions

#### 1. Publicis Sapient SDET Java + Selenium

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 2. What is the purpose of constructors in Selenium frameworks? TestNG & Frameworks

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

#### 3. What are Groups in TestNG? Selenium Concepts

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 4. What are the different types of waits in Selenium and where do we use them? OOPs & Interface Handling

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

#### 5. Explain OOPs concepts and their relevance in Selenium frameworks.

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

#### 6. How do you achieve parallel test execution in Selenium?

**Answer:**

I use `ThreadLocal<WebDriver>`, `ThreadLocal<TestData>`, and isolated browser contexts or workers to prevent test leakage. Shared mutable objects should be avoided.

```java
private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
void setDriver(WebDriver driver) { DRIVER.set(driver); }
WebDriver getDriver() { return DRIVER.get(); }
void removeDriver() {
    if (DRIVER.get() != null) DRIVER.get().quit();
    DRIVER.remove();
}

```

I remove each thread-local value in teardown, verify reports and shared counters are thread-safe, and keep credentials/configuration immutable.

<a id="publicis-sapient-sdet-automation-and-framework"></a>

### 3. Automation and Framework - 9 Questions

#### 1. How can you run a test method/class 100 times in TestNG?

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 2. Can priority in TestNG be zero or negative?

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 3. How do you implement parameterized testing in TestNG?

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 4. How do you create and use a DataProvider in TestNG?

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 5. Given 3 stairs, find the number of ways to reach the top from ground level. Git, Parallel Execution & CI

**Answer:**

The number of ways to reach step `n` is the sum of ways to reach `n-1` and `n-2`, when one or two steps may be taken. This is a Fibonacci-style recurrence.

```java
int countWays(int stairs) {
    if (stairs <= 1) return 1;
    int previousTwo = 1, previousOne = 1;
    for (int i = 2; i <= stairs; i++) {
        int current = previousOne + previousTwo;
        previousTwo = previousOne;
        previousOne = current;
    }
    return previousOne;
}

```

The iterative version takes O(n) time and O(1) space and avoids the repeated work of a naive recursive implementation.

#### 6. Is `git push origin feature-branch` correct? Why?

**Answer:**

I use a short-lived feature branch and keep commits focused. The normal workflow is fetch, create/update the branch, commit changes, pull or rebase carefully, push, and raise a pull request.

- `git stash` temporarily stores uncommitted work.
- `git cherry-pick` applies one commit onto another branch.
- `git fetch` downloads remote metadata; `git pull` fetches and merges or rebases.
- `git clone` creates a local repository from a remote.

I resolve rebase conflicts file by file, run tests, and use `git add` before continuing. I do not use force-push on a shared branch.

#### 7. What does `git stash` do?

**Answer:**

I use a short-lived feature branch and keep commits focused. The normal workflow is fetch, create/update the branch, commit changes, pull or rebase carefully, push, and raise a pull request.

- `git stash` temporarily stores uncommitted work.
- `git cherry-pick` applies one commit onto another branch.
- `git fetch` downloads remote metadata; `git pull` fetches and merges or rebases.
- `git clone` creates a local repository from a remote.

I resolve rebase conflicts file by file, run tests, and use `git add` before continuing. I do not use force-push on a shared branch.

#### 8. What is the use case of `git cherry-pick`?

**Answer:**

I use a short-lived feature branch and keep commits focused. The normal workflow is fetch, create/update the branch, commit changes, pull or rebase carefully, push, and raise a pull request.

- `git stash` temporarily stores uncommitted work.
- `git cherry-pick` applies one commit onto another branch.
- `git fetch` downloads remote metadata; `git pull` fetches and merges or rebases.
- `git clone` creates a local repository from a remote.

I resolve rebase conflicts file by file, run tests, and use `git add` before continuing. I do not use force-push on a shared branch.

#### 9. What are Git branching strategies?

**Answer:**

I use a short-lived feature branch and keep commits focused. The normal workflow is fetch, create/update the branch, commit changes, pull or rebase carefully, push, and raise a pull request.

- `git stash` temporarily stores uncommitted work.
- `git cherry-pick` applies one commit onto another branch.
- `git fetch` downloads remote metadata; `git pull` fetches and merges or rebases.
- `git clone` creates a local repository from a remote.

I resolve rebase conflicts file by file, run tests, and use `git add` before continuing. I do not use force-push on a shared branch.

<a id="publicis-sapient-sdet-others"></a>

### 5. Others - 2 Questions

#### 1. Can static methods be overridden or overloaded?

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

#### 2. What is the difference between @BeforeTest and @BeforeClass?

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

<a id="publicis-sapient-test-automation"></a>

## Publicis Sapient - Test Automation - 20 Questions

<a id="publicis-sapient-test-automation-java"></a>

### 1. Java - 5 Questions

#### 1. StringBuffer vs StringBuilder: key differences.

**Answer:**

In our automation framework, I use collections for test data and in-memory lookup, HashMap for key/value data, ArrayList for ordered dynamic records, and HashSet for unique values. ArrayList grows dynamically, while a Java array has a fixed size.

**Project example:**

```java
Map<String, String> credentials = new HashMap<>();
credentials.put("username", "qa-user");
List<String> results = new ArrayList<>();
Set<String> browsers = new HashSet<>(Arrays.asList("chrome", "edge"));

```

StringBuilder is preferred for high-volume string mutation in loops because it is not synchronized. StringBuffer is synchronized and slower; String is immutable and safe for reuse and HashMap keys.

#### 2. Program to remove duplicate elements from an ArrayList.

**Answer:**

I choose the algorithm from the question: a `Set` or boolean array for uniqueness, a `Map` or `LinkedHashMap` for counts, and consecutive-character iteration for run-length compression.

**Example - compressed string:**

```java
String input = "aabcccccaaa";
StringBuilder result = new StringBuilder();
int count = 1;
for (int i = 1; i <= input.length(); i++) {
    if (i < input.length() && input.charAt(i) == input.charAt(i - 1)) {
        count++;
    } else {
        result.append(input.charAt(i - 1)).append(count);
        count = 1;
    }
}
System.out.println(result); // a2b1c5a3

```

For duplicates, I preserve encounter order when `LinkedHashMap` is allowed and document whether case sensitivity and whitespace are significant.

#### 3. Remove duplicate elements from a string.

**Answer:**

I choose the algorithm from the question: a `Set` or boolean array for uniqueness, a `Map` or `LinkedHashMap` for counts, and consecutive-character iteration for run-length compression.

**Example - compressed string:**

```java
String input = "aabcccccaaa";
StringBuilder result = new StringBuilder();
int count = 1;
for (int i = 1; i <= input.length(); i++) {
    if (i < input.length() && input.charAt(i) == input.charAt(i - 1)) {
        count++;
    } else {
        result.append(input.charAt(i - 1)).append(count);
        count = 1;
    }
}
System.out.println(result); // a2b1c5a3

```

For duplicates, I preserve encounter order when `LinkedHashMap` is allowed and document whether case sensitivity and whitespace are significant.

#### 4. How many string objects are created in: String s1 = new String("JAVA");

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 5. finally vs finalize in Java: differences.

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

<a id="publicis-sapient-test-automation-selenium"></a>

### 2. Selenium - 4 Questions

#### 1. Have you created a framework from scratch? Challenges faced?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 2. Where have you used Inheritance in your framework?

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

#### 3. Handling unpredictable JS alerts in Selenium (random popup scenario).

**Answer:**

For Selenium alerts, I switch to `Alert` and accept or dismiss after verifying the message. For Playwright dialogs, I register the `dialog` listener before the action that opens it.

```java
Alert alert = wait.until(ExpectedConditions.alertIsPresent());
String message = alert.getText();
alert.accept();

```

I validate the resulting UI state and return to the original context. Popup windows are handled with window handles, while authentication dialogs require browser credentials or a Basic Auth context depending on the framework.

#### 4. What is a Stale Element Exception?

**Answer:**

A stale element exception means the DOM node previously located is no longer attached or has been replaced. I do not repeatedly reuse an old WebElement reference.

**Recommended approach:**

1. Define a stable locator.
2. Wait for the desired element state.
3. Re-locate the element immediately before the action.
4. Retry the interaction only for a bounded, known stale-reference failure.
5. Refresh or navigate when the page identity has genuinely changed.

```java
wait.until(driver -> {
    try {
        driver.findElement(By.id("submit")).click();
        return true;
    } catch (StaleElementReferenceException e) {
        return false;
    }
});

```

I investigate the application or framework behavior rather than hiding every failure behind a large retry count.

<a id="publicis-sapient-test-automation-api-testing"></a>

### 4. API Testing - 4 Questions

#### 1. Handling authentication popups using Selenium.

**Answer:**

For Selenium alerts, I switch to `Alert` and accept or dismiss after verifying the message. For Playwright dialogs, I register the `dialog` listener before the action that opens it.

```java
Alert alert = wait.until(ExpectedConditions.alertIsPresent());
String message = alert.getText();
alert.accept();

```

I validate the resulting UI state and return to the original context. Popup windows are handled with window handles, while authentication dialogs require browser credentials or a Basic Auth context depending on the framework.

#### 2. RequestSpecification vs ResponseSpecification in REST Assured (write code & explain).

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 3. Difference between 500 vs 503 API status codes. Round 2: Advanced Technical

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 4. Have you tested GraphQL API? Explain your approach.

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

<a id="publicis-sapient-test-automation-others"></a>

### 5. Others - 7 Questions

#### 1. Publicis Sapient Test Automation Round 1: Technical

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 2. Explain your project and sprint duration.

**Answer:**

I use [Tell me about yourself](#experience-introduction) for the introduction. I then add 2-3 project facts: application domain, UI/API/batch responsibility, framework, CI/CD, and a measurable contribution such as reducing regression execution or improving coverage.

#### 3. How many test cases have you automated in a single sprint?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 4. Fetch username and password from a properties file (write code).

**Answer:**

I use a short-lived feature branch and keep commits focused. The normal workflow is fetch, create/update the branch, commit changes, pull or rebase carefully, push, and raise a pull request.

- `git stash` temporarily stores uncommitted work.
- `git cherry-pick` applies one commit onto another branch.
- `git fetch` downloads remote metadata; `git pull` fetches and merges or rebases.
- `git clone` creates a local repository from a remote.

I resolve rebase conflicts file by file, run tests, and use `git add` before continuing. I do not use force-push on a shared branch.

#### 5. Use of GROUP BY in SQL.

**Answer:**

I use JDBC try-with-resources, a parameterized `PreparedStatement`, and a `ResultSet`. This prevents SQL injection and ensures connection resources close after success or failure.

```java
try (Connection con = DriverManager.getConnection(url, user, password);
     PreparedStatement ps = con.prepareStatement(
         "SELECT COUNT(*) FROM employees WHERE department = ?")) {
    ps.setString(1, "QA");
    try (ResultSet rs = ps.executeQuery()) {
        rs.next();
        assertEquals(10, rs.getInt(1));
    }
}

```

For cleanup, I seed only isolated test records, track created IDs, and remove them in `@After*` hooks or a finally block. I never leave test data that can affect later suites.

#### 6. You logged a bug, but the developer says it's not a bug. How would you convince them?

**Answer:**

I reproduce the issue, collect logs and evidence, isolate application versus environment/data factors, compare expected and actual behavior, and document the exact reproduction steps.

If a developer disagrees, I show the requirement or acceptance criteria, severity/priority impact, test evidence, and customer/business consequence. I keep the discussion technical and avoid insisting that every implementation detail is a defect. After resolution, I document the RCA and add a regression check or monitoring where appropriate.

#### 7. Use of the protected access modifier.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

<a id="capgemini"></a>

## Capgemini - 36 Questions

<a id="capgemini-java"></a>

### 1. Java - 4 Questions

#### 1. How do you identify and eliminate flaky tests? Java

**Answer:**

I first reproduce and isolate the failure, then compare browser version, environment, test data, timing, network, and CI infrastructure. I collect screenshots, traces, browser console logs, API responses, and framework logs.

**Triage sequence:**

1. Confirm that the failure is repeatable.
2. Check if it is tied to a browser/worker/environment.
3. Replace fixed sleeps with explicit conditions.
4. Stabilize locators and isolate test data.
5. Verify API/database dependencies and cleanup.
6. Re-run the exact worker count used in CI.

I remove bounded retries only after confirming a stable fix. Retrying without investigation can hide genuine defects and make the suite unreliable.

#### 2. How do HashMap, HashSet and Streams help in automation?

**Answer:**

In our automation framework, I use collections for test data and in-memory lookup, HashMap for key/value data, ArrayList for ordered dynamic records, and HashSet for unique values. ArrayList grows dynamically, while a Java array has a fixed size.

**Project example:**

```java
Map<String, String> credentials = new HashMap<>();
credentials.put("username", "qa-user");
List<String> results = new ArrayList<>();
Set<String> browsers = new HashSet<>(Arrays.asList("chrome", "edge"));

```

StringBuilder is preferred for high-volume string mutation in loops because it is not synchronized. StringBuffer is synchronized and slower; String is immutable and safe for reuse and HashMap keys.

#### 3. Write Java logic to find duplicate elements in an array.

**Answer:**

I choose the algorithm from the question: a `Set` or boolean array for uniqueness, a `Map` or `LinkedHashMap` for counts, and consecutive-character iteration for run-length compression.

**Example - compressed string:**

```java
String input = "aabcccccaaa";
StringBuilder result = new StringBuilder();
int count = 1;
for (int i = 1; i <= input.length(); i++) {
    if (i < input.length() && input.charAt(i) == input.charAt(i - 1)) {
        count++;
    } else {
        result.append(input.charAt(i - 1)).append(count);
        count = 1;
    }
}
System.out.println(result); // a2b1c5a3

```

For duplicates, I preserve encounter order when `LinkedHashMap` is allowed and document whether case sensitivity and whitespace are significant.

#### 4. Find the first non-repeating character in a string.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

<a id="capgemini-selenium"></a>

### 2. Selenium - 15 Questions

#### 1. Capgemini Senior QA Automation Engineer (4-8 Years, Virtual, 13 Nov 2026) Playwright + TypeScript

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 2. Explain Playwright architecture and browser communication.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 3. How do you handle dynamic locators and strict mode violations?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 4. Explain fixtures, hooks and custom fixtures in Playwright.

**Answer:**

Gherkin feature files describe behavior; step definitions connect text to automation code. Scenario outlines use an Examples table for data-driven scenarios.

```gherkin
Scenario Outline: Valid login
  Given a user opens the login page
  When they enter "<username>" and "<password>"
  Then the dashboard is displayed
Examples:
  | username | password |

```

Hooks manage setup/teardown, tags control suite selection, and parallel execution requires isolated state. I keep step definitions thin and delegate to page/API objects.

#### 5. Browser Context vs Browser: explain isolation and use cases.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 6. How do you capture screenshots and videos on test failure?

**Answer:**

I capture failure evidence from a TestNG listener or Playwright/Selenium hook, because evidence should be collected independently of individual test success.

```java
TakesScreenshot screenshot = (TakesScreenshot) driver;
byte[] image = screenshot.getScreenshotAs(OutputType.BYTES);

```

For a single element, Selenium 4 supports `element.getScreenshotAs(OutputType.BYTES)`. Playwright can capture a full page or element screenshot. I attach evidence to Extent/Allure and archive it in Jenkins/CI.

#### 7. What Java 8-21 features have you used in automation frameworks?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 8. Explain OOP principles with real framework examples.

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

#### 9. How do you handle exceptions and multithreading in automation? Selenium

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 10. What are the key improvements in Selenium 4?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 11. How do you handle dynamic elements and stale element exceptions?

**Answer:**

A stale element exception means the DOM node previously located is no longer attached or has been replaced. I do not repeatedly reuse an old WebElement reference.

**Recommended approach:**

1. Define a stable locator.
2. Wait for the desired element state.
3. Re-locate the element immediately before the action.
4. Retry the interaction only for a bounded, known stale-reference failure.
5. Refresh or navigate when the page identity has genuinely changed.

```java
wait.until(driver -> {
    try {
        driver.findElement(By.id("submit")).click();
        return true;
    } catch (StaleElementReferenceException e) {
        return false;
    }
});

```

I investigate the application or framework behavior rather than hiding every failure behind a large retry count.

#### 12. How do you handle Actions, frames and multiple windows/tabs?

**Answer:**

I store the parent window handle, trigger the new tab/window, wait for a new handle, and switch explicitly.

```java
String parent = driver.getWindowHandle();
openLink.click();
wait.until(d -> d.getWindowHandles().size() > 1);
for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(parent)) {
        driver.switchTo().window(handle);
        break;
    }
}
// validate, close child
window.close();
driver.switchTo().window(parent);

```

I close the child before returning to the parent and verify both the handle count and application state.

#### 13. Explain Selenium Grid 4 and parallel execution.

**Answer:**

I use `ThreadLocal<WebDriver>`, `ThreadLocal<TestData>`, and isolated browser contexts or workers to prevent test leakage. Shared mutable objects should be avoided.

```java
private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
void setDriver(WebDriver driver) { DRIVER.set(driver); }
WebDriver getDriver() { return DRIVER.get(); }
void removeDriver() {
    if (DRIVER.get() != null) DRIVER.get().quit();
    DRIVER.remove();
}

```

I remove each thread-local value in teardown, verify reports and shared counters are thread-safe, and keep credentials/configuration immutable.

#### 14. How do you investigate intermittent Selenium failures? TestNG

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 15. How do you manage test data, flaky tests and framework failures?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

<a id="capgemini-automation-and-framework"></a>

### 3. Automation and Framework - 5 Questions

#### 1. How do you optimize parallel execution and worker isolation?

**Answer:**

I use `ThreadLocal<WebDriver>`, `ThreadLocal<TestData>`, and isolated browser contexts or workers to prevent test leakage. Shared mutable objects should be avoided.

```java
private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
void setDriver(WebDriver driver) { DRIVER.set(driver); }
WebDriver getDriver() { return DRIVER.get(); }
void removeDriver() {
    if (DRIVER.get() != null) DRIVER.get().quit();
    DRIVER.remove();
}

```

I remove each thread-local value in teardown, verify reports and shared counters are thread-safe, and keep credentials/configuration immutable.

#### 2. How do you implement DataProvider with parallel execution?

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 3. Explain Feature files, Gherkin and step definitions.

**Answer:**

I wait for the file control or download event, use `sendKeys` or Playwright `setInputFiles` for standard file inputs, and use browser download APIs or AWT/Robot only when a native control is unavoidable.

I verify file name, format, size, content, and cleanup location. For non-file-type controls, I inspect the JavaScript input handler and trigger the real file-control behavior only if the application contract allows it.

#### 4. How do hooks, tags, Scenario Outline and parallel execution work? Coding + Scenario-Based

**Answer:**

I use `ThreadLocal<WebDriver>`, `ThreadLocal<TestData>`, and isolated browser contexts or workers to prevent test leakage. Shared mutable objects should be avoided.

```java
private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
void setDriver(WebDriver driver) { DRIVER.set(driver); }
WebDriver getDriver() { return DRIVER.get(); }
void removeDriver() {
    if (DRIVER.get() != null) DRIVER.get().quit();
    DRIVER.remove();
}

```

I remove each thread-local value in teardown, verify reports and shared counters are thread-safe, and keep credentials/configuration immutable.

#### 5. Tests pass locally but fail in Jenkins. How do you investigate?

**Answer:**

I use Jenkins or CI/CD to turn automation into a repeatable build-quality gate. A pipeline normally checks out code, resolves dependencies, starts or selects the grid, runs the test suite, generates reports, archives evidence, and publishes pass/fail status.

**Typical Jenkins steps:**

1. Checkout branch and dependencies.
2. Run Java/TestNG or Playwright tests in isolated workers.
3. Capture screenshots, traces, logs, and reports on failure.
4. Upload artifacts and publish Extent/Allure or CI-native results.
5. Fail or warn based on an agreed threshold.

For cloud grids, I pass browser/platform credentials securely and do not hardcode credentials in the pipeline or source code.

<a id="capgemini-api-testing"></a>

### 4. API Testing - 8 Questions

#### 1. How do you implement API testing using Playwright?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 2. How do listeners and retry analyzers improve framework reliability? API Testing + REST Assured

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 3. How do you automate REST APIs using Rest Assured?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 4. Explain HTTP methods, status codes and authentication.

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 5. How do you validate headers, response bodies and JSON paths?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 6. Explain serialization, deserialization and JSON schema validation.

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 7. How would you design a reusable Rest Assured framework?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 8. How do you debug API failures across environments? Cucumber

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

<a id="capgemini-others"></a>

### 5. Others - 4 Questions

#### 1. How does auto-waiting work, and when would you use explicit waits?

**Answer:**

I prefer explicit waits for known UI conditions. An implicit wait is a global setting applied to element lookup, while an explicit wait evaluates a specific condition for a given timeout. Fluent wait adds polling and ignored-exception configuration.

```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(20));
wait.pollingEvery(Duration.ofMillis(500))
    .ignoring(NoSuchElementException.class)
    .until(ExpectedConditions.visibilityOfElementLocated(By.id("status")));

```

I avoid mixing implicit and explicit waits in the same framework because their timeout interactions can be unpredictable. Page-specific conditions are more readable and debuggable.

#### 2. How do you debug failures using Trace Viewer?

**Answer:**

I capture failure evidence from a TestNG listener or Playwright/Selenium hook, because evidence should be collected independently of individual test success.

```java
TakesScreenshot screenshot = (TakesScreenshot) driver;
byte[] image = screenshot.getScreenshotAs(OutputType.BYTES);

```

For a single element, Selenium 4 supports `element.getScreenshotAs(OutputType.BYTES)`. Playwright can capture a full page or element screenshot. I attach evidence to Extent/Allure and archive it in Jenkins/CI.

#### 3. Implicit vs Explicit vs Fluent Wait: practical differences?

**Answer:**

I prefer explicit waits for known UI conditions. An implicit wait is a global setting applied to element lookup, while an explicit wait evaluates a specific condition for a given timeout. Fluent wait adds polling and ignored-exception configuration.

```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(20));
wait.pollingEvery(Duration.ofMillis(500))
    .ignoring(NoSuchElementException.class)
    .until(ExpectedConditions.visibilityOfElementLocated(By.id("status")));

```

I avoid mixing implicit and explicit waits in the same framework because their timeout interactions can be unpredictable. Page-specific conditions are more readable and debuggable.

#### 4. Explain groups, dependencies and execution priorities.

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

<a id="hcltech"></a>

## HCLTech - 31 Questions

<a id="hcltech-java"></a>

### 1. Java - 1 Question

#### 1. Where do Streams and exception handling improve test automation code?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

<a id="hcltech-selenium"></a>

### 2. Selenium - 15 Questions

#### 1. HCLTech QA Automation / Sr QA Automation / SDET Playwright + TypeScript

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 2. Explain Playwright architecture and its execution model.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 3. How do TypeScript types improve automation framework reliability?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 4. How do you design stable Playwright locators for dynamic UIs?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 5. How would you design reusable Playwright fixtures?

**Answer:**

I start with requirements and then define the framework around stable layers: configuration, page/API objects, test data, utilities, runners, reporting, and CI. I select tools based on application technology and team capability rather than using every available library.

For scalability I apply POM, Factory/Builder for object creation, Singleton only for stateless or shared configuration, interfaces for interchangeable implementations, ThreadLocal for parallel state, and clear package conventions. I include cleanup, logging, retries, and reporting in the foundation rather than adding them as later patches.

#### 6. When and why would you use isolated browser contexts?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 7. How do you safely run Playwright tests in parallel?

**Answer:**

I use `ThreadLocal<WebDriver>`, `ThreadLocal<TestData>`, and isolated browser contexts or workers to prevent test leakage. Shared mutable objects should be avoided.

```java
private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
void setDriver(WebDriver driver) { DRIVER.set(driver); }
WebDriver getDriver() { return DRIVER.get(); }
void removeDriver() {
    if (DRIVER.get() != null) DRIVER.get().quit();
    DRIVER.remove();
}

```

I remove each thread-local value in teardown, verify reports and shared counters are thread-safe, and keep credentials/configuration immutable.

#### 8. How do you diagnose flaky tests using screenshots, videos and traces? Java

**Answer:**

I capture failure evidence from a TestNG listener or Playwright/Selenium hook, because evidence should be collected independently of individual test success.

```java
TakesScreenshot screenshot = (TakesScreenshot) driver;
byte[] image = screenshot.getScreenshotAs(OutputType.BYTES);

```

For a single element, Selenium 4 supports `element.getScreenshotAs(OutputType.BYTES)`. Playwright can capture a full page or element screenshot. I attach evidence to Extent/Allure and archive it in Jenkins/CI.

#### 9. Which Java 8-21 features have you used in automation frameworks?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 10. How do OOP principles and Collections influence framework design?

**Answer:**

In our automation framework, I use collections for test data and in-memory lookup, HashMap for key/value data, ArrayList for ordered dynamic records, and HashSet for unique values. ArrayList grows dynamically, while a Java array has a fixed size.

**Project example:**

```java
Map<String, String> credentials = new HashMap<>();
credentials.put("username", "qa-user");
List<String> results = new ArrayList<>();
Set<String> browsers = new HashSet<>(Arrays.asList("chrome", "edge"));

```

StringBuilder is preferred for high-volume string mutation in loops because it is not synchronized. StringBuffer is synchronized and slower; String is immutable and safe for reuse and HashMap keys.

#### 11. How have you handled multithreading in parallel test execution? Selenium

**Answer:**

I use `ThreadLocal<WebDriver>`, `ThreadLocal<TestData>`, and isolated browser contexts or workers to prevent test leakage. Shared mutable objects should be avoided.

```java
private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
void setDriver(WebDriver driver) { DRIVER.set(driver); }
WebDriver getDriver() { return DRIVER.get(); }
void removeDriver() {
    if (DRIVER.get() != null) DRIVER.get().quit();
    DRIVER.remove();
}

```

I remove each thread-local value in teardown, verify reports and shared counters are thread-safe, and keep credentials/configuration immutable.

#### 12. What Selenium 4 capabilities have improved your automation framework?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 13. How do you automate Actions, frames and multiple windows/tabs?

**Answer:**

I store the parent window handle, trigger the new tab/window, wait for a new handle, and switch explicitly.

```java
String parent = driver.getWindowHandle();
openLink.click();
wait.until(d -> d.getWindowHandles().size() > 1);
for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(parent)) {
        driver.switchTo().window(handle);
        break;
    }
}
// validate, close child
window.close();
driver.switchTo().window(parent);

```

I close the child before returning to the parent and verify both the handle count and application state.

#### 14. How would you design Selenium Grid for parallel execution?

**Answer:**

I use `ThreadLocal<WebDriver>`, `ThreadLocal<TestData>`, and isolated browser contexts or workers to prevent test leakage. Shared mutable objects should be avoided.

```java
private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
void setDriver(WebDriver driver) { DRIVER.set(driver); }
WebDriver getDriver() { return DRIVER.get(); }
void removeDriver() {
    if (DRIVER.get() != null) DRIVER.get().quit();
    DRIVER.remove();
}

```

I remove each thread-local value in teardown, verify reports and shared counters are thread-safe, and keep credentials/configuration immutable.

#### 15. How do you investigate and reduce Selenium flaky tests? TestNG

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

<a id="hcltech-automation-and-framework"></a>

### 3. Automation and Framework - 3 Questions

#### 1. How do you design DataProviders for scalable test data?

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 2. How do groups, listeners, retry logic and dependencies work together?

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 3. How do Feature files, Gherkin, step definitions, hooks and tags work together?

**Answer:**

I wait for the file control or download event, use `sendKeys` or Playwright `setInputFiles` for standard file inputs, and use browser download APIs or AWT/Robot only when a native control is unavoidable.

I verify file name, format, size, content, and cleanup location. For non-file-type controls, I inspect the JavaScript input handler and trigger the real file-control behavior only if the application contract allows it.

<a id="hcltech-api-testing"></a>

### 4. API Testing - 7 Questions

#### 1. How do you structure API tests using Playwright?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 2. How would you configure safe parallel execution in TestNG? API Testing + REST Assured

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 3. How would you build REST API automation for CRUD workflows?

**Answer:**

I move stable behavior checks to API tests and keep only essential UI journeys in the browser suite. I identify the readiness of each service and use mocks or contract tests for unavailable UI/API dependencies while preserving end-to-end validation for stable environments.

The framework shares configuration, authentication, data, reporting, and cleanup utilities across UI and API layers rather than maintaining two disconnected frameworks.

#### 4. How do you validate HTTP methods, status codes and authentication?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 5. How do you validate complex JSON responses and nested fields?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 6. How would you design a reusable Rest Assured framework?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 7. How do you debug API failures across logs, payloads and environments? Cucumber

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

<a id="hcltech-others"></a>

### 5. Others - 5 Questions

#### 1. Explain auto-waiting and when explicit waits are justified.

**Answer:**

I prefer explicit waits for known UI conditions. An implicit wait is a global setting applied to element lookup, while an explicit wait evaluates a specific condition for a given timeout. Fluent wait adds polling and ignored-exception configuration.

```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(20));
wait.pollingEvery(Duration.ofMillis(500))
    .ignoring(NoSuchElementException.class)
    .until(ExpectedConditions.visibilityOfElementLocated(By.id("status")));

```

I avoid mixing implicit and explicit waits in the same framework because their timeout interactions can be unpredictable. Page-specific conditions are more readable and debuggable.

#### 2. How do you use Trace Viewer to debug failures?

**Answer:**

I capture failure evidence from a TestNG listener or Playwright/Selenium hook, because evidence should be collected independently of individual test success.

```java
TakesScreenshot screenshot = (TakesScreenshot) driver;
byte[] image = screenshot.getScreenshotAs(OutputType.BYTES);

```

For a single element, Selenium 4 supports `element.getScreenshotAs(OutputType.BYTES)`. Playwright can capture a full page or element screenshot. I attach evidence to Extent/Allure and archive it in Jenkins/CI.

#### 3. How do you handle dynamic elements and synchronization reliably?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 4. When would you use implicit, explicit and fluent waits?

**Answer:**

I prefer explicit waits for known UI conditions. An implicit wait is a global setting applied to element lookup, while an explicit wait evaluates a specific condition for a given timeout. Fluent wait adds polling and ignored-exception configuration.

```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(20));
wait.pollingEvery(Duration.ofMillis(500))
    .ignoring(NoSuchElementException.class)
    .until(ExpectedConditions.visibilityOfElementLocated(By.id("status")));

```

I avoid mixing implicit and explicit waits in the same framework because their timeout interactions can be unpredictable. Page-specific conditions are more readable and debuggable.

#### 5. Explain serialization, deserialization and schema validation.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

<a id="deloitte"></a>

## Deloitte - 14 Questions

<a id="deloitte-selenium"></a>

### 2. Selenium - 1 Question

#### 1. How would you handle pop-up windows or alert boxes in your automation script?

**Answer:**

For Selenium alerts, I switch to `Alert` and accept or dismiss after verifying the message. For Playwright dialogs, I register the `dialog` listener before the action that opens it.

```java
Alert alert = wait.until(ExpectedConditions.alertIsPresent());
String message = alert.getText();
alert.accept();

```

I validate the resulting UI state and return to the original context. Popup windows are handled with window handles, while authentication dialogs require browser credentials or a Basic Auth context depending on the framework.

<a id="deloitte-others"></a>

### 5. Others - 13 Questions

#### 1. Deloitte Scenario-based QA

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 2. You are asked to automate a functionality that is not yet fully developed. How do you handle this?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 3. If a test fails, what will be your next step?

**Answer:**

I reproduce the issue, collect logs and evidence, isolate application versus environment/data factors, compare expected and actual behavior, and document the exact reproduction steps.

If a developer disagrees, I show the requirement or acceptance criteria, severity/priority impact, test evidence, and customer/business consequence. I keep the discussion technical and avoid insisting that every implementation detail is a defect. After resolution, I document the RCA and add a regression check or monitoring where appropriate.

#### 4. If the application has minor changes, what would be your approach to modifying the automation scripts?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 5. How would you automate login functionality for a website?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 6. How would you automate a scenario where you need to check if an email is sent after a user registration?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 7. If a scenario takes a long time to execute, would you prefer manual or automation testing?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 8. How would you validate the contents of a downloaded file after clicking a button on a webpage?

**Answer:**

I wait for the file control or download event, use `sendKeys` or Playwright `setInputFiles` for standard file inputs, and use browser download APIs or AWT/Robot only when a native control is unavoidable.

I verify file name, format, size, content, and cleanup location. For non-file-type controls, I inspect the JavaScript input handler and trigger the real file-control behavior only if the application contract allows it.

#### 9. How would you verify a specific color, font, and position of an element on a webpage?

**Answer:**

I use CSS properties or bounding-box APIs for visual checks, and `scrollIntoView` or JavaScript for scrolling/hover scenarios.

```java
String color = element.getCssValue("color");
Rectangle box = element.getRect();
new Actions(driver).moveToElement(element).perform();

```

For tooltip text, I wait for the tooltip to become visible and verify both text and position. Browser-based visual comparison is better for pixel-level regressions; functional Selenium checks are suitable for individual CSS properties.

#### 10. How would you verify that a user can scroll down a webpage until the footer section is visible?

**Answer:**

I use CSS properties or bounding-box APIs for visual checks, and `scrollIntoView` or JavaScript for scrolling/hover scenarios.

```java
String color = element.getCssValue("color");
Rectangle box = element.getRect();
new Actions(driver).moveToElement(element).perform();

```

For tooltip text, I wait for the tooltip to become visible and verify both text and position. Browser-based visual comparison is better for pixel-level regressions; functional Selenium checks are suitable for individual CSS properties.

#### 11. You've been asked to automate a legacy application. What is your approach?

**Answer:**

For a legacy application I begin with a stability and risk assessment: critical flows, available stable locators, authentication, browser compatibility, environment dependencies, and existing manual coverage.

I introduce a thin POM/fixture wrapper, wait-based synchronization, and limited initial smoke coverage. I then automate high-risk stable flows, record gaps, and improve locators or test hooks with the development team instead of rewriting the entire framework at once.

#### 12. A script you wrote was working fine yesterday but is failing today. How do you troubleshoot?

**Answer:**

I reproduce the issue, collect logs and evidence, isolate application versus environment/data factors, compare expected and actual behavior, and document the exact reproduction steps.

If a developer disagrees, I show the requirement or acceptance criteria, severity/priority impact, test evidence, and customer/business consequence. I keep the discussion technical and avoid insisting that every implementation detail is a defect. After resolution, I document the RCA and add a regression check or monitoring where appropriate.

#### 13. Your automation scripts are running slowly. How can you improve the speed?

**Answer:**

I profile the suite first and reduce fixed waits, redundant setup, repeated login/API calls, long UI sequences, and serial external dependencies. Then I split P1/P2 smoke tests, parallelize independent classes/workers, use Selenium/Playwright grids, and shift stable checks to API or database layers.

I also remove duplicate coverage, split long end-to-end scenarios, keep data isolated, cache only safe setup, and publish per-test duration trends so slow tests remain visible.

<a id="mphasis"></a>

## Mphasis - 22 Questions

<a id="mphasis-java"></a>

### 1. Java - 2 Questions

#### 1. Practical usage of StringBuffer. Round 2

**Answer:**

In our automation framework, I use collections for test data and in-memory lookup, HashMap for key/value data, ArrayList for ordered dynamic records, and HashSet for unique values. ArrayList grows dynamically, while a Java array has a fixed size.

**Project example:**

```java
Map<String, String> credentials = new HashMap<>();
credentials.put("username", "qa-user");
List<String> results = new ArrayList<>();
Set<String> browsers = new HashSet<>(Arrays.asList("chrome", "edge"));

```

StringBuilder is preferred for high-volume string mutation in loops because it is not synchronized. StringBuffer is synchronized and slower; String is immutable and safe for reuse and HashMap keys.

#### 2. key = fruit, value = apple; key = fruit, value = mango. Using any collection, how to print the values? . (Ans: MultiMap)

**Answer:**

In our automation framework, I use collections for test data and in-memory lookup, HashMap for key/value data, ArrayList for ordered dynamic records, and HashSet for unique values. ArrayList grows dynamically, while a Java array has a fixed size.

**Project example:**

```java
Map<String, String> credentials = new HashMap<>();
credentials.put("username", "qa-user");
List<String> results = new ArrayList<>();
Set<String> browsers = new HashSet<>(Arrays.asList("chrome", "edge"));

```

StringBuilder is preferred for high-volume string mutation in loops because it is not synchronized. StringBuffer is synchronized and slower; String is immutable and safe for reuse and HashMap keys.

<a id="mphasis-selenium"></a>

### 2. Selenium - 3 Questions

#### 1. Complete framework explanation and its tools.

**Answer:**

Use [Project framework](#experience-framework). Then explain the role of each layer with a real example: page/API objects, test data, utilities, runners, reporting, CI integration, and cleanup.

#### 2. Framework code for login.

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 3. Explain the priorities of the locators you applied in your project. How do you decide?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

<a id="mphasis-automation-and-framework"></a>

### 3. Automation and Framework - 1 Question

#### 1. Explain TestNG in detail.

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

<a id="mphasis-api-testing"></a>

### 4. API Testing - 4 Questions

#### 1. String a = "I Love Java" -> Output: Java Love I

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 2. String a = "I Love Java" -> Output: avaJ evoL I

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 3. String a = "abc-2019" -> Output: [abc] [2019]

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 4. String name = "Madhu"; name.toUpperCase(); System.out.println("name"); What is the output?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

<a id="mphasis-others"></a>

### 5. Others - 12 Questions

#### 1. Mphasis QA (6+ Years) Round 1

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 2. Code to read data from Excel and send it to the UI (username, password fields).

**Answer:**

I wait for the file control or download event, use `sendKeys` or Playwright `setInputFiles` for standard file inputs, and use browser download APIs or AWT/Robot only when a native control is unavoidable.

I verify file name, format, size, content, and cleanup location. For non-file-type controls, I inspect the JavaScript input handler and trigger the real file-control behavior only if the application contract allows it.

#### 3. Test1 has methods that execute only if Test2 executes. How to approach?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 4. How to rerun failed test cases?

**Answer:**

I reproduce the issue, collect logs and evidence, isolate application versus environment/data factors, compare expected and actual behavior, and document the exact reproduction steps.

If a developer disagrees, I show the requirement or acceptance criteria, severity/priority impact, test evidence, and customer/business consequence. I keep the discussion technical and avoid insisting that every implementation detail is a defect. After resolution, I document the RCA and add a regression check or monitoring where appropriate.

#### 5. Explain how you approach the testing process on day 1 of the sprint.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 6. Which priority test suites do you run in automation: all P1, P2, P3 suites?

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 7. Explain regression testing with respect to manual and automation testing.

**Answer:**

- Smoke testing verifies the critical build paths are usable after deployment.
- Sanity testing validates a focused change or defect fix.
- Regression testing verifies that existing behavior remains unchanged.

In automation, smoke suites are usually small and fast, sanity suites are targeted to changed areas, and regression suites include P1/P2 scenarios with stable test data and environment isolation.

#### 8. Explain smoke vs sanity in detail.

**Answer:**

- Smoke testing verifies the critical build paths are usable after deployment.
- Sanity testing validates a focused change or defect fix.
- Regression testing verifies that existing behavior remains unchanged.

In automation, smoke suites are usually small and fast, sanity suites are targeted to changed areas, and regression suites include P1/P2 scenarios with stable test data and environment isolation.

#### 9. throw vs throws.

**Answer:**

`throw` explicitly throws an exception object; `throws` declares exceptions that a method may propagate to callers. I add context to exceptions where useful and prefer checked exceptions only when the caller can realistically recover.

#### 10. Importance of finally.

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

#### 11. What is finalize?

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

#### 12. Why is final needed?

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

<a id="epam"></a>

## EPAM - 18 Questions

<a id="epam-api-testing"></a>

### 4. API Testing - 18 Questions

#### 1. EPAM API Testing

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 2. How to send a GET request and validate status code using Rest Assured?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 3. Write a POST request code to create a new user in Rest Assured.

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 4. How to validate a JSON response field in Rest Assured?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 5. Write code to add headers in a Rest Assured request.

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 6. How to validate response time in an API request?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 7. Write code to verify if a response contains a particular JSON field.

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 8. How to send a PUT request using Rest Assured?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 9. How to handle pagination in an API request?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 10. How to verify a JSON array size in a response?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 11. Write code to extract specific data from a JSON response in Rest Assured.

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 12. How to send a DELETE request using Rest Assured?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 13. How to validate a specific header in an API response?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 14. How to handle query parameters in Rest Assured?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 15. How to handle basic authentication in an API request using Rest Assured?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 16. How to send a PATCH request to update partial data in Rest Assured?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 17. How to add multiple query parameters in a single request?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 18. How to check if a response JSON path returns a non-null value?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

<a id="accenture"></a>

## Accenture - 22 Questions

<a id="accenture-selenium"></a>

### 2. Selenium - 15 Questions

#### 1. Describe the automation framework you have used in your project.

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 2. Explain the structure of your automation framework with an example.

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 3. Difference between a single slash (/) and a double slash (//) in XPath?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 4. How do you handle alerts in Selenium?

**Answer:**

For Selenium alerts, I switch to `Alert` and accept or dismiss after verifying the message. For Playwright dialogs, I register the `dialog` listener before the action that opens it.

```java
Alert alert = wait.until(ExpectedConditions.alertIsPresent());
String message = alert.getText();
alert.accept();

```

I validate the resulting UI state and return to the original context. Popup windows are handled with window handles, while authentication dialogs require browser credentials or a Basic Auth context depending on the framework.

#### 5. How do you handle file upload buttons (browse buttons) in Selenium?

**Answer:**

I wait for the file control or download event, use `sendKeys` or Playwright `setInputFiles` for standard file inputs, and use browser download APIs or AWT/Robot only when a native control is unavoidable.

I verify file name, format, size, content, and cleanup location. For non-file-type controls, I inspect the JavaScript input handler and trigger the real file-control behavior only if the application contract allows it.

#### 6. What is polymorphism, and how is it applied in Selenium?

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

#### 7. What is method overloading, and in what scenarios do you use it in Selenium? Client Interview

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 8. Which automation framework are you using? Provide details.

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 9. What is the Page Object Model (POM), and why is the object repository used in POM?

**Answer:**

Use [Explain POM](#experience-pom). Emphasize private locators, reusable page methods, BasePage utilities, constructor initialization, and separation of test logic from UI interaction.

#### 10. Explain the purpose of the Robot class in Selenium.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 11. How do you launch Internet Explorer in Selenium WebDriver?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 12. How do you use the Select class for handling dropdowns?

**Answer:**

For an HTML `<select>`, I use Selenium `Select` or Playwright `selectOption`. For custom dropdowns, I wait for the option list, select the visible/unique label, and verify the displayed value or resulting state.

```java
new Select(driver.findElement(By.id("country"))).selectByVisibleText("India");

```

I avoid selecting by a position unless the requirements explicitly depend on order, and I validate that the choice was applied.

#### 13. How do you work with frames in Selenium? How many ways can you pass values to frames?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 14. Explain the use of XPath and sibling elements in XPath.

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 15. Difference between implicit wait and explicit wait in Selenium? Provide the syntax.

**Answer:**

I prefer explicit waits for known UI conditions. An implicit wait is a global setting applied to element lookup, while an explicit wait evaluates a specific condition for a given timeout. Fluent wait adds polling and ignored-exception configuration.

```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(20));
wait.pollingEvery(Duration.ofMillis(500))
    .ignoring(NoSuchElementException.class)
    .until(ExpectedConditions.visibilityOfElementLocated(By.id("status")));

```

I avoid mixing implicit and explicit waits in the same framework because their timeout interactions can be unpredictable. Page-specific conditions are more readable and debuggable.

<a id="accenture-automation-and-framework"></a>

### 3. Automation and Framework - 2 Questions

#### 1. What are the different TestNG annotations, and what is their execution order?

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 2. Explain Jenkins and its role in automation testing.

**Answer:**

I use Jenkins or CI/CD to turn automation into a repeatable build-quality gate. A pipeline normally checks out code, resolves dependencies, starts or selects the grid, runs the test suite, generates reports, archives evidence, and publishes pass/fail status.

**Typical Jenkins steps:**

1. Checkout branch and dependencies.
2. Run Java/TestNG or Playwright tests in isolated workers.
3. Capture screenshots, traces, logs, and reports on failure.
4. Upload artifacts and publish Extent/Allure or CI-native results.
5. Fail or warn based on an agreed threshold.

For cloud grids, I pass browser/platform credentials securely and do not hardcode credentials in the pipeline or source code.

<a id="accenture-others"></a>

### 5. Others - 5 Questions

#### 1. Accenture QA Automation Technical Interview

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 2. Introduce yourself and share details about your professional background.

**Answer:**

Use [Tell me about yourself](#experience-introduction). In the interview, add the two or three tools most relevant to this company and briefly state how you contributed to UI, API, and batch testing.

#### 3. How would you add new fields to the object repository?

**Answer:**

Use [Explain POM](#experience-pom). Emphasize private locators, reusable page methods, BasePage utilities, constructor initialization, and separation of test logic from UI interaction.

#### 4. Describe your current project and explain its main components.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 5. Why is Page Factory used in object repositories?

**Answer:**

Use [PageFactory](#experience-pagefactory). Explain that `PageFactory.initElements(driver, this)` initializes `@FindBy` fields and that lazy proxy initialization does not replace explicit waits.

<a id="barclays"></a>

## Barclays - 24 Questions

<a id="barclays-java"></a>

### 1. Java - 1 Question

#### 1. Use of final, static, and this keywords in Java?

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

<a id="barclays-selenium"></a>

### 2. Selenium - 11 Questions

#### 1. Barclays QA Automation Round 1: Core Java & Selenium

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 2. How do you handle dynamic web elements in Selenium?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 3. Explain different types of waits used in Selenium.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 4. Difference between XPath and CSS Selector?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 5. How do you handle multiple windows/tabs in Selenium?

**Answer:**

I store the parent window handle, trigger the new tab/window, wait for a new handle, and switch explicitly.

```java
String parent = driver.getWindowHandle();
openLink.click();
wait.until(d -> d.getWindowHandles().size() > 1);
for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(parent)) {
        driver.switchTo().window(handle);
        break;
    }
}
// validate, close child
window.close();
driver.switchTo().window(parent);

```

I close the child before returning to the parent and verify both the handle count and application state.

#### 6. How do you design a Page Object Model (POM) framework?

**Answer:**

Use [Explain POM](#experience-pom). Emphasize private locators, reusable page methods, BasePage utilities, constructor initialization, and separation of test logic from UI interaction.

#### 7. Explain Collection Framework. Where have you used HashMap or ArrayList in your automation?

**Answer:**

In our automation framework, I use collections for test data and in-memory lookup, HashMap for key/value data, ArrayList for ordered dynamic records, and HashSet for unique values. ArrayList grows dynamically, while a Java array has a fixed size.

**Project example:**

```java
Map<String, String> credentials = new HashMap<>();
credentials.put("username", "qa-user");
List<String> results = new ArrayList<>();
Set<String> browsers = new HashSet<>(Arrays.asList("chrome", "edge"));

```

StringBuilder is preferred for high-volume string mutation in loops because it is not synchronized. StringBuffer is synchronized and slower; String is immutable and safe for reuse and HashMap keys.

#### 8. How do you handle exceptions in Selenium scripts?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 9. Your approach to data-driven testing using TestNG or Excel? Round 2: Framework & Advanced Concepts

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 10. Walk me through your automation framework architecture.

**Answer:**

Use [Project framework](#experience-framework). Then explain the role of each layer with a real example: page/API objects, test data, utilities, runners, reporting, CI integration, and cleanup.

#### 11. Have you worked with parallel execution or cross-browser testing tools? Round 3: Managerial + HR

**Answer:**

I use `ThreadLocal<WebDriver>`, `ThreadLocal<TestData>`, and isolated browser contexts or workers to prevent test leakage. Shared mutable objects should be avoided.

```java
private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
void setDriver(WebDriver driver) { DRIVER.set(driver); }
WebDriver getDriver() { return DRIVER.get(); }
void removeDriver() {
    if (DRIVER.get() != null) DRIVER.get().quit();
    DRIVER.remove();
}

```

I remove each thread-local value in teardown, verify reports and shared counters are thread-safe, and keep credentials/configuration immutable.

<a id="barclays-automation-and-framework"></a>

### 3. Automation and Framework - 3 Questions

#### 1. How do you manage test data and environment configurations?

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 2. How do you handle failed test cases in Jenkins or CI/CD pipelines?

**Answer:**

I use Jenkins or CI/CD to turn automation into a repeatable build-quality gate. A pipeline normally checks out code, resolves dependencies, starts or selects the grid, runs the test suite, generates reports, archives evidence, and publishes pass/fail status.

**Typical Jenkins steps:**

1. Checkout branch and dependencies.
2. Run Java/TestNG or Playwright tests in isolated workers.
3. Capture screenshots, traces, logs, and reports on failure.
4. Upload artifacts and publish Extent/Allure or CI-native results.
5. Fail or warn based on an agreed threshold.

For cloud grids, I pass browser/platform credentials securely and do not hardcode credentials in the pipeline or source code.

#### 3. Explain your Git branching strategy or version control workflow.

**Answer:**

I use a short-lived feature branch and keep commits focused. The normal workflow is fetch, create/update the branch, commit changes, pull or rebase carefully, push, and raise a pull request.

- `git stash` temporarily stores uncommitted work.
- `git cherry-pick` applies one commit onto another branch.
- `git fetch` downloads remote metadata; `git pull` fetches and merges or rebases.
- `git clone` creates a local repository from a remote.

I resolve rebase conflicts file by file, run tests, and use `git add` before continuing. I do not use force-push on a shared branch.

<a id="barclays-api-testing"></a>

### 4. API Testing - 1 Question

#### 1. How do you integrate API testing in your automation framework?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

<a id="barclays-others"></a>

### 5. Others - 8 Questions

#### 1. Differences between findElement() and findElements()?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 2. Best practices to make automation scripts more maintainable?

**Answer:**

I start with requirements and then define the framework around stable layers: configuration, page/API objects, test data, utilities, runners, reporting, and CI. I select tools based on application technology and team capability rather than using every available library.

For scalability I apply POM, Factory/Builder for object creation, Singleton only for stateless or shared configuration, interfaces for interchangeable implementations, ThreadLocal for parallel state, and clear package conventions. I include cleanup, logging, retries, and reporting in the foundation rather than adding them as later patches.

#### 3. Your strategy for flaky test handling?

**Answer:**

I first reproduce and isolate the failure, then compare browser version, environment, test data, timing, network, and CI infrastructure. I collect screenshots, traces, browser console logs, API responses, and framework logs.

**Triage sequence:**

1. Confirm that the failure is repeatable.
2. Check if it is tied to a browser/worker/environment.
3. Replace fixed sleeps with explicit conditions.
4. Stabilize locators and isolate test data.
5. Verify API/database dependencies and cleanup.
6. Re-run the exact worker count used in CI.

I remove bounded retries only after confirming a stable fix. Retrying without investigation can hide genuine defects and make the suite unreliable.

#### 4. How do you decide which test cases to automate?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 5. Common challenges you faced in automation and how you resolved them?

**Answer:**

I prioritize high-risk P1 scenarios, confirm dependencies and estimates, distribute work according to capability, maintain a visible blocker list, and automate the smallest stable increment. I communicate early when scope exceeds capacity rather than hiding delay.

For a deadline or conflict, I use objective evidence, test impact, and agreed priority to make a decision. I protect test quality and escalate unresolved product/data/environment risks.

#### 6. Tell me about a time you identified a critical bug through automation.

**Answer:**

I combine traceability, automation pass rate, defect escape data, critical-path coverage, suite stability, and execution duration. Metrics are reported by change area rather than only as a total percentage.

When a defect escapes, I reproduce it, add a focused regression test, confirm the original suite gap, and update the risk/coverage matrix. A high pass count is useful only if tests are meaningful and stable.

#### 7. How do you ensure test coverage and quality metrics?

**Answer:**

I combine traceability, automation pass rate, defect escape data, critical-path coverage, suite stability, and execution duration. Metrics are reported by change area rather than only as a total percentage.

When a defect escapes, I reproduce it, add a focused regression test, confirm the original suite gap, and update the risk/coverage matrix. A high pass count is useful only if tests are meaningful and stable.

#### 8. Describe a challenging situation with developers or deadlines and how you handled it.

**Answer:**

I prioritize high-risk P1 scenarios, confirm dependencies and estimates, distribute work according to capability, maintain a visible blocker list, and automate the smallest stable increment. I communicate early when scope exceeds capacity rather than hiding delay.

For a deadline or conflict, I use objective evidence, test impact, and agreed priority to make a decision. I protect test quality and escalate unresolved product/data/environment risks.

<a id="honeywell-technologies"></a>

## Honeywell Technologies - 28 Questions

<a id="honeywell-technologies-selenium"></a>

### 2. Selenium - 5 Questions

#### 1. Explain the automation framework you worked on in your recent project.

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 2. Was the framework already available, or were you involved in designing it from scratch?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 3. What type of framework did you use: Data Driven, Hybrid, BDD, or POM?

**Answer:**

Use [Explain POM](#experience-pom). Emphasize private locators, reusable page methods, BasePage utilities, constructor initialization, and separation of test logic from UI interaction.

#### 4. Why did your team choose that framework structure?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 5. Where do you store environment-specific values in your framework?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

<a id="honeywell-technologies-automation-and-framework"></a>

### 3. Automation and Framework - 1 Question

#### 1. A test passes locally but fails in Jenkins. How would you debug it?

**Answer:**

I use Jenkins or CI/CD to turn automation into a repeatable build-quality gate. A pipeline normally checks out code, resolves dependencies, starts or selects the grid, runs the test suite, generates reports, archives evidence, and publishes pass/fail status.

**Typical Jenkins steps:**

1. Checkout branch and dependencies.
2. Run Java/TestNG or Playwright tests in isolated workers.
3. Capture screenshots, traces, logs, and reports on failure.
4. Upload artifacts and publish Extent/Allure or CI-native results.
5. Fail or warn based on an agreed threshold.

For cloud grids, I pass browser/platform credentials securely and do not hardcode credentials in the pipeline or source code.

<a id="honeywell-technologies-api-testing"></a>

### 4. API Testing - 13 Questions

#### 1. Honeywell Technologies QA - API Tester Round 1: Technical

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 2. What are the main components of an API request?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 3. Which HTTP methods have you worked with?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 4. What authentication methods have you used in API testing?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 5. How do you validate API responses?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 6. How do you compare API response data with database data?

**Answer:**

I use JDBC try-with-resources, a parameterized `PreparedStatement`, and a `ResultSet`. This prevents SQL injection and ensures connection resources close after success or failure.

```java
try (Connection con = DriverManager.getConnection(url, user, password);
     PreparedStatement ps = con.prepareStatement(
         "SELECT COUNT(*) FROM employees WHERE department = ?")) {
    ps.setString(1, "QA");
    try (ResultSet rs = ps.executeQuery()) {
        rs.next();
        assertEquals(10, rs.getInt(1));
    }
}

```

For cleanup, I seed only isolated test records, track created IDs, and remove them in `@After*` hooks or a finally block. I never leave test data that can affect later suites.

#### 7. How do you handle 50+ APIs efficiently in Postman?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 8. How do you manage different environments like QA, UAT, and Production in Postman?

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 9. How do you avoid hardcoding values in API requests?

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 10. Explain API chaining with an example.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 11. How would you perform a sequence like GET -> POST -> PUT in automation?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 12. How do you separate UI and API tests in the same framework?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 13. Write a program to reverse a string without using built-in functions. Handle irregular spaces. Example . input: "B a n g a l o r e"

**Answer:**

**Normal approach:**

```java
String input = "automation";
StringBuilder result = new StringBuilder();
for (int i = input.length() - 1; i >= 0; i--) {
    result.append(input.charAt(i));
}
System.out.println(result);

```

For words, I split only on the required whitespace, process the required parts, and rebuild the output with a `StringBuilder`. For an integer array, I swap elements at opposite ends.

**Built-in approach:**

```java
String reversed = new StringBuilder(input).reverse().toString();

```

The manual approach demonstrates control over character positions and avoids relying on framework APIs. I preserve punctuation and whitespace rules exactly as specified.

<a id="honeywell-technologies-others"></a>

### 5. Others - 9 Questions

#### 1. What tools and technologies were part of your automation stack?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 2. How do you pass dynamic parameters during runtime?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 3. If a change happens only in the Account Details module, how do you decide what to test?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 4. How do you run only smoke or regression tests?

**Answer:**

- Smoke testing verifies the critical build paths are usable after deployment.
- Sanity testing validates a focused change or defect fix.
- Regression testing verifies that existing behavior remains unchanged.

In automation, smoke suites are usually small and fast, sanity suites are targeted to changed areas, and regression suites include P1/P2 scenarios with stable test data and environment isolation.

#### 5. Do you configure execution at class level or XML level?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 6. Explain your logic before writing the code.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 7. Your automation script fails because the UI changed. What would you do?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 8. The login page takes longer than expected to load. How would you handle it?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 9. One test case passes individually but fails in suite execution. Why?

**Answer:**

I compare isolated and suite execution to identify shared state, execution order, test data, timing, worker isolation, and cleanup. Individual pass/suite failure commonly indicates a shared WebDriver, browser context, database record, environment variable, or static configuration leak.

I run the suite subset in the same worker count, enable focused logs, and verify teardown. I fix the root cause rather than adding random retries or reordering tests blindly.

<a id="infosys"></a>

## Infosys - 13 Questions

<a id="infosys-selenium"></a>

### 2. Selenium - 10 Questions

#### 1. Infosys QA / SDET - Playwright with JavaScript Technical & Architecture

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 2. Walk me through your test automation project architecture and framework design.

**Answer:**

Use [Project framework](#experience-framework). Then explain the role of each layer with a real example: page/API objects, test data, utilities, runners, reporting, CI integration, and cleanup.

#### 3. What architectural features make Playwright faster and more reliable than Selenium?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 4. How do you configure and manage parallel test execution in Playwright?

**Answer:**

I use `ThreadLocal<WebDriver>`, `ThreadLocal<TestData>`, and isolated browser contexts or workers to prevent test leakage. Shared mutable objects should be avoided.

```java
private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
void setDriver(WebDriver driver) { DRIVER.set(driver); }
WebDriver getDriver() { return DRIVER.get(); }
void removeDriver() {
    if (DRIVER.get() != null) DRIVER.get().quit();
    DRIVER.remove();
}

```

I remove each thread-local value in teardown, verify reports and shared counters are thread-safe, and keep credentials/configuration immutable.

#### 5. What are hooks (beforeEach, afterEach, etc.), and how have you implemented them in your framework? Live Coding & Screen Sharing

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 6. Multi-tab handling: given 5 open pages, write Playwright code to identify and switch control to the 3rd page.

**Answer:**

I store the parent window handle, trigger the new tab/window, wait for a new handle, and switch explicitly.

```java
String parent = driver.getWindowHandle();
openLink.click();
wait.until(d -> d.getWindowHandles().size() > 1);
for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(parent)) {
        driver.switchTo().window(handle);
        break;
    }
}
// validate, close child
window.close();
driver.switchTo().window(parent);

```

I close the child before returning to the parent and verify both the handle count and application state.

#### 7. Dropdown selection: write Playwright code to select "India" from a dropdown element.

**Answer:**

For an HTML `<select>`, I use Selenium `Select` or Playwright `selectOption`. For custom dropdowns, I wait for the option list, select the visible/unique label, and verify the displayed value or resulting state.

```java
new Select(driver.findElement(By.id("country"))).selectByVisibleText("India");

```

I avoid selecting by a position unless the requirements explicitly depend on order, and I validate that the choice was applied.

#### 8. Dialog handling: capture and accept a browser dialog. Explain why the listener must be registered . before the triggering user action.

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 9. Screenshots: write code to capture a full-page screenshot in Playwright.

**Answer:**

I capture failure evidence from a TestNG listener or Playwright/Selenium hook, because evidence should be collected independently of individual test success.

```java
TakesScreenshot screenshot = (TakesScreenshot) driver;
byte[] image = screenshot.getScreenshotAs(OutputType.BYTES);

```

For a single element, Selenium 4 supports `element.getScreenshotAs(OutputType.BYTES)`. Playwright can capture a full page or element screenshot. I attach evidence to Extent/Allure and archive it in Jenkins/CI.

#### 10. Locators: write a custom XPath for a given element (e.g., "Documentation" link).

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

<a id="infosys-api-testing"></a>

### 4. API Testing - 1 Question

#### 1. Your strategy for handling browser authentication state and session reuse in Playwright?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

<a id="infosys-others"></a>

### 5. Others - 2 Questions

#### 1. Introduce yourself and summarize your test automation experience.

**Answer:**

Use [Tell me about yourself](#experience-introduction). In the interview, add the two or three tools most relevant to this company and briefly state how you contributed to UI, API, and batch testing.

#### 2. What are your daily SDET roles and responsibilities in your current Agile team?

**Answer:**

Use [Roles and responsibilities](#experience-responsibilities). Relate each responsibility to a concrete outcome, such as stable regression coverage, faster CI feedback, or improved defect detection.

<a id="l-t-technology-services"></a>

## L&T Technology Services - 18 Questions

<a id="l-t-technology-services-selenium"></a>

### 2. Selenium - 5 Questions

#### 1. Framework folder hierarchy & core modules.

**Answer:**

Use [Project framework](#experience-framework). Then explain the role of each layer with a real example: page/API objects, test data, utilities, runners, reporting, CI integration, and cleanup.

#### 2. Custom dropdown option click without Select class in Selenium?

**Answer:**

For an HTML `<select>`, I use Selenium `Select` or Playwright `selectOption`. For custom dropdowns, I wait for the option list, select the visible/unique label, and verify the displayed value or resulting state.

```java
new Select(driver.findElement(By.id("country"))).selectByVisibleText("India");

```

I avoid selecting by a position unless the requirements explicitly depend on order, and I validate that the choice was applied.

#### 3. Mouse drag-and-drop on HTML canvas in Selenium?

**Answer:**

I use `Actions` for native drag-and-drop and `dragAndDrop(source, target)` for standard HTML elements. For HTML canvas, I calculate coordinates and use `moveToElement(...).moveByOffset(...).clickAndHold().moveByOffset(...).release()`.

I verify the resulting canvas state through the application's data/model or screenshot comparison where DOM state is unavailable.

#### 4. Capturing browser console error logs in Selenium?

**Answer:**

I capture browser console messages in Selenium or Playwright, filter known third-party noise if the policy permits, and assert that unexpected application errors or failed network calls are absent in relevant flows.

I attach console output to the report and correlate it with request/response traces. Console messages are best used as supporting evidence rather than as the only functional assertion.

#### 5. Cloud grid execution on SauceLabs/BrowserStack?

**Answer:**

I use Jenkins or CI/CD to turn automation into a repeatable build-quality gate. A pipeline normally checks out code, resolves dependencies, starts or selects the grid, runs the test suite, generates reports, archives evidence, and publishes pass/fail status.

**Typical Jenkins steps:**

1. Checkout branch and dependencies.
2. Run Java/TestNG or Playwright tests in isolated workers.
3. Capture screenshots, traces, logs, and reports on failure.
4. Upload artifacts and publish Extent/Allure or CI-native results.
5. Fail or warn based on an agreed threshold.

For cloud grids, I pass browser/platform credentials securely and do not hardcode credentials in the pipeline or source code.

<a id="l-t-technology-services-automation-and-framework"></a>

### 3. Automation and Framework - 1 Question

#### 1. Axe-core accessibility testing integration?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

<a id="l-t-technology-services-api-testing"></a>

### 4. API Testing - 6 Questions

#### 1. Blocking font/image requests in Playwright?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 2. Jackson object serialization to JSON payload?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 3. External JSON test data supply to DataProvider?

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 4. Asserting HTTP 400 & 500 error status codes? Advanced Automation

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 5. Auth token extraction & dynamic API chaining?

**Answer:**

I obtain the token from the login API response using a JSON path or response body extraction, then reuse it in the downstream Authorization header.

```java
String token = response.jsonPath().getString("access_token");
header("Authorization", "Bearer " + token);

```

I handle token expiration, environment-specific issuer values, refresh calls, and secret storage. Test code never logs or commits the complete token.

#### 6. DB records cleanup post script crash?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

<a id="l-t-technology-services-others"></a>

### 5. Others - 6 Questions

#### 1. L&T Technology Services Senior Automation Engineer Technical 1

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 2. Tell me about yourself & automation project background.

**Answer:**

Use [Tell me about yourself](#experience-introduction). In the interview, add the two or three tools most relevant to this company and briefly state how you contributed to UI, API, and batch testing.

#### 3. Capitalize first letter e.g. 'hello world' -> 'Hello World'.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 4. Check array sorted e.g. [1, 2, 3] -> true, [1, 3, 2] -> false.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 5. Page Factory lazy element initialization in POM?

**Answer:**

Use [Explain POM](#experience-pom). Emphasize private locators, reusable page methods, BasePage utilities, constructor initialization, and separation of test logic from UI interaction.

#### 6. Soft assertions usage without halting execution?

**Answer:**

Soft assertions collect failures and continue execution, allowing multiple UI fields to be reported in one test. The framework must explicitly call `assertAll()`/aggregate failures at the end.

I use soft assertions for independent form validation, but keep hard assertions for preconditions that make subsequent steps invalid, such as failed navigation or login.

<a id="virtusa"></a>

## Virtusa - 19 Questions

<a id="virtusa-selenium"></a>

### 2. Selenium - 6 Questions

#### 1. Self intro & project framework setup.

**Answer:**

Use [Tell me about yourself](#experience-introduction). In the interview, add the two or three tools most relevant to this company and briefly state how you contributed to UI, API, and batch testing.

#### 2. StaleElementReferenceException fix in Selenium?

**Answer:**

A stale element exception means the DOM node previously located is no longer attached or has been replaced. I do not repeatedly reuse an old WebElement reference.

**Recommended approach:**

1. Define a stable locator.
2. Wait for the desired element state.
3. Re-locate the element immediately before the action.
4. Retry the interaction only for a bounded, known stale-reference failure.
5. Refresh or navigate when the page identity has genuinely changed.

```java
wait.until(driver -> {
    try {
        driver.findElement(By.id("submit")).click();
        return true;
    } catch (StaleElementReferenceException e) {
        return false;
    }
});

```

I investigate the application or framework behavior rather than hiding every failure behind a large retry count.

#### 3. Nested iframe switching & return to parent in WebDriver?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 4. Playwright browser context vs Selenium sessions?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 5. Multi-tab handle switching using driver.getWindowHandles() in Selenium?

**Answer:**

I store the parent window handle, trigger the new tab/window, wait for a new handle, and switch explicitly.

```java
String parent = driver.getWindowHandle();
openLink.click();
wait.until(d -> d.getWindowHandles().size() > 1);
for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(parent)) {
        driver.switchTo().window(handle);
        break;
    }
}
// validate, close child
window.close();
driver.switchTo().window(parent);

```

I close the child before returning to the parent and verify both the handle count and application state.

#### 6. Auto screenshot capture on failure in TestNG?

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

<a id="virtusa-automation-and-framework"></a>

### 3. Automation and Framework - 3 Questions

#### 1. Jenkins build execution pipeline workflow steps?

**Answer:**

I use Jenkins or CI/CD to turn automation into a repeatable build-quality gate. A pipeline normally checks out code, resolves dependencies, starts or selects the grid, runs the test suite, generates reports, archives evidence, and publishes pass/fail status.

**Typical Jenkins steps:**

1. Checkout branch and dependencies.
2. Run Java/TestNG or Playwright tests in isolated workers.
3. Capture screenshots, traces, logs, and reports on failure.
4. Upload artifacts and publish Extent/Allure or CI-native results.
5. Fail or warn based on an agreed threshold.

For cloud grids, I pass browser/platform credentials securely and do not hardcode credentials in the pipeline or source code.

#### 2. ThreadLocal safety for parallel execution?

**Answer:**

I use `ThreadLocal<WebDriver>`, `ThreadLocal<TestData>`, and isolated browser contexts or workers to prevent test leakage. Shared mutable objects should be avoided.

```java
private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
void setDriver(WebDriver driver) { DRIVER.set(driver); }
WebDriver getDriver() { return DRIVER.get(); }
void removeDriver() {
    if (DRIVER.get() != null) DRIVER.get().quit();
    DRIVER.remove();
}

```

I remove each thread-local value in teardown, verify reports and shared counters are thread-safe, and keep credentials/configuration immutable.

#### 3. Test data config across QA, Staging, Prod?

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

<a id="virtusa-api-testing"></a>

### 4. API Testing - 3 Questions

#### 1. Dynamic web table sticky headers handling in Selenium?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 2. Passing dynamic Bearer token in REST Assured?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 3. Mocking 403 API responses in Playwright route?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

<a id="virtusa-others"></a>

### 5. Others - 7 Questions

#### 1. Virtusa SDET Technical 1

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 2. POM class layout & helper utilities setup?

**Answer:**

Use [Explain POM](#experience-pom). Emphasize private locators, reusable page methods, BasePage utilities, constructor initialization, and separation of test logic from UI interaction.

#### 3. Palindrome number check e.g. 121 -> true, 123 -> false.

**Answer:**

I compare characters from both ends, or expand around every center when the question asks for all palindromic substrings.

**Normal approach:**

```java
String value = "radar";
int left = 0, right = value.length() - 1;
boolean palindrome = true;
while (left < right) {
    if (value.charAt(left++) != value.charAt(right--)) {
        palindrome = false;
        break;
    }
}
System.out.println(palindrome);

```

For substrings, I try both odd and even centers and track the longest valid range. The palindrome check is O(n) time and O(1) space; enumerating all substrings can require extra work based on the expansion algorithm.

#### 4. JDBC DB connection & row count assertion?

**Answer:**

I use JDBC try-with-resources, a parameterized `PreparedStatement`, and a `ResultSet`. This prevents SQL injection and ensures connection resources close after success or failure.

```java
try (Connection con = DriverManager.getConnection(url, user, password);
     PreparedStatement ps = con.prepareStatement(
         "SELECT COUNT(*) FROM employees WHERE department = ?")) {
    ps.setString(1, "QA");
    try (ResultSet rs = ps.executeQuery()) {
        rs.next();
        assertEquals(10, rs.getInt(1));
    }
}

```

For cleanup, I seed only isolated test records, track created IDs, and remove them in `@After*` hooks or a finally block. I never leave test data that can affect later suites.

#### 5. SQL query: employees joined in last 30 days. Advanced Automation

**Answer:**

I use JDBC try-with-resources, a parameterized `PreparedStatement`, and a `ResultSet`. This prevents SQL injection and ensures connection resources close after success or failure.

```java
try (Connection con = DriverManager.getConnection(url, user, password);
     PreparedStatement ps = con.prepareStatement(
         "SELECT COUNT(*) FROM employees WHERE department = ?")) {
    ps.setString(1, "QA");
    try (ResultSet rs = ps.executeQuery()) {
        rs.next();
        assertEquals(10, rs.getInt(1));
    }
}

```

For cleanup, I seed only isolated test records, track created IDs, and remove them in `@After*` hooks or a finally block. I never leave test data that can affect later suites.

#### 6. Reverse integer array e.g. [1, 2, 3, 4] -> [4, 3, 2, 1].

**Answer:**

**Normal approach:**

```java
String input = "automation";
StringBuilder result = new StringBuilder();
for (int i = input.length() - 1; i >= 0; i--) {
    result.append(input.charAt(i));
}
System.out.println(result);

```

For words, I split only on the required whitespace, process the required parts, and rebuild the output with a `StringBuilder`. For an integer array, I swap elements at opposite ends.

**Built-in approach:**

```java
String reversed = new StringBuilder(input).reverse().toString();

```

The manual approach demonstrates control over character positions and avoids relying on framework APIs. I preserve punctuation and whitespace rules exactly as specified.

#### 7. Local pass vs CI node failure debugging steps?

**Answer:**

I first reproduce and isolate the failure, then compare browser version, environment, test data, timing, network, and CI infrastructure. I collect screenshots, traces, browser console logs, API responses, and framework logs.

**Triage sequence:**

1. Confirm that the failure is repeatable.
2. Check if it is tied to a browser/worker/environment.
3. Replace fixed sleeps with explicit conditions.
4. Stabilize locators and isolate test data.
5. Verify API/database dependencies and cleanup.
6. Re-run the exact worker count used in CI.

I remove bounded retries only after confirming a stable fix. Retrying without investigation can hide genuine defects and make the suite unreliable.

<a id="itc-infotech"></a>

## ITC Infotech - 19 Questions

<a id="itc-infotech-java"></a>

### 1. Java - 1 Question

#### 1. String rotation check e.g. 'ABCD', 'CDAB' -> true.

**Answer:**

I first check that both strings have the same length. Every rotation of `A` will appear in `A + A`, so I search for `B` inside that combined value.

```java
boolean isRotation(String a, String b) {
    return a.length() == b.length() && (a + a).contains(b);
}

```

This handles `ABCD` and `CDAB` efficiently. I treat case, Unicode, and null values according to the application contract.

<a id="itc-infotech-selenium"></a>

### 2. Selenium - 10 Questions

#### 1. Self intro & framework contributions.

**Answer:**

Use [Tell me about yourself](#experience-introduction). In the interview, add the two or three tools most relevant to this company and briefly state how you contributed to UI, API, and batch testing.

#### 2. Encapsulation & Polymorphism applied in framework?

**Answer:**

I relate Java concepts directly to framework design rather than giving only definitions.

- **Inheritance:** page classes extend a reusable BasePage.
- **Encapsulation:** WebElements and page state remain private, while tests call public methods.
- **Abstraction:** interfaces and abstract classes define reusable contracts.
- **Polymorphism:** interface references dispatch to Selenium implementations or different environment behavior.
- **Functional interface:** custom callbacks or lambda expressions are used with Streams, listeners, and Wait implementations.
- **Static/final:** static utility methods belong to a stateless helper class; final protects constants or non-overridable configuration.
- **Constructors:** constructors initialize WebDriver, wait, and page object dependencies.

I validate constructor visibility and lifecycle carefully. A private constructor is useful for Singleton-style configurations, while Selenium page objects normally use public/package-private constructors for dependency injection.

#### 3. Relative XPath using preceding-sibling & parent axes in Selenium?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 4. findElement() vs findElements() exceptions in WebDriver?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 5. Hovering SVG graph elements & extracting tooltip in Selenium?

**Answer:**

I use CSS properties or bounding-box APIs for visual checks, and `scrollIntoView` or JavaScript for scrolling/hover scenarios.

```java
String color = element.getCssValue("color");
Rectangle box = element.getRect();
new Actions(driver).moveToElement(element).perform();

```

For tooltip text, I wait for the tooltip to become visible and verify both text and position. Browser-based visual comparison is better for pixel-level regressions; functional Selenium checks are suitable for individual CSS properties.

#### 6. Video recording & trace logs in Playwright?

**Answer:**

I capture failure evidence from a TestNG listener or Playwright/Selenium hook, because evidence should be collected independently of individual test success.

```java
TakesScreenshot screenshot = (TakesScreenshot) driver;
byte[] image = screenshot.getScreenshotAs(OutputType.BYTES);

```

For a single element, Selenium 4 supports `element.getScreenshotAs(OutputType.BYTES)`. Playwright can capture a full page or element screenshot. I attach evidence to Extent/Allure and archive it in Jenkins/CI.

#### 7. Actions class keyboard shortcuts (Ctrl+A, Enter) in Selenium?

**Answer:**

The Selenium `Actions` class models compound keyboard and mouse actions. I use `sendKeys(Keys.CONTROL, "a")`, `sendKeys(Keys.ENTER)`, hover, double-click, and drag operations where needed.

```java
new Actions(driver)
    .click(input)
    .keyDown(Keys.CONTROL).sendKeys("a").keyUp(Keys.CONTROL)
    .sendKeys(Keys.ENTER)
    .perform();

```

I verify the resulting field or navigation state rather than assuming the key event succeeded.

#### 8. JavascriptExecutor click on hidden web elements?

**Answer:**

I use JavaScript only when the Selenium action is blocked for a valid application-specific reason, such as scrolling or reading a non-interactable element. I still prefer `WebElement.click()` and `Actions` for normal user behavior.

```java
JavascriptExecutor js = (JavascriptExecutor) driver;
js.executeScript("arguments[0].click();", element);

```

I validate the result and document why direct interaction could not be used. A JavaScript click should not be the default for a hidden or disabled control.

#### 9. Parallel cross-browser execution across Chrome, Edge, Firefox?

**Answer:**

I use `ThreadLocal<WebDriver>`, `ThreadLocal<TestData>`, and isolated browser contexts or workers to prevent test leakage. Shared mutable objects should be avoided.

```java
private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
void setDriver(WebDriver driver) { DRIVER.set(driver); }
WebDriver getDriver() { return DRIVER.get(); }
void removeDriver() {
    if (DRIVER.get() != null) DRIVER.get().quit();
    DRIVER.remove();
}

```

I remove each thread-local value in teardown, verify reports and shared counters are thread-safe, and keep credentials/configuration immutable.

#### 10. Infinite scroll web table automation & row assertion in Selenium?

**Answer:**

I use CSS properties or bounding-box APIs for visual checks, and `scrollIntoView` or JavaScript for scrolling/hover scenarios.

```java
String color = element.getCssValue("color");
Rectangle box = element.getRect();
new Actions(driver).moveToElement(element).perform();

```

For tooltip text, I wait for the tooltip to become visible and verify both text and position. Browser-based visual comparison is better for pixel-level regressions; functional Selenium checks are suitable for individual CSS properties.

<a id="itc-infotech-automation-and-framework"></a>

### 3. Automation and Framework - 2 Questions

#### 1. Cucumber BDD scenario state sharing across steps?

**Answer:**

Gherkin feature files describe behavior; step definitions connect text to automation code. Scenario outlines use an Examples table for data-driven scenarios.

```gherkin
Scenario Outline: Valid login
  Given a user opens the login page
  When they enter "<username>" and "<password>"
  Then the dashboard is displayed
Examples:
  | username | password |

```

Hooks manage setup/teardown, tags control suite selection, and parallel execution requires isolated state. I keep step definitions thin and delegate to page/API objects.

#### 2. Multi-environment config switching via Maven profiles?

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

<a id="itc-infotech-api-testing"></a>

### 4. API Testing - 4 Questions

#### 1. Deserializing nested JSON API response to Java POJO?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 2. API response header & cookie assertions in REST Assured?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 3. Cookie consent banner popup handling in Selenium? Technical 2

**Answer:**

For Selenium alerts, I switch to `Alert` and accept or dismiss after verifying the message. For Playwright dialogs, I register the `dialog` listener before the action that opens it.

```java
Alert alert = wait.until(ExpectedConditions.alertIsPresent());
String message = alert.getText();
alert.accept();

```

I validate the resulting UI state and return to the original context. Popup windows are handled with window handles, while authentication dialogs require browser credentials or a Basic Auth context depending on the framework.

#### 4. GraphQL API request automation in REST Assured?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

<a id="itc-infotech-others"></a>

### 5. Others - 2 Questions

#### 1. ITC Infotech Automation Tester Testing & Automation Fundamentals

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 2. Word frequency count e.g. 'cat dog cat' -> cat:2, dog:1.

**Answer:**

I split the text into words, normalize case and punctuation as required, and use `LinkedHashMap<String, Integer>` to preserve the order of first appearance.

```java
Map<String, Integer> counts = new LinkedHashMap<>();
for (String word : text.toLowerCase().split("\\s+")) {
    counts.put(word, counts.getOrDefault(word, 0) + 1);
}
counts.forEach((word, count) -> System.out.println(word + ":" + count));

```

If duplicate words are only to be counted and order is not relevant, `HashMap` is sufficient.

<a id="sutherland"></a>

## Sutherland - 19 Questions

<a id="sutherland-java"></a>

### 1. Java - 1 Question

#### 1. Check string palindrome e.g. 'radar' -> true.

**Answer:**

I compare characters from both ends, or expand around every center when the question asks for all palindromic substrings.

**Normal approach:**

```java
String value = "radar";
int left = 0, right = value.length() - 1;
boolean palindrome = true;
while (left < right) {
    if (value.charAt(left++) != value.charAt(right--)) {
        palindrome = false;
        break;
    }
}
System.out.println(palindrome);

```

For substrings, I try both odd and even centers and track the longest valid range. The palindrome check is O(n) time and O(1) space; enumerating all substrings can require extra work based on the expansion algorithm.

<a id="sutherland-selenium"></a>

### 2. Selenium - 6 Questions

#### 1. Self intro & project framework setup.

**Answer:**

Use [Tell me about yourself](#experience-introduction). In the interview, add the two or three tools most relevant to this company and briefly state how you contributed to UI, API, and batch testing.

#### 2. StaleElementReferenceException fix in Selenium?

**Answer:**

A stale element exception means the DOM node previously located is no longer attached or has been replaced. I do not repeatedly reuse an old WebElement reference.

**Recommended approach:**

1. Define a stable locator.
2. Wait for the desired element state.
3. Re-locate the element immediately before the action.
4. Retry the interaction only for a bounded, known stale-reference failure.
5. Refresh or navigate when the page identity has genuinely changed.

```java
wait.until(driver -> {
    try {
        driver.findElement(By.id("submit")).click();
        return true;
    } catch (StaleElementReferenceException e) {
        return false;
    }
});

```

I investigate the application or framework behavior rather than hiding every failure behind a large retry count.

#### 3. Nested iframe switching & return to parent in WebDriver?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 4. Playwright browser context vs Selenium sessions?

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 5. Multi-tab handle switching using driver.getWindowHandles() in Selenium?

**Answer:**

I store the parent window handle, trigger the new tab/window, wait for a new handle, and switch explicitly.

```java
String parent = driver.getWindowHandle();
openLink.click();
wait.until(d -> d.getWindowHandles().size() > 1);
for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(parent)) {
        driver.switchTo().window(handle);
        break;
    }
}
// validate, close child
window.close();
driver.switchTo().window(parent);

```

I close the child before returning to the parent and verify both the handle count and application state.

#### 6. Auto screenshot capture on failure in TestNG?

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

<a id="sutherland-automation-and-framework"></a>

### 3. Automation and Framework - 3 Questions

#### 1. Jenkins build execution pipeline workflow steps?

**Answer:**

I use Jenkins or CI/CD to turn automation into a repeatable build-quality gate. A pipeline normally checks out code, resolves dependencies, starts or selects the grid, runs the test suite, generates reports, archives evidence, and publishes pass/fail status.

**Typical Jenkins steps:**

1. Checkout branch and dependencies.
2. Run Java/TestNG or Playwright tests in isolated workers.
3. Capture screenshots, traces, logs, and reports on failure.
4. Upload artifacts and publish Extent/Allure or CI-native results.
5. Fail or warn based on an agreed threshold.

For cloud grids, I pass browser/platform credentials securely and do not hardcode credentials in the pipeline or source code.

#### 2. ThreadLocal safety for parallel execution?

**Answer:**

I use `ThreadLocal<WebDriver>`, `ThreadLocal<TestData>`, and isolated browser contexts or workers to prevent test leakage. Shared mutable objects should be avoided.

```java
private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
void setDriver(WebDriver driver) { DRIVER.set(driver); }
WebDriver getDriver() { return DRIVER.get(); }
void removeDriver() {
    if (DRIVER.get() != null) DRIVER.get().quit();
    DRIVER.remove();
}

```

I remove each thread-local value in teardown, verify reports and shared counters are thread-safe, and keep credentials/configuration immutable.

#### 3. Test data config across QA, Staging, Prod?

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

<a id="sutherland-api-testing"></a>

### 4. API Testing - 3 Questions

#### 1. Dynamic web table sticky headers handling in Selenium?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 2. Passing dynamic Bearer token in REST Assured?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 3. Mocking 403 API responses in Playwright route?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

<a id="sutherland-others"></a>

### 5. Others - 6 Questions

#### 1. Sutherland SDET QA Lead Technical 1

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 2. POM class layout & helper utilities setup?

**Answer:**

Use [Explain POM](#experience-pom). Emphasize private locators, reusable page methods, BasePage utilities, constructor initialization, and separation of test logic from UI interaction.

#### 3. Swap two numbers e.g. a=20, b=30 -> a=30, b=20.

**Answer:**

The clearest approach uses a temporary variable:

```java
int temp = a;
a = b;
b = temp;

```

I prefer this over arithmetic or XOR swapping in most interview and production code because it is easy to read and does not introduce overflow or type concerns.

#### 4. JDBC DB connection & row count assertion?

**Answer:**

I use JDBC try-with-resources, a parameterized `PreparedStatement`, and a `ResultSet`. This prevents SQL injection and ensures connection resources close after success or failure.

```java
try (Connection con = DriverManager.getConnection(url, user, password);
     PreparedStatement ps = con.prepareStatement(
         "SELECT COUNT(*) FROM employees WHERE department = ?")) {
    ps.setString(1, "QA");
    try (ResultSet rs = ps.executeQuery()) {
        rs.next();
        assertEquals(10, rs.getInt(1));
    }
}

```

For cleanup, I seed only isolated test records, track created IDs, and remove them in `@After*` hooks or a finally block. I never leave test data that can affect later suites.

#### 5. SQL query: employees joined in last 30 days. Advanced Automation

**Answer:**

I use JDBC try-with-resources, a parameterized `PreparedStatement`, and a `ResultSet`. This prevents SQL injection and ensures connection resources close after success or failure.

```java
try (Connection con = DriverManager.getConnection(url, user, password);
     PreparedStatement ps = con.prepareStatement(
         "SELECT COUNT(*) FROM employees WHERE department = ?")) {
    ps.setString(1, "QA");
    try (ResultSet rs = ps.executeQuery()) {
        rs.next();
        assertEquals(10, rs.getInt(1));
    }
}

```

For cleanup, I seed only isolated test records, track created IDs, and remove them in `@After*` hooks or a finally block. I never leave test data that can affect later suites.

#### 6. Local pass vs CI node failure debugging steps?

**Answer:**

I first reproduce and isolate the failure, then compare browser version, environment, test data, timing, network, and CI infrastructure. I collect screenshots, traces, browser console logs, API responses, and framework logs.

**Triage sequence:**

1. Confirm that the failure is repeatable.
2. Check if it is tied to a browser/worker/environment.
3. Replace fixed sleeps with explicit conditions.
4. Stabilize locators and isolate test data.
5. Verify API/database dependencies and cleanup.
6. Re-run the exact worker count used in CI.

I remove bounded retries only after confirming a stable fix. Retrying without investigation can hide genuine defects and make the suite unreliable.

<a id="happiest-minds"></a>

## Happiest Minds - 15 Questions

<a id="happiest-minds-java"></a>

### 1. Java - 1 Question

#### 1. Filter out empty or null strings from a list using Java 8 streams.

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

<a id="happiest-minds-selenium"></a>

### 2. Selenium - 4 Questions

#### 1. Fix stale element reference on dynamic React dropdown lists.

**Answer:**

A stale element exception means the DOM node previously located is no longer attached or has been replaced. I do not repeatedly reuse an old WebElement reference.

**Recommended approach:**

1. Define a stable locator.
2. Wait for the desired element state.
3. Re-locate the element immediately before the action.
4. Retry the interaction only for a bounded, known stale-reference failure.
5. Refresh or navigate when the page identity has genuinely changed.

```java
wait.until(driver -> {
    try {
        driver.findElement(By.id("submit")).click();
        return true;
    } catch (StaleElementReferenceException e) {
        return false;
    }
});

```

I investigate the application or framework behavior rather than hiding every failure behind a large retry count.

#### 2. How do you handle shadow root elements in Playwright vs Selenium?

**Answer:**

For Selenium 4, I locate the shadow host and traverse through `getShadowRoot()`, then use CSS selectors within that context. Playwright can pierce open or closed? Playwright can query open shadow roots directly with CSS locators; closed shadow roots require application-provided access or user-level interaction.

I prefer stable host attributes and continue with explicit waits. I document that closed shadow DOM cannot normally be traversed as if it were regular DOM.

#### 3. Bypass login screens using saved browser storage state.

**Answer:**

I authenticate once, save the browser storage state or session state securely, and restore it for subsequent tests. Playwright supports `storageState`; Selenium can reuse profiles or browser cookies, subject to security and test isolation rules.

I refresh or re-authenticate when the session expires and never commit tokens or credentials to source control. Each parallel worker receives an isolated or scoped state.

#### 4. Attach Playwright trace viewer artifacts to test reports on CI failure.

**Answer:**

I capture failure evidence from a TestNG listener or Playwright/Selenium hook, because evidence should be collected independently of individual test success.

```java
TakesScreenshot screenshot = (TakesScreenshot) driver;
byte[] image = screenshot.getScreenshotAs(OutputType.BYTES);

```

For a single element, Selenium 4 supports `element.getScreenshotAs(OutputType.BYTES)`. Playwright can capture a full page or element screenshot. I attach evidence to Extent/Allure and archive it in Jenkins/CI.

<a id="happiest-minds-automation-and-framework"></a>

### 3. Automation and Framework - 4 Questions

#### 1. How to pass environment parameters into Jenkins pipeline builds?

**Answer:**

I use Jenkins or CI/CD to turn automation into a repeatable build-quality gate. A pipeline normally checks out code, resolves dependencies, starts or selects the grid, runs the test suite, generates reports, archives evidence, and publishes pass/fail status.

**Typical Jenkins steps:**

1. Checkout branch and dependencies.
2. Run Java/TestNG or Playwright tests in isolated workers.
3. Capture screenshots, traces, logs, and reports on failure.
4. Upload artifacts and publish Extent/Allure or CI-native results.
5. Fail or warn based on an agreed threshold.

For cloud grids, I pass browser/platform credentials securely and do not hardcode credentials in the pipeline or source code.

#### 2. Debug test that passes on local machine but fails on Jenkins Docker node.

**Answer:**

I use Jenkins or CI/CD to turn automation into a repeatable build-quality gate. A pipeline normally checks out code, resolves dependencies, starts or selects the grid, runs the test suite, generates reports, archives evidence, and publishes pass/fail status.

**Typical Jenkins steps:**

1. Checkout branch and dependencies.
2. Run Java/TestNG or Playwright tests in isolated workers.
3. Capture screenshots, traces, logs, and reports on failure.
4. Upload artifacts and publish Extent/Allure or CI-native results.
5. Fail or warn based on an agreed threshold.

For cloud grids, I pass browser/platform credentials securely and do not hardcode credentials in the pipeline or source code.

#### 3. Run parallel tests in TestNG using ThreadLocal without data leakage.

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 4. Strategy to clean up test data created during parallel execution.

**Answer:**

I use `ThreadLocal<WebDriver>`, `ThreadLocal<TestData>`, and isolated browser contexts or workers to prevent test leakage. Shared mutable objects should be avoided.

```java
private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
void setDriver(WebDriver driver) { DRIVER.set(driver); }
WebDriver getDriver() { return DRIVER.get(); }
void removeDriver() {
    if (DRIVER.get() != null) DRIVER.get().quit();
    DRIVER.remove();
}

```

I remove each thread-local value in teardown, verify reports and shared counters are thread-safe, and keep credentials/configuration immutable.

<a id="happiest-minds-api-testing"></a>

### 4. API Testing - 3 Questions

#### 1. Extract auth token from API response and pass to downstream header.

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 2. How to manage 429 Too Many Requests rate limits in API tests?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 3. Validate JSON response structure against dynamic schema file.

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

<a id="happiest-minds-others"></a>

### 5. Others - 3 Questions

#### 1. Happiest Minds SDET Round 1: Automation Core

**Answer:**

I explain the problem, state the steps I would take, and connect the solution to the project framework rather than giving an isolated definition.

**Approach:**

1. Identify the relevant UI, API, data, environment, or CI dependency.
2. Choose a stable implementation and define expected success and failure conditions.
3. Add appropriate waits, isolation, logging, retries, and cleanup.
4. Verify the result at the relevant layer and attach evidence or report metrics.
5. Document trade-offs and remaining risks.

**Project perspective:**

In my PF2 project work, I would apply the same pattern to UI, API, database, Jenkins, and reporting. I would validate the result, keep test data isolated, and avoid broad retries or shared state that could hide the real failure.

#### 2. Reverse words in 'Happiest Minds 2026' without changing punctuation.

**Answer:**

**Normal approach:**

```java
String input = "automation";
StringBuilder result = new StringBuilder();
for (int i = input.length() - 1; i >= 0; i--) {
    result.append(input.charAt(i));
}
System.out.println(result);

```

For words, I split only on the required whitespace, process the required parts, and rebuild the output with a `StringBuilder`. For an integer array, I swap elements at opposite ends.

**Built-in approach:**

```java
String reversed = new StringBuilder(input).reverse().toString();

```

The manual approach demonstrates control over character positions and avoids relying on framework APIs. I preserve punctuation and whitespace rules exactly as specified.

#### 3. How do you manage multi-tab window switching in headless Chrome? Round 2: QAOps & Real-World Scenarios

**Answer:**

I store the parent window handle, trigger the new tab/window, wait for a new handle, and switch explicitly.

```java
String parent = driver.getWindowHandle();
openLink.click();
wait.until(d -> d.getWindowHandles().size() > 1);
for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(parent)) {
        driver.switchTo().window(handle);
        break;
    }
}
// validate, close child
window.close();
driver.switchTo().window(parent);

```

I close the child before returning to the parent and verify both the handle count and application state.

<a id="coforge"></a>

## Coforge - 12 Questions

<a id="coforge-selenium"></a>

### 2. Selenium - 4 Questions

#### 1. Dynamic locators: how do you reliably locate web elements whose attributes (IDs, classes) change on every page reload?

**Answer:**

I prefer stable attributes such as `data-testid`, accessible roles/names, unique labels, or meaningful CSS selectors. I use dynamic XPath/CSS only when no stable attribute exists.

**Example:**

```java
By stable = By.cssSelector("[data-testid='submit-order']");
By roleLike = By.xpath("//button[@name='Continue']");
By row = By.xpath("//tr[td[normalize-space()='AL1001']]");

```

I combine explicit waits with re-location and avoid deeply nested absolute XPath. For disappearing elements, I scope the locator to a stable parent and use short, readable conditions instead of arbitrary fixed sleeps.

#### 2. Suite optimization: your suite takes 5+ hours to complete. What strategies would you implement to speed it up? Framework Architecture & Design Scenarios

**Answer:**

Use [Project framework](#experience-framework). Then explain the role of each layer with a real example: page/API objects, test data, utilities, runners, reporting, CI integration, and cleanup.

#### 3. Greenfield framework setup: how do you approach designing and building an automation framework from scratch?

**Answer:**

Use [Project framework](#experience-framework). Then explain the role of each layer with a real example: page/API objects, test data, utilities, runners, reporting, CI integration, and cleanup.

#### 4. Framework refactoring: what architecture improvements would you recommend if an existing framework lacks scalability?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

<a id="coforge-automation-and-framework"></a>

### 3. Automation and Framework - 1 Question

#### 1. CI/CD failures: your test suite passes locally but fails in Jenkins/GitHub Actions. What are the root causes and troubleshooting steps?

**Answer:**

I use a short-lived feature branch and keep commits focused. The normal workflow is fetch, create/update the branch, commit changes, pull or rebase carefully, push, and raise a pull request.

- `git stash` temporarily stores uncommitted work.
- `git cherry-pick` applies one commit onto another branch.
- `git fetch` downloads remote metadata; `git pull` fetches and merges or rebases.
- `git clone` creates a local repository from a remote.

I resolve rebase conflicts file by file, run tests, and use `git add` before continuing. I do not use force-push on a shared branch.

<a id="coforge-api-testing"></a>

### 4. API Testing - 3 Questions

#### 1. Hybrid UI + API testing: how do you structure a unified framework that supports both UI and API testing?

**Answer:**

I switch to a frame before locating elements inside it. I use `parentFrame()` for the immediate parent and `defaultContent()` for the main document.

```java
driver.switchTo().frame(driver.findElement(By.id("payment-frame")));
// interact with payment controls
driver.switchTo().parentFrame();
// if another nested frame exists, switch to it explicitly
driver.switchTo().defaultContent();

```

I capture the frame hierarchy and prefer `By` locator or WebElement switching over a fragile index.

#### 2. Reusability & maintainability: how do you apply OOP principles and design patterns (POM, Factory, Singleton)? API + Integration Scenarios

**Answer:**

Use [Explain POM](#experience-pom). Emphasize private locators, reusable page methods, BasePage utilities, constructor initialization, and separation of test logic from UI interaction.

#### 3. UI to database validation: your approach for end-to-end data integrity validation between UI, API . responses, and DB tables?

**Answer:**

I use JDBC try-with-resources, a parameterized `PreparedStatement`, and a `ResultSet`. This prevents SQL injection and ensures connection resources close after success or failure.

```java
try (Connection con = DriverManager.getConnection(url, user, password);
     PreparedStatement ps = con.prepareStatement(
         "SELECT COUNT(*) FROM employees WHERE department = ?")) {
    ps.setString(1, "QA");
    try (ResultSet rs = ps.executeQuery()) {
        rs.next();
        assertEquals(10, rs.getInt(1));
    }
}

```

For cleanup, I seed only isolated test records, track created IDs, and remove them in `@After*` hooks or a finally block. I never leave test data that can affect later suites.

<a id="coforge-others"></a>

### 5. Others - 4 Questions

#### 1. Coforge Scenario-Based SDET / QA Automation (4-6 Years) Real-Time Automation Challenges

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 2. Flaky tests: how do you identify, debug, and eliminate intermittent test failures in your automation suite?

**Answer:**

I first reproduce and isolate the failure, then compare browser version, environment, test data, timing, network, and CI infrastructure. I collect screenshots, traces, browser console logs, API responses, and framework logs.

**Triage sequence:**

1. Confirm that the failure is repeatable.
2. Check if it is tied to a browser/worker/environment.
3. Replace fixed sleeps with explicit conditions.
4. Stabilize locators and isolate test data.
5. Verify API/database dependencies and cleanup.
6. Re-run the exact worker count used in CI.

I remove bounded retries only after confirming a stable fix. Retrying without investigation can hide genuine defects and make the suite unreliable.

#### 3. Frequent UI changes: how do you maintain automation stability when the UI undergoes constant layout changes?

**Answer:**

I compare the local and CI environment, data, browser/driver versions, network, test isolation, permissions, and timing. I collect logs, screenshots, trace files, browser console output, and API/database evidence.

I fix the root cause, rerun the failing subset and the affected suite, and add a stable CI-specific check or regression test only if it represents a real requirement.

#### 4. Unstable UI with ready APIs: how do you adjust your testing strategy?

**Answer:**

I move stable behavior checks to API tests and keep only essential UI journeys in the browser suite. I identify the readiness of each service and use mocks or contract tests for unavailable UI/API dependencies while preserving end-to-end validation for stable environments.

The framework shares configuration, authentication, data, reporting, and cleanup utilities across UI and API layers rather than maintaining two disconnected frameworks.

<a id="mallow-technologies"></a>

## Mallow Technologies - 20 Questions

<a id="mallow-technologies-java"></a>

### 1. Java - 2 Questions

#### 1. Inheritance and encapsulation applied in POM classes?

**Answer:**

Use [Explain POM](#experience-pom). Emphasize private locators, reusable page methods, BasePage utilities, constructor initialization, and separation of test logic from UI interaction.

#### 2. Return compressed string counts e.g. 'aabcccccaaa' -> 'a2b1c5a3'.

**Answer:**

I choose the algorithm from the question: a `Set` or boolean array for uniqueness, a `Map` or `LinkedHashMap` for counts, and consecutive-character iteration for run-length compression.

**Example - compressed string:**

```java
String input = "aabcccccaaa";
StringBuilder result = new StringBuilder();
int count = 1;
for (int i = 1; i <= input.length(); i++) {
    if (i < input.length() && input.charAt(i) == input.charAt(i - 1)) {
        count++;
    } else {
        result.append(input.charAt(i - 1)).append(count);
        count = 1;
    }
}
System.out.println(result); // a2b1c5a3

```

For duplicates, I preserve encounter order when `LinkedHashMap` is allowed and document whether case sensitivity and whitespace are significant.

<a id="mallow-technologies-selenium"></a>

### 2. Selenium - 6 Questions

#### 1. Introduce yourself & walk through current test framework.

**Answer:**

Use [Tell me about yourself](#experience-introduction). In the interview, add the two or three tools most relevant to this company and briefly state how you contributed to UI, API, and batch testing.

#### 2. Selecting dynamic options from dropdowns lacking select tags in Selenium?

**Answer:**

For an HTML `<select>`, I use Selenium `Select` or Playwright `selectOption`. For custom dropdowns, I wait for the option list, select the visible/unique label, and verify the displayed value or resulting state.

```java
new Select(driver.findElement(By.id("country"))).selectByVisibleText("India");

```

I avoid selecting by a position unless the requirements explicitly depend on order, and I validate that the choice was applied.

#### 3. Taking screenshot of a specific web element using Selenium?

**Answer:**

I capture failure evidence from a TestNG listener or Playwright/Selenium hook, because evidence should be collected independently of individual test success.

```java
TakesScreenshot screenshot = (TakesScreenshot) driver;
byte[] image = screenshot.getScreenshotAs(OutputType.BYTES);

```

For a single element, Selenium 4 supports `element.getScreenshotAs(OutputType.BYTES)`. Playwright can capture a full page or element screenshot. I attach evidence to Extent/Allure and archive it in Jenkins/CI.

#### 4. Framework folder layout & key helper utility components?

**Answer:**

Use [Project framework](#experience-framework). Then explain the role of each layer with a real example: page/API objects, test data, utilities, runners, reporting, CI integration, and cleanup.

#### 5. Thread-safe WebDriver instance management in parallel builds?

**Answer:**

I use `ThreadLocal<WebDriver>`, `ThreadLocal<TestData>`, and isolated browser contexts or workers to prevent test leakage. Shared mutable objects should be avoided.

```java
private static final ThreadLocal<WebDriver> DRIVER = new ThreadLocal<>();
void setDriver(WebDriver driver) { DRIVER.set(driver); }
WebDriver getDriver() { return DRIVER.get(); }
void removeDriver() {
    if (DRIVER.get() != null) DRIVER.get().quit();
    DRIVER.remove();
}

```

I remove each thread-local value in teardown, verify reports and shared counters are thread-safe, and keep credentials/configuration immutable.

#### 6. Capturing browser console error logs during Selenium runs?

**Answer:**

I capture browser console messages in Selenium or Playwright, filter known third-party noise if the policy permits, and assert that unexpected application errors or failed network calls are absent in relevant flows.

I attach console output to the report and correlate it with request/response traces. Console messages are best used as supporting evidence rather than as the only functional assertion.

<a id="mallow-technologies-automation-and-framework"></a>

### 3. Automation and Framework - 3 Questions

#### 1. TestNG parallel execution setup: method vs class level?

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 2. Executing backend SQL queries to seed test data before runs?

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 3. Automated pipeline build jobs configuration in Jenkinsfile?

**Answer:**

I use Jenkins or CI/CD to turn automation into a repeatable build-quality gate. A pipeline normally checks out code, resolves dependencies, starts or selects the grid, runs the test suite, generates reports, archives evidence, and publishes pass/fail status.

**Typical Jenkins steps:**

1. Checkout branch and dependencies.
2. Run Java/TestNG or Playwright tests in isolated workers.
3. Capture screenshots, traces, logs, and reports on failure.
4. Upload artifacts and publish Extent/Allure or CI-native results.
5. Fail or warn based on an agreed threshold.

For cloud grids, I pass browser/platform credentials securely and do not hardcode credentials in the pipeline or source code.

<a id="mallow-technologies-api-testing"></a>

### 4. API Testing - 4 Questions

#### 1. Network route mocking and response overriding in Playwright?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 2. File upload controls handling when input element isn't of type file in Selenium?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 3. HTTP DELETE request execution & 204 No Content status validation?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

#### 4. Extracting dynamic bearer tokens from login API response body?

**Answer:**

I build the request with the required HTTP method, base URI, headers, query/path/form parameters, authentication, and JSON payload. I validate status code, headers, response time, JSON fields/arrays, JSON schema, and database consistency where required.

**REST Assured example:**

```java
Response response = given()
    .baseUri("https://api.example.com")
    .header("Authorization", "Bearer " + token)
    .body(requestPayload)
    .when().post("/orders")
    .then().extract().response();

assertEquals(201, response.statusCode());
assertEquals("CREATED", response.jsonPath().getString("status"));

```

I reuse request/response specifications and environment configuration. For pagination I follow `next` or page metadata until completion, and I compare side effects with database records or downstream API responses.

<a id="mallow-technologies-others"></a>

### 5. Others - 5 Questions

#### 1. Mallow Technologies QA Automation Specialist Programming & Automation

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.

#### 2. Bug severity vs priority differences with real examples? Advanced Automation

**Answer:**

TestNG provides annotations and execution controls such as `@DataProvider`, `@BeforeClass`, `@BeforeTest`, groups, dependencies, priorities, listeners, and `IRetryAnalyzer`.

**Parallel safe example:**

```java
@DataProvider(parallel = true)
public Object[][] testData() {
    return new Object[][] {{"chrome"}, {"edge"}};
}

@Test(dataProvider = "testData")
public void loginTest(String browser) { }

```

I use `ThreadLocal<WebDriver>` for parallel workers, keep retries small and bounded, and apply retries only to infrastructure/transient failures. `@BeforeTest` runs before tests in the `<test>` tag, while `@BeforeClass` runs once before a Java class.

#### 3. Find minimum and maximum values in an array e.g. [5, 2, 9, 1] -> min: 1, max: 9.

**Answer:**

I scan the array once, initialize the result from the first element, and update it whenever I find a better value.

**Normal approach:**

```java
int[] values = {14, 82, 5, 63};
int maximum = values[0];
for (int value : values) {
    if (value > maximum) maximum = value;
}
System.out.println(maximum); // 82

```

**Built-in approaches:**

```java
int maximum = Arrays.stream(values).max().orElseThrow();
int minimum = Arrays.stream(values).min().orElseThrow();
Arrays.sort(values);
int kthLargest = values[values.length - k];
int kthSmallest = values[k - 1];

```

I add an empty-array check and integer/Kth bounds before using the values. Complexity is O(n) for a single maximum or minimum and O(n log n) when sorting for multiple Kth selections.

#### 4. Visual comparison testing setup using image diff tools?

**Answer:**

I capture a baseline image in a controlled browser/environment and compare the rendered image using a visual library or diff tool. I set an approved threshold and mask volatile regions such as timestamps.

For reporting, I attach screenshots to Allure/Extent, retain trace/video artifacts, publish report links in Jenkins, and ensure environment/build metadata is visible. Visual tests supplement behavioral assertions; they do not replace functional data validation.

#### 5. External properties files setup for dynamic env switching?

**Answer:**

I externalize environment values in properties/yaml/configuration classes and override them through Maven profiles, CLI parameters, Jenkins parameters, or environment variables. No credential is stored in source control.

**Project pattern:**

```properties
base.url=https://qa.example.com
timeout.seconds=20

```

At runtime I load the selected environment, merge non-sensitive defaults, resolve secrets from CI or a secret store, create unique test records, and clean them up after the scenario. This keeps test code unchanged across QA, staging, and production smoke runs.
