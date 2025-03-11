## MicroSprints Index

* ##### [MicroSprint 5](https://github.com/ISIS3510-S2-G23/project_documentation/wiki/MS5)
* ##### [MicroSprint 6](https://github.com/ISIS3510-S2-G23/project_documentation/wiki/MS6)
* ##### [MicroSprint 7](https://github.com/ISIS3510-S2-G23/project_documentation/wiki/MS7)
* ##### [MicroSprint 8](https://github.com/ISIS3510-S2-G23/project_documentation/wiki/MS8)

## Content

### Business questions (BQs) to implement/implemeted in Analytics Pipeline

| **Type** | **Question** | **Purpose** |
|------|----------|---------|
| 1 | What is the most common reason for app terminations (e.g., force closes, out-of-memory errors)? | As a development team, this helps us determine where we should focus our efforts to improve app performance |
| 2 | How many days have passed since the last post interaction (post/comment) by the user? | It allows both the users and the development team to understand variance in engagement. For the business, it helps identify which users have had a decline in engagement. For users, it incentivizes them to participate again  |
| 2 | What is the most popular tag among users? | If we know that they are important tags, we can invest more resources in increasing their visualization. The most significant tags indicate to third parties what types of products users may be interested in |
| 3 |  How many posts include media (video, images)?  | This helps determine whether users actively engage with multimedia or if we should limit media upload options |
| 3 | Which is the least used settings feature? | It helps us decide whether specific personalization features are necessary for improving user experience.   |
| 5 | How many users interact with upvotes or comments on posts? | This helps measure engagement with upvoting features to refine ranking algorithms for relevant tips. Additionally, it identifies products related to sustainable living that may interest users, offering potential monetization opportunities.|

### Analytics pipeline (AP) design

//TODO

### Architectural design (AD)

//TODO

Implemented architectural patterns on the design
> 1. Model, View, Viewmodel (MVVM)
> 2. Application Service
> 3. Factory
> 4. Repository
> 5. Provider

###  List of implemented features (IF)

| Implemented feature | functionality specialization | Description |
| --- | --- | --- |
| Adding photos from camera on posts | uses a sensor in the phone | User can upload a photo taken by the phone's camera for uploading the image on the post |
| Home/posts page | answers type 2 question | We can see the most popular tags among users, interactions with the UI demonstrating the general UX and how our users interact generally with the app |
| Challenges suggestions based on user's location | is context aware | Use sensors to perceive a situation, match sensory stimuli to a context, trigger actions based on the recognized context and adapt their behavior based on changes in their operating context |
| Object recognition for validating challenges | is considered smart feature | Uses 'intelligent' image recognition mixed with the camera's sensor to recognize what object we are recycling, and validates with geolocalization if the user is in the correct location |
| Login/Signup | allows users authentication | Implements authentication with email and password |
| Points near me using Google Maps services | uses external services | Uses Google Maps services to know what recycling points are near me |

### Ethics video

//TODO