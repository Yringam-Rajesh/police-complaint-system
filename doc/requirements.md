AI-Powered Multilingual Police Complaint Management and Assistance System
Project requirements for a final-year prototype built with MongoDB, Express, React, and Node.js. The system lets citizens submit complaints in their own language and track them as administrators, station clerks, and officers handle the case. Develop and demonstrate the prototype using fictional complaint data.
Functional requirements
Citizen accounts and complaint submission
- Citizens can register and sign in with an email address or mobile number and a password. Provide a forgot-password and reset flow.
- Collect date of birth at registration and mark users under 18 as minors. Require a registration CAPTCHA and verify the mobile number with a one-time code before allowing a complaint submission.
- Citizens can type or dictate a complaint in their own language. For voice submissions, let the citizen review, correct, and confirm the transcript before filing.
- Citizens can attach photos, videos, or documents and select the incident location on a map. Store latitude and longitude.
- After saving a complaint, provide a unique complaint ID and a downloadable PDF acknowledgement.
- Citizens can see their case status and history, receive a notification on every status change, add requested evidence, and withdraw a complaint. Apply a daily complaint limit per account.
Administrator
- Require an ID, password, and a second security code to sign in.
- Show counts for active, resolved, and unassigned cases. In the pending view, show how long each case has been waiting. Support search and filters by status, area, and crime type.
- Register officers and clerks and issue staff IDs and credentials.
- Assign a case to a station or officer based on the incident location. Reassign cases returned by officers. Administrators have assignment authority. Case rejection is outside their permissions.
- Record officer ranks, including constable, head constable, sub-inspector, and above. Each crime type has a minimum rank and an officer must meet it to receive the case.
- Keep the case in the station queue marked unassigned if every qualified officer has reached the applicable workload limit.
- After 24 hours in that queue, or immediately in a high-urgency case, suggest the nearest station with an available qualified officer. An administrator approves the move.
Station clerk
- Notify the clerk when a case is assigned to the clerk's station and list new cases in a verification queue.
- The clerk calls the citizen and records the verification outcome. For a minor, the clerk may contact the guardian under the applicable contact rules.
- The clerk must record a reason when marking a complaint as false and may add a call note for a complaint marked genuine. Complaints confirmed by the clerk proceed to the officer.
Police officer
- Officers can view only their assigned cases and can search or filter them by status or crime type.
- Officers can update case status, add investigation notes, and request more evidence from the citizen.
- Show overdue evidence requests in the officer's list. Officers can call citizens for follow-up.
- An officer can return a case to the administrator with a reason if the case belongs to a different area. Case closure requires a final report.
Minor accounts and sensitive complaints
- People under 18 can register. The notes call for guardian contact to be optional for teenagers and required for younger children.
- Give sensitive complaints, including abuse reports, high priority and restricted visibility. Keep minors' data private and apply stricter access controls.
- Use guided follow-up when a minor's complaint requires additional verification. Avoid applying a penalty flag for that reason.
AI assistance
- Detect the complaint language. Translate it into English while preserving the original text.
- Summarise lengthy complaints and suggest crime type, severity, and urgency. Crime type and severity suggestions can inform rank-based assignment.
- Clerks or officers can correct AI outputs. Case verification and closure remain staff actions.
Shared case rules
- Clerks and officers use the same application with role-based access.
- A request for evidence sets the case to Awaiting evidence with a 15-day deadline. Notify the citizen on days 1, 3, and 7 and again before the deadline.
- Flag missed evidence deadlines as overdue and keep the case open.
- Record every status change in the audit log with the actor and timestamp.
Non-functional requirements
Security and privacy
- Store passwords as hashes, serve deployed application traffic over HTTPS, and use expiring session tokens.
- Limit complaint access to users who need it. Evidence access is restricted to the citizen who uploaded it, the assigned clerk and officer, and authorised administrators, subject to stricter rules for sensitive cases.
- Store evidence files privately, validate file types and sizes, and keep file references in the database.
- Log each access to a sensitive case. Protect contact details such as phone numbers and use them only for case work.
Reliability and performance
- Save the original complaint and issue its acknowledgement and ID independently of the AI service. If translation fails or is flagged as uncertain, route it to a human for translation.
- Preserve a partially completed complaint as a draft if connectivity drops.
- Aim for page loads of about three seconds and support a few hundred concurrent users. The uptime target and test conditions still need to be set.
- Back up the database regularly, organise code into feature modules, and log errors so problems can be traced.
Usability
- Support Indian languages in the interface as well as in complaint text.
- Make the interface usable on mobile phones. Provide voice input, clear error messages, and steps a first-time user can follow.
First demo and acceptance criteria
Use a test citizen account with a pre-verified mobile number to submit a fictional, typed complaint in Telugu.
- A valid submission stores the original text, assigns a unique ID, and displays the ID after the save succeeds.
- Blank text or an unverified account does not create a complaint.
- If the save cannot be confirmed, show an error and withhold the success acknowledgement.
Rules to clarify before implementation
- Officer workload. The notes list both a five-case maximum and a configurable limit per station or rank. Confirm the intended rule before coding it.
- Staff handoff. Confirm when an officer is selected, when they gain access, and how a clerk records an unsuccessful contact attempt.
- Guardian contact. Define the age cutoff and when contacting a guardian is appropriate, including sensitive complaints.
- Limits and deadlines. Set the daily filing cap and the exact time for the final evidence reminder.
  



GPT-6.2 Sol Medium
