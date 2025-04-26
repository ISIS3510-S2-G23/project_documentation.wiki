## MicroSprints Index

* ##### [MicroSprint 5](https://github.com/ISIS3510-S2-G23/project_documentation/wiki/MS5)
* ##### [MicroSprint 6](https://github.com/ISIS3510-S2-G23/project_documentation/wiki/MS6)
* ##### [MicroSprint 7](https://github.com/ISIS3510-S2-G23/project_documentation/wiki/MS7)

## Content

### Business questions (BQs) to implement/implemeted in Analytics Pipeline

| **Type** | **Question** | **Purpose** |
|------|----------|---------|
| 1 | What is the most common reason for app terminations (e.g., force closes, out-of-memory errors)? | As a development team, this helps us determine where we should focus our efforts to improve app performance |
| 2 | How many days have passed since the last post interaction (post/comment) by the user? | It allows both the users and the development team to understand variance in engagement. For the business, it helps identify which users have had a decline in engagement. For users, it incentivizes them to participate again  |
| 2 | What is the most popular tag among users? | If we know that they are important tags, we can invest more resources in increasing their visualization. The most significant tags indicate to third parties what types of products users may be interested in |
| 2 | What is the user's progress in a specific challenge? | It allows users to track their progress in specific challenges, ideally motivating them to increase their usage of the app. Additionally, it helps us identify different challenges with particularly high or low participation |
| 3 |  How many posts include media (video, images)?  | This helps determine whether users actively engage with multimedia or if we should limit media upload options |
| 3 | Which is the least used settings feature? | It helps us decide whether specific personalization features are necessary for improving user experience.   |
| 5 | How many users interact with upvotes or comments on posts? | This helps measure engagement with upvoting features to refine ranking algorithms for relevant tips. Additionally, it identifies products related to sustainable living that may interest users, offering potential monetization opportunities.|

### Analytics pipeline (AP) design

<img src="https://github.com/user-attachments/assets/f9053c34-ce33-4a40-b0ce-be88c4ac647f" alt="analitics pipeline" height="450px">

