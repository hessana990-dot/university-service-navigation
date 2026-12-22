# Requirements: University Service Navigator

Project board: https://github.com/users/hessana990-dot/projects/4

## 1. Roles

- Student: a Damanhour University student who searches, browses and views services, saves favorites and reports incorrect information
- Administrator: manages services and categories, and applies the information updates submitted by staff
- University Staff: a university employee who reviews service information and submits updates for the administrator to apply

## 2. User stories

- US-01 As a student, I want to search university services by name or keyword
  so that I can quickly find the service I need. [Must]
- US-02 As a student, I want to browse services by category
  so that I can explore the services related to my need. [Must]
- US-03 As a student, I want to view the details of a service
  so that I understand what the service offers. [Must]
- US-04 As a student, I want to find the responsible department and its location
  so that I know where to go. [Must]
- US-05 As a student, I want to view the required documents and procedures
  so that I can prepare everything before visiting. [Must]
- US-06 As a student, I want to view the fees and working hours of a service
  so that I can plan my visit and payment. [Must]
- US-07 As a student, I want to open the official link of a service
  so that I can use the official channel directly. [Should]
- US-08 As a student, I want to save services as favorites
  so that I can return to them quickly. [Should]
- US-09 As an administrator, I want to add a new service
  so that students can find it in the guide. [Must]
- US-10 As an administrator, I want to update the information of a service
  so that students always see accurate information. [Must]
- US-11 As an administrator, I want to deactivate an obsolete service
  so that students do not see outdated services. [Should]
- US-12 As a student, I want to report incorrect information on a service
  so that the administrator can correct it. [Should]
- US-13 As an administrator, I want to manage service categories
  so that services stay organized and easy to browse. [Should]
- US-14 As a university staff member, I want to review and verify service information
  so that students get reliable information. [Could]
- US-15 As a university staff member, I want to submit service information updates
  so that the administrator can apply them. [Should]

## 3. Acceptance criteria

### US-01 Search university services

```gherkin
Feature: Search university services

  Scenario: A matching service is found
    Given the guide contains the active service "استخراج إفادة قيد"
    When the student searches for "إفادة"
    Then the results list shows "استخراج إفادة قيد"

  Scenario: No service matches the search
    Given no active service contains the word "xyz"
    When the student searches for "xyz"
    Then the results list is empty
    And a message "no matching services" is shown
```

### US-02 Browse services by category

```gherkin
Feature: Browse services by category

  Scenario: Services of a category are listed
    Given the category "شؤون الطلاب" has 2 active services
    When the student selects the category "شؤون الطلاب"
    Then exactly 2 services are listed

  Scenario: A category has no active services
    Given the category "خدمات عامة" has no active services
    When the student selects the category "خدمات عامة"
    Then an empty-category message is shown
```

### US-03 View service details

```gherkin
Feature: View service details

  Scenario: Details of an active service are shown
    Given the active service "استخراج بطاقة الطالب" exists
    When the student opens its details page
    Then the page shows its description, department, location, hours and fees

  Scenario: The service is deactivated
    Given the service "استخراج بطاقة الطالب" was deactivated by the administrator
    When the student opens its details page
    Then a "service not available" message is shown
    And no service data is displayed
```

### US-09 Add a new university service

```gherkin
Feature: Add a new university service

  Scenario: The administrator adds a valid service
    Given the administrator is logged in
    When the administrator submits a service with name "خدمة جديدة", a short description and the category "شؤون الطلاب"
    Then the service is saved
    And it appears in the list of services

  Scenario: A required field is missing
    Given the administrator is logged in
    When the administrator submits a service without a name
    Then the service is not saved
    And an error message asks for the service name

  Scenario: A student tries to add a service
    Given a student is logged in
    When the student sends a request to add a service
    Then the request is rejected with "no permission"
```

### US-10 Update service information

```gherkin
Feature: Update service information

  Scenario: The administrator updates the working hours
    Given the administrator is logged in
    And the service "استخراج إفادة قيد" exists
    When the administrator changes its working hours and saves
    Then students see the new working hours

  Scenario: The official link is invalid
    Given the administrator is editing a service
    When the administrator enters "not-a-link" as the official link and saves
    Then the service is not updated
    And an error message asks for a link starting with http or https
```

## 4. Non-functional requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| NFR-01 | Performance: search results appear within 2 seconds for a catalog of up to 500 services with 50 students searching at the same time | Must |
| NFR-02 | Security: passwords are stored only as hashes, and 100% of requests to administrator functions without an administrator login are rejected | Must |
| NFR-03 | Usability: all pages are right-to-left in Arabic and usable on screens from 360 px to 1920 px wide without horizontal scrolling | Should |
| NFR-04 | Freshness: a service change saved by the administrator is visible to students within 5 seconds | Should |
| NFR-05 | Maintainability: unit tests cover at least 70% of the lines of the service layer | Should |

## 5. MVP scope

The MVP contains the Must stories: US-01, US-02, US-03, US-04, US-05, US-06, US-09 and US-10.

Reason: together they let an administrator publish and maintain the service information, and let a student find and read it. This is the core value of the system and can be built and demonstrated in the available time.

Everything else (US-07, US-08, US-11, US-12, US-13, US-14, US-15) stays in the backlog for later iterations.
