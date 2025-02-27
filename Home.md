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

BR1: Develop a simple and user-friendly software solution that allows volunteers to log, manage, and analyze their volunteer activities in a centralized way to see the impact of their contributions to each organization.


## **Use Cases (UC):**

### UC1: Log Volunteer Activities.

Priority: HIGH

Actor: Volunteer

Description:

Volunteers can log their activities, including date, time, organization, and type of activity.

**Functional Requirements (FR):**

* [FR1.0: Volunteer Sign-in to the system.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/1)

    * [Prototype: Log-in Interface](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Prototype:-Log%E2%80%90In-Interface)

* [FR1.1: Volunteer selects a task to perform](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/36)

    * [Task Selection Interface](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Prototype:-Task-Selection-Interface)

* [FR1.2: Volunteers can log new activities.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/2)

    * [Prototype: Schedule New Activity Interface](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Prototype:-Schedule-New-Activity-Interface)

* [FR1.3: Volunteers can edit activity logs, including canceling or rescheduling.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/3)

    * [Prototype: Upcoming Activities Interface - See Edit or Cancel buttons](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Prototype:-Upcoming-Activities-Interface-Prototype)

* [FR1.4: Provide Basic Scheduling Conflict Detection](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/5)

    * [Prototype: New-Scheduling-Conflict-Warning](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Prototype:-New-Scheduling-Conflict-Warning)

* [FR1.5: Allow Volunteers to Mark an Activity as Completed](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/4) 

    * [Prototype: Upcoming Activities Interface - See Completed Checkbox](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Prototype:-Upcoming-Activities-Interface-Prototype)

**Non-Functional Requirements (NFR):**

* [NFR1.1: Logging and editing activities should process within 3 seconds.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/9)

* [NFR1.2: Volunteer activity data must be securely stored and encrypted.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/10)

### UC2: View Upcoming Activities.

Priority: HIGH

Actor: Volunteer

Description:

Volunteers can see their upcoming activities in a simple list.

**Functional Requirements (FR):**

* [FR2.1: Display a list of upcoming activities with date, time, and organization name.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/12)
    * [Prototype: Upcoming Activities Interface](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Prototype:-Upcoming-Activities-Interface-Prototype)
* [FR2.2: Highlight scheduling conflicts when two commitments overlap.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/14)

    * [Prototype: Upcoming Schedule Conflict Warning](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Prototype:-Upcoming-Schedule-Conflict-Warning)

**Non-functional Requirement (NFR):**

* [NFR2.1: Upcoming activities should load within 2 seconds.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/17)

* [NFR2.2: Send Automated Reminders Before Events.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/19)

    * [Prototype: Activity Reminder Alert](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Prototype:-Activity-Reminder-Alert)

### UC3: Track Volunteer Impact.

Priority: MEDIUM

Actor: Volunteer

Description:

Volunteers can see a summary of their contributions over time.

**Functional Requirements (FR):**

* [FR3.1: Allow Volunteers to Generate a Summary Report.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/21)

    * [Prototype: Generate Summary Report](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Prototype:-Generate-Summary-Report)

* [FR3.2: Allow Filtering Reports by Date Range.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues)
    * [Prototype: Generate Summary Report - See Date Range Option](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Prototype:-Generate-Summary-Report)

**Non-Functional Requirements(NFR):**

* [NFR3.1: Impact summary should be generated within 5 seconds.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/24)
* [NFR3.2: The system should ensure secure storage of volunteer data.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/25)

### UC4: Logging off the system.

Priority: HIGH

Actor: Volunteer

Description:

Volunteers can securely log off the system.

**Functional Requirements (FR):**

* [FR4.1: The volunteer shall be able to log off from the system by choosing the "Log off" button.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/37)

    * [Prototype: Task Selection Interface - See Log Off Button](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Prototype:-Task-Selection-Interface)

* [FR4.2: The system shall terminate the user session securely upon logging off.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/38)

* [FR4.3: The system shall redirect the user to the login page after a successful logoff.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/39)

**Non-Functional Requirements(NFR):**

* [NFR4.1: The logoff process shall not take more than 2 seconds.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/40)

* [NFR4.2: The system shall prevent unauthorized access after logoff.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/41)

* [NFR4.3: The user interface shall display a clear confirmation message before logging off.](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/issues/42)

    * [Prototype: Log Off Warning](https://github.com/rommeldijon/CS690-VolunteerTrackingProject/wiki/Prototype:-Logging-Off-Warning)

## **Constraints:**

The constraint for this project is that the system must be developed using:

* .NET (dotnet)Version 8 as the backend framework.

* A console-based user interface for interacting with the system.