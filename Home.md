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

* [FR2.1: Allow Volunteers to View Upcoming Commitments in a Simple List or Calendar Format.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/12)
* [FR2.2: Display Organization Name, Date, Time, and Activity Type for Each Commitment.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/13)

* [FR2.3: Highlight Scheduling Conflicts When Two Commitments Overlap](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/14)

* [FR2.4: Send Reminders Before a Scheduled Commitment.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/15)

* [FR2.5: Allow Volunteers to Edit or Cancel Future Commitments.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/16)

**Non-functional Requirement (NFR):**

* [NFR2.1: Display Upcoming Commitments Within 2 Seconds.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/17)ments within 2 seconds.

* [NFR2.2: Securely Store Volunteer Commitments.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/18)

* [NFR2.3: Send Automated Reminders Before Events.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/19)

* [NFR2.4: Ensure the System is Mobile-Friendly and Responsive.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/20)

### UC3: Generate volunteer impact reports.

Priority: MEDIUM

Actor: Volunteer

Description:

The volunteer should be able to generate a summary report of activities over a selected period.

**Functional Requirements (FR):**

* [FR3.1: Allow Volunteers to Generate a Summary Report.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/21)

* [FR3.2: Allow Filtering Reports by Date Range.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/22)

* [FR3.3: Allow Exporting Reports in PDF Format.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/23)

**Non-Functional Requirements(NFR):**

* [NFR3.1: Ensure Reports Generate Within 5 Seconds.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/24)

* [NFR3.2: Securely Store Reports for One Year.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/25)

* [NFR3.3: Notify Volunteers When Their Report is Ready.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/26)

### UC4: Edit/Delete Volunteer Logs

Priority: Medium

Actor: Volunteer

Description:

The volunteer should be able to edit past logs or delete future commitments.

**Functional Requirements (FR):**

* [FR4.1: Allow Volunteers to View and Edit Past Logs.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/27)

* [FR4.2: Allow Volunteers to Delete Future Commitments.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/28)

* [FR4.3: Display Confirmation Before Deleting Any Log.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/29)

* [FR4.4: Provide a History of Edits to Track Changes.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/30)

**Non-Functional Requirements (NFR):**

* [NFR4.1: Ensure All Edits and Deletions Are Tracked.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/31)

### UC5: Export data.

Priority: Low

Actor: Volunteer

Description:

The volunteer should be able to export volunteer logs and reports.

**Functional Requirements (FR):**

* [FR5.1: Allow Volunteers to Export Volunteer Logs in PDF Format.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/32)

* [FR5.2: Allow Exporting Logs Based on a Selected Date Range.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/33)


**Non-Functional Requirements (NFR):**

* [NFR5.1: Generate Export File Within 5 Seconds.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/34)

* [NFR5.2: Ensure Exported Files Are Formatted for External Applications.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/35)