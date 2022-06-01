Welcome to the AI4GoodE1 wiki! Information regarding the development and use of this project will be outlined here. 

Exploring the problem space:
* Initial idea of doing live fraud detection during phone calls.
* Extended concept to include voicemail, SMS, email, and social media DMs or posts. 
* We are aware that ML methods are already being applied in fraud detection, so we brainstormed methods to set our approach apart and iterate on existing tools. 
* Thought about focusing our work around supporting a specific user base (ex. seniors). 
* Suggested taking the application in an educational direction where the software detects fraud, but also shows the user why something is fraudulent (relates to AI explainability). 
* By focusing on teaching the users to detect fraud, they can hopefully become data sponsors as well by submitting content they have flagged as fraudulent to the app. 
* Our first mentor Sara suggested choosing one kind of data and an algorithm we are confident will work, get everything working with those, then expand it to include other kinds of data or try other algorithms that may be more efficient. 

Current working concept:
* An application that the user can paste an email (or SMS) into to find out if that message is fraudulent. The app will process the content and flag it as safe or fraudulent, as well as provide a report rating to what degree portions of the message present as fraudulent. 
* Ex. the user enters an email that was sent from “[computer1@hotmail.com](mailto:computer1@hotmail.com)” and in the report the app indicates “[computer1@hotmail.com](mailto:computer1@hotmail.com)” has a fraudulence rating of 8/10.

App features we hope to include as well:
* A self reporting mechanism so users can report things they recognize as fraudulent.
* An initial query step Ex. the user submits an email and the app asks if the user recognizes the sender email address, if the user has had any interaction with any companies referenced in the email prior to this email, etc.
* A content machine step where the app checks if this exact message has already been flagged as fraudulent in order to save computational resources.
