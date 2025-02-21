Welcome to the CS690-VolunteerTrackingProject wiki!

## **The Scenario:**

**A Day in the Life of Maria**

**Morning**

Maria starts her Saturday by helping out at the local animal shelter. After cleaning the kennels and walking the dogs, she heads home feeling accomplished but wonders, “How many hours have I volunteered this month?”
She remembers filling out a form last week for another project but didn’t keep a copy. 

**Late Morning**

While having coffee, Maria gets a message from a friend about joining a tree-planting initiative next weekend. “That sounds amazing,” Maria replies. But she’s unsure if it will overlap with her shift at the food bank.
Maria pulls out her phone, flipping through notes and calendar entries, trying to piece together her commitments. 

**Lunch**

Over lunch, Maria overhears someone at a nearby table talking about their impressive volunteer milestones. “They said they’ve planted over 1,000 trees and helped feed 500 families,” Maria thinks, feeling inspired. “I wish I had a way to track the impact of my work like that.” 

**Afternoon**

Maria spends the afternoon sorting donated clothes at a community center. On her way home, she thinks about how many hours she’s spent volunteering this year and what difference she’s made.
“Maybe I could motivate myself more if I kept track of my hours and the outcomes,” she muses. 

**Evening**

Back home, Maria tries to list all the organizations she’s volunteered for recently. Between scribbled notes and scattered emails, the details are hard to piece together. “I want to see the bigger picture of what I’ve done,” she sighs, resolving to get more organized.

## **Business Requirement:**

BR1: Develop a software solution that enables volunteers to track, manage, and analyze their commitments, time contributions, and impact in an organized and centralized way.


## **Use Cases (UC):**

### UC1: Log/Schedule volunteer hours.

Priority: HIGH

Actor: Volunteer

Description:

The volunteer should be able to log or schedule her volunteer hours, including organization details, date, time, activity type, and expected or actual outcomes. The system will store this information for future reference and reporting.

**Functional Requirements (FR):**

* 

* [FR1.1](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/1):  The system shall allow the volunteer to enter a new volunteer activity with details, including organization name, date, start and end time, type of activity, and expected outcome. 
   * [Prototype: Log Volunteer Activity](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/wiki/Prototype:-Log-Volunteer-Activity)

* [FR1.2](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/2): The system shall provide a calendar-based interface to select the date and time for volunteer activities.
   * [Prototype: Calendar-Based Interface.](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/wiki/Prototype:-Calendar-User-Interface)

* [FR1.3](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/3): The system shall allow the volunteer to edit or delete unconfirmed future schedules before the scheduled date. 

* [FR1.4](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/4): The system shall validate and prevent overlapping volunteer commitments before confirming a new schedule.
 
* [FR1.5](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/5): The system shall provide an optional notes field for additional information about the activity. 

* [FR1.6](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/6): The system shall automatically calculate and store the total hours volunteered per session. 

* [FR1.7](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/7): The system shall allow the volunteer to mark a scheduled event as "Completed" after volunteering. 

* [FR1.8](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/8): The system shall log the actual outcome of the activity after completion (e.g., "Planted 10 trees"). 

* [FR1.9](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/9): The system shall provide a confirmation message upon successful entry of a new volunteer log. 

* [FR1.10](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/10): The system shall provide real-time alerts for upcoming volunteer commitments at configurable intervals (e.g., 24 hours or 1 hour before the event). 
     * [Prototype: Upcoming Commitment Alert](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/wiki/Prototype:-Upcoming-Commitment-Alert)

* [FR1.11](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/6): The system shall allow the volunteer to view and filter his/her past volunteer logs based on date, organization, or activity type. 

* [FR1.12](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/12): The system shall allow the volunteer to export her logged volunteer hours as a CSV or PDF report. 

**Non-Functional Requirements (NFR):**

* [NFR1.1](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/13): (Category: Usability). The system shall provide a mobile-friendly and responsive interface to allow volunteers to log/schedule hours on any device (smartphone, tablet, or desktop). 

* [NFR1.2](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/14): (Category: Performance). The system shall allow volunteers to log their hours within 3 seconds of form submission. 

* [NFR1.3](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/15): (Category: Security). All logged volunteer hours and personal data shall be encrypted (both in transit and at rest). 

* [NFR1.4](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/16): (Category: Security & Privacy). Only the volunteer shall have access to modify or delete their logged hours. No third-party shall have access.

* [NFR1.5](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/17): (Category: Availability). The system shall maintain 99.9% uptime to ensure volunteers can access their logs at any time. 

* [NFR1.6](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/24): (Category: Scalability). The system shall support at least 10,000 volunteers logging hours without performance degradation.

