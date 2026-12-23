## Suggested Clarifications

### 1. Officer Case Limit

Use five active cases per officer as the default. If limits can be set by both station and rank, decide which setting takes priority when both apply.

### 2. Clerk Verification

Add `Unable to reach` as a verification outcome. Define when the clerk should try again and who handles the complaint if the citizen still cannot be reached.

### 3. Staff Handoff

Start with this proposed workflow: the admin assigns the complaint to a station, the clerk verifies it, and an officer receives the case after verification. Define who selects the officer and when the officer can first view the complaint.

### 4. Complaint Status and Permissions

List which status changes each role can make. For example, the assigned officer can request more evidence, which moves the case to `Awaiting evidence`. Define what happens to the status when the citizen uploads the evidence.

### 5. Submission Retry

If the complaint was saved but the connection dropped before the citizen received the acknowledgement, retrying the same submission should return the original complaint ID and create only one record.

### 6. Sensitive Complaints Involving Minors

Define which staff members can view these complaints and what they should do if contacting a guardian could put the minor at risk. Use fictional data during demos.

### 7. Performance Testing

Choose which page to measure against the three-second goal. Record the test device, network conditions, and number of concurrent users so you can repeat the test.



## Requirements

### 1. Functional Requirements
#### a. Citizen
1. Register and log in with email or mobile number and a password, with forgot password and reset.
2. DOB at registration, and accounts under 18 are marked as minors.
3. Mobile number verified by a one-time code before filing.
4. File a complaint in their own language, typed or by voice.
5. Review and confirm the transcribed text before submitting.
6. Attach evidence: photos, video or documents.
7. Pick the incident location on a map.
8. Download a PDF acknowledgement with a unique complaint ID.
9. Track status and see the full case history.
10. Get notifications on every status change.
11. Add more evidence when requested.
12. Withdraw a complaint.
13. Daily complaint limit per account, and Captcha at registration.
#### b. Administrator
1. Login with ID, password, and a second security code.
2. Separate dashboard showing active, resolved and unassigned case counts.
3. Pending cases view with ageing, so the admin sees which cases have been stuck longest.
4. Register officers and clerks and issue their ID and credentials.
5. Assign cases to a station or officer based on incident location.
6. Maximum five active cases per officer, and the system blocks a sixth.
7. Reassign cases that an officer sends back.
8. Search and filter all cases by status, area or crime type.
9. The admin cannot reject a case.
10. Each officer has a rank: constable, head constable, SI and above.
11. Each crime type has a minimum rank. The admin can only assign officers who qualify.
12. The case limit per officer is configurable per station or per rank, not fixed at five.
13. If every qualified officer is at the limit, the case waits in the station queue, flagged unassigned.
14. After 24 hours, or right away for high urgency, the system suggests the nearest station with free qualified officers, and the admin approves the move.
#### c. Station Clerk
1. Get a notification when the admin assigns a case to their station.
2. Sees a verification queue of newly assigned cases.
3. Calls the citizen and marks the case genuine or fake.
4. For minors, the call can go the guardian number.
5. Must write a reason when marking a case fake.
6. Can add an optional call note for genuine case.
7. Genuine cases move on to the officer.
#### d. Police Officer
1. See only their own cases.
2. Update the case status.
3. Adds investigation notes.
4. Requests more evidence from the citizen, which sets a 15 day deadline.
5. See overdue cases flagged on their list, and can call the citizen directly.
6. Sends a case back to the admin for a wrong area, with a reason.
7. Close the case with a final report.
8. Search and filters their cases by status or crime type.
#### e. Minors
1. Anyone under 18 can register, and the account is marked as a minor.
2. Guardian contact is optional for teenagers and required for young children.
3. Sensitive complaint types, like abuse, are high priority with restricted visibility.
4. Stricter privacy for minors data and nothing is shown publicly.
5. Suspicious cases from minors get a guide follow-up, not a penalty flag.
#### f. AI Features
1. Language detection.
2. Translate to English, keeping the original text.
3. Summary of long complaints.
4. Crime type classification.
5. Urgency scoring.
6. AI only suggests, and the clerk or officer can always correct it. AI never marks a case fake or closes one.
7. Classification suggest the crime type and severity, which feeds the rank-based assignment.
#### g. System Rules
1. One shared app for clerk and officer, with role-based access control.
2. Location is stored as latitude and longitude.
3. When evidence is requested, the case becomes “awaiting evidence” with a 15 day deadline.
4. Reminders go the citizen at day 1, 3, 7, and before the deadline.
5. After deadline the case is flagged overdue and never auto-closes.
6. Audit log: every status change records who did it and when.
### Non-functional Requirements
#### Security
1. Passwords are stored only as hashes, so nobody can ever see them, not even the admin.
2. Evidence is visible only to the citizen who upload it, the assigned clerk and officer, and the admin.
3. Every role gets only the access it needs.
4. All traffic goes over HTTPS.
5. Login session use tokens that expire.
6. Evidence file are stored privately, with file type and size checks.
7. Every access to a sensitive case is written to the audit log.
#### Performance
1. Pages load in about three seconds.
2. The system handles a few hundred users at once.
# Availability & Reliability
1. The app is available almost all the time.
2. A complaint is always saved, even if the AI service is down.
3. If translation fails or the AI isn’t confident, the case is flagged “need manual translation” and goes to a human.
4. The citizen still gets the acknowledgement and complaint ID.
5. If the connection drops, a half-filled complaint is saved as a draft.
#### Usability
1. The app supports Indian language in its screen, not just in complaints.
2. It works well on mobile phones, since most citizens will use a phone.
3. Voice input is available for people who can’t type easily.
4. The screens are simple enough for a first-time user, with clear error messages.
#### Privacy
1. Complaint data is visible only to the roles that need it.
2. Minor’s data gets stricter access and is never shown publicly.
3. Personal data such as phone number is stored securely, and used only for case work.
Data and Maintenance
1. Evidence files are stored privately, with the database holding only the links.
2. The database is backed up regularly.
3. The code is organized in clear modules, so each feature can be added or changed on its own.
4. Errors are logged, so problem can be traced.