![image](https://github.com/user-attachments/assets/cdcfa76e-47e4-4213-a245-1e8858cf0518)


#### 1. Data Collection  
##### Technologies:  
- Firebase Analytics  
- Firebase Firestore Triggers  
- Firebase Crashlytics  

##### Process:  
- Tracks user interactions, such as posts, comments, upvotes, and settings changes.  
- Captures crash reports and performance issues, including out-of-memory errors and force closes.  
- Sends custom events to Firebase Analytics.  
- Uses Firestore Triggers (Cloud Functions) to stream data to BigQuery in real-time.  

#### 2. Data Storage  
##### Technologies:  
- Firebase Firestore  

##### Process:  
- Firebase Firestore stores real-time data related to user engagement and interactions.    

#### 3. Data Processing  
##### Technologies:  
- BigQuery  
- Cloud Functions (ETL)  

##### Process:  
- Runs queries in BigQuery to extract insights, such as engagement trends, most popular tags, and system performance issues.  
- Cloud Functions process and transform data, computing key metrics like engagement frequency, crash rates, and feature usage.  

#### 4. Data Visualization & Monitoring  
##### Technologies:  
- Looker Studio  
- Firebase Crashlytics  

##### Process:  
- Looker Studio dashboards display key engagement metrics and system performance data.  
- Firebase Crashlytics monitors app crashes in real-time and provides insights into common failure points.  
- Automatic reports help refine app performance and user experience.

##### Dashboard contents

- Top tag used in posts
- Days since the user’s last interaction
- Percentage of posts with media
- Least used settings features
- Number of usages of upvotes and comments
- Crash frequency and most common error types

### Architectural design (AD)

#### Flutter app architecture

![Diagrama en blanco (4)](https://github.com/user-attachments/assets/add3f4cd-1fbe-4bef-aa79-e538da9e73d6)

Implemented architectural patterns on the design
1. Model, View, Viewmodel (MVVM)
2. Application Service
3. Facade
4. State
5. Repository

> **MVVM (Model-View-ViewModel)**
>
> MVVM separates UI from business logic, improving testability and maintainability. ViewModels handle data and UI logic, while Views focus only on rendering.
>
> * Views: Walkthrough1, Walkthrough2, Walkthrough3, Login, Signup, SignupSuccess, Home, Notifications, Account, AddPosts.
>
> * ViewModels: HomeViewModel, UpvoteButtonViewModel, CommentsButtonViewModel, AddPostsViewModel, ChallengesViewModel, RewardsViewModel, NearMeViewModel.
> * State Management: _HomeState, _UpvoteButtonState, _CommentsDialogState, _AddPostsState, _ChallengesState, _RewardsState, _NearMeState.
> * Repositories (Model Layer): PostsRepository, ChallengesRepository.

> **Application Service**
>
> Encapsulates Firebase authentication logic, providing a single entry point for authentication-related operations. This ensures reusability and consistency.
>
> AuthService: Handles signup, login, signout, googleSignin.
> Centralization: Authentication logic is not scattered across ViewModels.

> **Facade Pattern**
> 
> Simplifies complex subsystems by providing a unified interface, making navigation and state management more maintainable.
>
> IndexScreen: Manages navigation and state for the bottom navigation bar.
> Points (Facade for Recycling Points Tabs): Combines NearMe, Challenges, and Rewards under a single view.

> **State Pattern**
> 
> Manages UI state effectively, ensuring smooth updates without unnecessary rebuilds.
>
> All UI-related states are handled using _State subclasses (e.g., _HomeState, _UpvoteButtonState).
> Decouples UI from ViewModels, allowing efficient state transitions.

> **Repository Pattern**
> 
> Abstracts data access logic, preventing direct database calls in ViewModels. This improves testability and modularity.
>
> PostsRepository: Handles Firebase Firestore interactions for posts.
> ChallengesRepository: Manages challenge-related data in Firestore.
> Prevents direct dependencies on Firebase from ViewModels.

#### Swift app architecture

> 1. Model, View, ViewModel (MVVM)
![MVVM Pattern](https://github.com/user-attachments/assets/4daed641-3c08-43e0-b757-8d3a02827b66)


In our implementation we decided to use a MVVM architecture in order to differentiate the layers of our app and their respective responsibilities. As the diagram shows, we have a main PointsView that contains 3 sub layers: Near Me, Challenges, and Rewards. The outer layer Points has the greater structure that organizes the information presented by the sub-layers depending on user usage. These sub-views are designed to present specific information about features or elements of the app. Near Me presents a map, which is managed and updated based on MapViewModel. Challenges presents a series of ChallengeCardViews, which contain information about one specific challenge, additionally it has the capability of displaying PopUps with even more challenge related detail. Similarly, Rewards presents a series of RewardCarViews, which contain information about one specific reward, and has the capability of displaying popups for more detail. 

Finally there are 2 ViewModels. First, MapViewModel contains the code necessary for updating and processing geographic information displayed in its respective view. Second, ChallengesViewModel contains all the code necessary for supplying ChallengesView and RewardsView the challenges they display. Also, this ViewModel is connected to RegisterVisitPopUpView because the latter invokes a business function depending on user usage. 


> 2. Facade
![Facade](https://github.com/user-attachments/assets/6eb3773a-47cd-464d-9495-b77a8a14de9e)


In our application, we implement the Facade pattern in the ChallengesViewModel. As the diagram shows, the Points View is connected (through a series of views hidden in order to simplify the diagram) to the View Model. The former works as a Facade for multiple business or system responsibilities. Given the scope of the sprint, the view model is responsible of retrieving data from the database, updating records in the database, and constructing the TO used across multiple views. Considering the range of systems and processes the ViewModel handles, it could be considered a Facade
> 3. Repository
![Repository](https://github.com/user-attachments/assets/8938b8a9-0b7f-4451-9525-0713fa624ecc)


Continuing one of the key functions of out Facade, it is responsible for consolidating different data objects stored in the database into a single TO using throughout the app. There are 2 data objects in the database related to challenges: User-Challenge (which represent the progress status of a specific pair of user and challenge) and Challenge (which represents the basic information of challenges). Considering that the Transfer Object used in the implemented features is a Challenge object that has both basic and user-specific information, it is essential the creation of it based on data stored in the database. And in our app that is one the responsibilities of the Challenges View Model. The VM first fetches all User-Challenge records for the user currently using the app, then it fetches all Challenge records and iteratively creates the Challenge Object (our TO) pertaining to a single user. Hence, the View Model implements the repository pattern. 

> 4. VO/DTO/TO
![TO](https://github.com/user-attachments/assets/dcc4da04-e479-47cb-9d46-52a3ee3342c3)


As mentioned in the previous pattern, in our implementation we use the VO/DTO/TO pattern by using one single Transfer Object that contains key information and exposes no business logic. As shown in the diagram, ChallengesViewModel publishes an array of Challenge Objects for ChallengeView and RewardView, who in turn display Challenge/Reward specific information through CardViews and PopUpViews. By doing these we standardize the data type used in different views and optimize communication between layers.  


> 5. Strategy
![Strategy](https://github.com/user-attachments/assets/83f6f19d-a0a5-4a9f-af3c-7d1e291fe9bd)


This pattern is implemented in the creation of Challenge-related popups in ChallengesView. ChallengesView contains a series of challenges presented individually by ChallengeCardViews. Each CardView contains 2 buttons, one displays a ChallengePopUpView and the other displays a RegisterVisitPopUpView. The logic for the creation/display of each of these popup is the same. To better understand it we can look at ChallengePopUp as an example:

- ChallengeView has a selectedChallenge state for the specific popup, with an initial value of nil. If that state has a value different of nil, a ChallengePopUp is created using the selected challenge to display its details.
- Each CardView receives selectedChallenge using a Binding.
- If the button associated with selectedChallenge is clicked, the state takes the value of the CardView. 

Considering that both popups have different purposes within the app but are created using the same logic, we can say we are implementing the strategy pattern.

###  List of implemented features (IF)

| Implemented feature | functionality specialization | Description |
| --- | --- | --- |
| Adding photos from camera on posts | uses a sensor in the phone | User can upload a photo taken by the phone's camera for uploading the image on the post |
| Home/posts page | answers type 2 question | We can see the most popular tags among users, interactions with the UI demonstrating the general UX and how our users interact generally with the app |
| Suggestions based on user's location | is context aware | Use sensors to perceive a situation, match sensory stimuli to a context, trigger actions based on the recognized context and adapt their behavior based on changes in their operating context |
| Object recognition for validating challenges | is considered smart feature | Uses 'intelligent' image recognition mixed with the camera's sensor to recognize what object we are recycling, and validates with geolocalization if the user is in the correct location |
| Login/Signup | allows users authentication | Implements authentication with email and password |
| Points near me using Google Maps services | uses external services | Uses Google Maps services to know what recycling points are near me |

### Ethics video

* [Link to video](https://uniandes-my.sharepoint.com/:v:/g/personal/j_mercado_uniandes_edu_co/EbNXznI9UWpCivImnjFSzYoBPemPuPVHa39vrU_RO2Pucg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=OODbjM)