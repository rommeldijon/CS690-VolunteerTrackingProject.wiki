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

The volunteer should be able to log or schedule his/her volunteer hours, including organization name, date, time, activity type, and expected or actual outcomes. The system will store this information for future reference and reporting.

**Functional Requirements (FR):**

* [FR1.0: Require Volunteer Sign-In to Access the System.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/1)

* [FR1.1: Allow Volunteers to Log a New Volunteer Activity.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/2)

* [FR1.2: Allow Volunteers to View & Edit Scheduled Hours Before the Event.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/3)

* [FR1.3: Allow Volunteers to Mark an Activity as Completed.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/4)

* [FR1.4: Provide Basic Scheduling Conflict Detection.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/5)
 
* [FR1.5: Provide Real-Time Reminders Before a Scheduled Commitment.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/6)

* [FR1.6: Allow Viewing Past Volunteer Logs.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/7)

**Non-Functional Requirements (NFR):**

* [NFR1.1: Ensure the System is Mobile-Friendly and Responsive.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/8)

* [NFR1.2: Ensure Logging Hours is Processed Within 3 Seconds.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/9)

* [NFR1.3: Securely Store and Encrypt All Volunteer Data.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/10)

* [NFR1.4: Restrict Edit/Delete Access to the Volunteer Only.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/11)

### UC2: View upcoming commitments.

Priority: HIGH

Actor: Volunteer

Description:

The volunteer should be able to view upcoming commitments in a list or calendar format. The system will highlight scheduling conflicts and send reminders before events.

**Functional Requirements (FR):**

* FR2.1: The system shall allow the volunteer to view upcoming commitments in a simple list or calendar format.

* FR2.2: The system shall display the organization name, date, time, and activity type for each commitment.

* FR2.3: The system shall highlight scheduling conflicts when two commitments overlap.

* FR2.4: The system shall send reminders before a scheduled commitment (default: 24 hours and 1 hour before the event).

* FR2.5: The system shall allow the volunteer to edit or cancel future commitments before the event.

**Non-functional Requirement (NFR):**

* NFR2.1: The system shall display all upcoming commitments within 2 seconds.

* NFR2.2: The system shall store all volunteer commitments securely.

* NFR2.3: The system shall send automated reminders (email or notification) before events.

* NFR2.4: The system shall be mobile-friendly and responsive.

### UC3: Generate volunteer impact reports.

Priority: MEDIUM

Actor: Volunteer

Description:

The volunteer should be able to generate a summary report of activities over a selected period.

**Functional Requirements (FR):**

* FR3.1: The system shall allow the volunteer to generate a summary report (total hours, activities).

* FR3.2: The system shall allow the volunteer to filter reports by date range.

* FR3.3: The system shall allow exporting reports in PDF format.

**Non-Functional Requirements(NFR):**

* NFR3.1: The system shall generate reports within 5 seconds.

* NFR3.2: Reports shall be securely stored for one year.

* NFR3.3: The system shall notify the volunteer when the report is ready.

### UC4: Edit/Delete Volunteer Logs

Priority: Medium

Actor: Volunteer

Description:

The volunteer should be able to edit past logs or delete future commitments.

**Functional Requirements (FR):**

* FR4.1: The system shall allow the volunteer to view and edit past logs.

* FR4.2: The system shall allow the volunteer to delete future commitments.

* FR4.3: The system shall display a confirmation message before deleting any log.

* FR4.4: The system shall provide a history of edits to track changes.

**Non-Functional Requirements (NFR):**

* NFR4.1: The system shall ensure all edits and deletions are tracked.

### UC5: Export data.

Priority: Low

Actor: Volunteer

Description:

The volunteer should be able to export volunteer logs and reports.

**Functional Requirements (FR):**

* FR5.1: The system shall allow the volunteer to export volunteer logs in PDF format.

* FR5.2: The system shall allow exporting logs based on a selected date range.


**Non-Functional Requirements (NFR):**

* NFR5.1: The system shall generate an export file within 5 seconds.

* NFR5.2: Exported files shall be formatted for external applications.