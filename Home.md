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

BR1: Develop a simple and user-friendly software solution that allows volunteers to log, manage, and analyze their volunteer activities in a centralized way.


## **Use Cases (UC):**

### UC1: Log Volunteer Activities.

Priority: HIGH

Actor: Volunteer

Description:

Volunteers can log their activities, including date, time, organization, and type of activity.

**Functional Requirements (FR):**

* FR1.0: Volunteer Sign-in to the system.

* FR1.1: Volunteers can log new activities.

* FR1.2: Volunteers can edit activity logs.

* FR1.3: Past logs can be viewed.

* FR1.4: Future commitments can be canceled or rescheduled.

**Non-Functional Requirements (NFR):**

* NFR1.1: Logging and editing activities should process within 3 seconds.

* NFR1.2: The system should be mobile-friendly and responsive.

* NFR1.3: Volunteer activity data must be securely stored and encrypted.

### UC2: View Upcoming Activities.

Priority: HIGH

Actor: Volunteer

Description:

Volunteers can see their upcoming activities in a simple list.

**Functional Requirements (FR):**

* FR2.1: Display a list of upcoming activities with date, time, and organization name.
* FR2.2: Highlight scheduling conflicts when two commitments overlap.

**Non-functional Requirement (NFR):**

* NFR2.1: Upcoming activities should load within 2 seconds.

* NFR2.2: The system must be mobile-friendly and accessible on all devices.

### UC3: Track Volunteer Impact.

Priority: MEDIUM

Actor: Volunteer

Description:

Volunteers can see a summary of their contributions over time.

**Functional Requirements (FR):**

* FR3.1: Display total hours volunteered and the number of activities completed.

* FR3.2: Show an impact summary (e.g., "5 food bank shifts completed").

**Non-Functional Requirements(NFR):**

* NFR3.1: Impact summary should generate within 5 seconds.

* NFR3.2: The system should ensure secure storage of volunteer data.

### UC4: Export Volunteer Data.

Priority: Low

Actor: Volunteer

Description:

The volunteer should be able to export volunteer logs and reports.

**Functional Requirements (FR):**

* FR4.1: Volunteers can export logs in PDF format.
* FR4.2: Allow exporting logs for a selected date range.

**Non-Functional Requirements (NFR):**

* NFR4.1: Export files should generate within 5 seconds.
* NFR4.2: Ensure exported files are formatted for easy readability.