* [NFR1.7](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/19): (Category: Data Integrity). The system shall auto-save draft entries in case of session timeout or accidental exit.

* [NFR1.8](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/20): (Category: Notifications). Volunteers shall receive a confirmation notification after successfully logging volunteer hours. 

* [NFR1.9](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/21): (Category: Accessibility). The system shall comply with [WCAG 2,1 Level AA](https://www.w3.org/TR/WCAG21/) accessibility guidelines to support users with disabilities.

* [NFR1.10](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/22): (Category: Interoperability). The system shall allow logged hours to be exported in CSV, PDF, and Word formats.

* [NFR1.11](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/13): (Category: Data Retention). Volunteer logs shall be stored for at least one year, with an option for the user to export data before deletion. 


### UC2: View upcoming commitments.

Priority: HIGH

Actor: Volunteer

Description:

The volunteer should be able to view a list or calendar of her upcoming volunteer commitments, including organization details, date, time, and activity type. The system will highlight any scheduling conflicts and provide reminders before the event.

**Functional Requirements (FR):**

* [ FR2.1](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/25): The system shall allow the volunteer to view all upcoming volunteer commitments in a list view or calendar view. 

* [FR2.2](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/26): The system shall display the following details for each commitment: organization name, date, time, activity type, and location (if applicable). 

* [FR2.3](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/27): The system shall allow the volunteer to filter upcoming commitments by date range, organization, or activity type. 

* [FR2.4](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/28): The system shall provide a search bar to quickly find a specific commitment. 

* [FR2.5](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/29): The system shall allow the volunteer to edit or delete future commitments before the scheduled date. 

* [FR2.6](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/30): The system shall automatically detect scheduling conflicts and warn the volunteer before saving a new commitment. 

* [FR2.7](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/31): The system shall provide real-time notifications about upcoming commitments (default: 24 hours and 1 hour before). 

* [FR2.8](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/32): The system shall allow the volunteer to customize her notification settings (e.g., choose email, push notifications, or SMS). 

* [FR2.9](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/33): The system shall allow the volunteer to mark a commitment as “Completed” once she has finished the volunteer work. 

* [FR2.10](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/34): The system shall allow the volunteer to export her upcoming schedule as a PDF or Word document.

* [FR2.11](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/35): The system shall provide a summary view of the total hours scheduled for the upcoming month. 

**Non-functional Requirement (NFR):**

* [NFR2.1](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/36): (Category: Usability). The system shall provide a user-friendly and intuitive interface for viewing upcoming commitments in both calendar view and list view. 

* [NFR2.2](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/37): (Category: Performance). The system shall display all upcoming commitments within 2 seconds of the request. 

* [NFR2.3](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/38): (Category: Security). Volunteer schedules shall be securely stored and encrypted, both in transit and at rest. 

* [NFR2.4](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/39): (Category: Privacy). Only the volunteer shall have access to view, modify, or delete their commitments. No third-party access is allowed. 

* [NFR2.5](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/40): (Category: Availability). The system shall maintain 99.9% uptime to ensure volunteers can access their logs at any time. 

* [NFR2.6](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/41): (Category: Scalability). The system shall support at least 10,000 concurrent users viewing their upcoming commitments without performance degradation. 

* [NFR2.7](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/42): (Category: Notifications). The system shall provide automatic reminders for upcoming commitments at configurable intervals (default: 24 hours and 1 hour before event). 

* [NFR2.8](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/43): (Category: Customization). Volunteers shall be able to customize their notification preferences, selecting between email, push notifications, or SMS alerts. 

* [NFR2.9](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/44): (Category: Accessibility). The system shall comply with [WCAG 2.1 Level AA](https://www.w3.org/TR/WCAG21/) accessibility guidelines to support users with disabilities. 

* [NFR2.10](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/45): (Category: Interoperability). The system shall allow logged hours to be exported in CSV, PDF, and Word formats.

* [NFR2.11](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/46): (Category: Data Retention). Volunteer logs shall be stored for at least one year, with an option for the user to export data before deletion.

### UC3: Generate volunteer impact reports.

Priority: MEDIUM

Actor: Volunteer

Description:
The volunteer should be able to generate a summary report of her volunteer activities over a selected period. The system will display total hours volunteered, types of activities completed, milestones achieved, and organizations worked with. The report should be exportable in PDF, CSV, and Word formats.

**Functional Requirements (FR):**

* [FR3.1](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/47): The system shall allow the volunteer to generate a volunteer impact report for a specified date range (e.g., past month, past year, custom range). 
     * [Prototype: Generate Volunteer Impact Report Interface](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/wiki/Prototype:-Generate-Volunteer-Impact-Report-Interface)

* [FR3.2](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/48): The system shall display the following summary statistics in the report: total hours volunteered, types of activities completed, number of events attended, and milestones achieved. 
 
* [FR3.3](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/49): The system shall allow the volunteer to filter the report by organization, activity type, or date range. 

* [FR3.4](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/50): The system shall provide visual representations of impact data, such as bar charts and pie charts for activity breakdown. 

* [FR3.5](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/51): The system shall allow the volunteer to export the report in PDF, CSV, or Word format. 

* [FR3.6](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/52): The system shall track milestones achieved (e.g., "100 hours volunteered" or "50 meals served") and display them in the report. 

* [FR3.7](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/53): The system shall allow the volunteer to share the impact report via email or a downloadable link. 

* [FR3.8](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/54): The system shall provide a "Quick View Dashboard" displaying a real-time summary of total hours and recent activities. 
     * [Prototype: Volunteer Impact Dashboard](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/wiki/Prototype:-Volunteer-Hour--Dashboard)

* [FR3.9](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/55): The system shall allow the volunteer to view detailed breakdowns of activities (e.g., "Planted 200 trees over 5 events"). 

* [FR3.10](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/56): The system shall allow the volunteer to print the report directly from the system. 

**Non-Functional Requirements(NFR):**

* [NFR3.1](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/57): (Category: Usability). The system shall provide a clear and intuitive interface for generating reports, including filtering options and export functionalities. 

* [NFR3.2](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/58): (Category: Performance). The system shall generate a detailed report within 5 seconds, even for large datasets. 

* [NFR3.3](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/59): (Category: Security). All volunteer impact data shall be encrypted both in transit (SSL) and at rest in the database. 

* [NFR3.4](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/60): (Category: Privacy). Only the volunteer shall have access to view, generate, and export their impact reports. No third-party access is allowed. 

* [NFR3.5](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/61): (Category: Availability). The system shall maintain 99.9% uptime, ensuring volunteers can generate reports at any time. 

* [NFR3.6](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/62): (Category: Scalability). The system shall support at least 10,000 volunteers generating reports simultaneously without performance degradation. 
 
* [NFR3.7](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/63): (Category: Data Integrity). The system shall ensure accurate and real-time calculations of volunteer hours, milestones, and activities. 

* [NFR3.8](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/64): (Category: Notifications). The system shall notify the volunteer once their report is generated and available for download. 

* [NFR3.9](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/65): (Category: Accessibility). The system shall comply with [WCAG 2.1 Level AA ](https://www.w3.org/TR/WCAG21/) accessibility guidelines to ensure usability for all volunteers, including those with disabilities. 

* [NFR3.10](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/66): (Category: Interoperability). The system shall allow reports to be exported in CSV, PDF, and Word formats for compatibility with external applications. 

* [NFR3.11](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/67): (Category: Data Retention). Volunteer impact reports shall be stored for at least one year, with an option to export data before deletion. 

### UC4: Edit/Delete Volunteer Logs

Priority: Medium

Actor: Volunteer

Description:

The volunteer should be able to edit or delete her past and future volunteer logs. The system will ensure that only future commitments can be deleted, while past records can be edited but not removed to maintain data integrity.

**Functional Requirements (FR):**

* [FR4.1](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/68): The system shall allow the volunteer to view a list of past and future volunteer logs. 

* [FR4.2](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/69): The system shall allow the volunteer to search for a specific log using date, organization, or activity type. 

* [FR4.3](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/70): The system shall allow the volunteer to edit the details of a past volunteer log, including activity type, hours volunteered, and outcome. 

* [FR4.4](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/71): The system shall prevent the volunteer from editing the date and time of a past volunteer log to maintain historical accuracy. 

* [FR4.5](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/72): The system shall allow the volunteer to delete future volunteer commitments but not past records. 

* [FR4.6](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/73): The system shall display a confirmation message before deleting any volunteer log. 

* [FR4.7](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/74): The system shall allow the volunteer to edit upcoming commitments, including date, time, organization, and activity type. 

* [FR4.8](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/75): The system shall check for scheduling conflicts when the volunteer edits an upcoming commitment and display a warning if conflicts exist. 

* [FR4.9](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/76): The system shall provide a history of edits, allowing the volunteer to track changes made to his/her logs. 

* [FR4.10](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/77)The system shall allow the vollunteer to restore a deleted log within 30 days. 

* [FR4.11](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/78): The system shall provide a notification confirming successful edits or deletions. 

**Non-Functional Requirements (NFR):**

* [NFR4.1](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/79): (Category: Usability). The system shall provide a clear and intuitive interface for editing and deleting volunteer logs. 

* [NFR4.2](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/80): (Category: Performance). The system shall allow volunteers to edit or delete a log within 3 seconds of submitting the request.

* [NFR4.3](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/81): (Category: Security). All edits and deletions shall be logged and tracked for audit purposes. 

* [NFR4.4](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/82): (Category: Security & Privacy). Only the volunteer shall have access to edit or delete their logs. No external entity shall have modification rights. 

* [NFR4.5](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/83): (Category: Availability). The system shall maintain 99.9% uptime, ensuring volunteers can edit or delete logs at any time. 

* [NFR4.6](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/84): (Category: Scalability). The system shall support at least 10,000 volunteers editing or deleting logs simultaneously without performance degradation. 

* [NFR4.7](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/85): (Category: Data Integrity). The system shall prevent editing the date/time of past logs, ensuring historical accuracy.

* [NFR4.8](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/86): (Category: Notifications). The system shall send a confirmation message after a log is edited or deleted.

* [NFR4.9](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/87): (Category: Accessibility). The system shall comply with [WCAG 2.1 Level AA](https://www.w3.org/TR/WCAG21/) accessibility guidelines, ensuring usability for all volunteers. 

* [NFR4.10](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/88): (Category: Interoperability). The system shall allow volunteers to export their edited logs as CSV, PDF, or Word. 

* [NFR4.11](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/89): (Category: Data Retention). Deleted logs shall be stored in a recovery archive for 30 days before permanent deletion. 

### UC5: Export data.

Priority: Low

Actor: Volunteer

Description:
The volunteer should be able to export her volunteer data in various formats, including CSV, PDF, and Word. The system will allow her to customize what data to include (e.g., specific date range, organizations, activity types) and ensure the exported file is properly formatted.

**Functional Requirements (FR):**

* [FR5.1](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/90): The system shall allow the volunteer to export his/her volunteer logs in CSV, PDF, and Word formats. 

* [FR5.2](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/91): The system shall allow the volunteer to select a date range for the exported data. 
 
* [FR5.3](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/92): The system shall allow the volunteer to filter export data by organization, activity type, or milestones achieved. 

* [FR5.4](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/93): The system shall ensure that exported CSV files are properly formatted for easy import into spreadsheets. 

* [FR5.5](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/94): The system shall ensure that exported PDF files include headers, structured tables, and summary statistics. 

* [FR5.6](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/95): The system shall provide a preview option before exporting the data. 

* [FR5.7](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/96): The system shall allow the volunteer to choose the file name for the exported file. 

* [FR5.8](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/97): The system shall send a confirmation notification once the data has been successfully exported. 

* [FR5.9](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/98): The system shall allow the volunteer to download the exported file immediately or receive it via email. 

* [FR5.10](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/99): The system shall provide an option to export all available volunteer logs with one click.

**Non-Functional Requirements (NFR):**

* [NFR5.1](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/100): (Category: Usability). The system shall provide a simple and intuitive interface for selecting export options. 

* [NFR5.2](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/101): (Category: Performance). The system shall generate an export file within 5 seconds, even for large datasets. 

* [NFR5.3](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/102): (Category: Security). Exported data shall be protected from unauthorized access, ensuring only the volunteer can download or receive their data. 

* [NFR5.4](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/103): (Category: Privacy). The system shall allow the volunteer to choose whether to store exported data within the system or delete it immediately after download. 

* [NFR5.5](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/104): (Category: Availability). The system shall maintain 99.9% uptime, ensuring the volunteer can export data at any time. 

* [NFR5.6](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/105): (Category: Scalability). The system shall support at least 10,000 concurrent data export requests without performance degradation. 

* [NFR5.7](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/106): (Category: Data Integrity). The system shall ensure correct formatting of exported CSV, PDF, and Word files to avoid data corruption. 

* [NFR5.8](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/107): (Category: Notifications). The system shall send a confirmation message after a successful data export. 

* [NFR5.9](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/108): (Category: Accessibility). The system shall comply with [WCAG 2.1 Level AA](https://www.w3.org/TR/WCAG21/) accessibility standards, ensuring usability for volunteers with disabilities. 

* [NFR5.10](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/109): (Category: Interoperability). Exported files shall be compatible with external applications, ensuring they can be opened in spreadsheet tools, PDF readers, and word processors.

* [NFR5.11](https://github.com/rommeldijon/CS690-VolunteerTrackingSytemProject/issues/110): (Category: Data Retention). Exported files shall be stored temporarily (e.g., 24 hours) for re-download, after which they are deleted automatically. 
