# Content

## Value Proposition (based on features, BQs, revenue model, and collected data)

## Optimizations

### Flutter

Antes

#### CPU Profile (home)

![image](https://github.com/user-attachments/assets/b94a2748-d3df-4f8a-b87d-09c617e5ebc7)


#### Performance (home)

![image](https://github.com/user-attachments/assets/a6527219-f32d-45e6-97d6-85a168fbc821)


#### Memory (home)

![image](https://github.com/user-attachments/assets/d2ebf4e4-7f6a-499c-ba33-87210a861754)



### Swift

## Implemented Features

| Feature | Sprint |
| ---- |  ---- |
| Upload a post | 2 |
| View home/posts page | 2/3 |
| Object recognition for validating challenges | 2/3 |
| Login | 2 |
| Points near me | 2|
| View challenges |2 |
| View rewards |2 |
| Add comment to a post | 4 |
| Add AI-Generated description to a post | 4 |
| Object recognition for trash storage | 4 |

## Business Questions

### Sprints 2,3
| No.| Type | Question | Purpose | Assigned Person |
| ---| --- | --- | --- | --- |
| 1 | 1 | What is the most common reason for app terminations (e.g., force closes, out-of-memory errors)? | As a development team, this helps us determine where we should focus our efforts to improve app performance | Pre requisite | Logs |
| 2 | 1 | How long does it take for the app to launch? | As a development team, this helps us measure the app's performance to try and enhance it. | Pre requisite | 
| 3 | 2 | What is the user's progress in a specific challenge? | It allows users to track their progress in specific challenges, ideally motivating them to increase their usage of the app. Additionally, it helps us identify different challenges with particularly high or low participation | Pre requisite |
| 4 | 3 | Which screens are most viewed by users within the app? | This provides insights on user preferences to refine the app's layout and promote popular content effectively | Pre requisite | 
| 5 | 3 | What percentage of the uploaded content is categorized by the user?  | If people are not categorizing the content it could be an indicator that we need to remove the feature | Pre requisite | 
| 6 | 3 | How many posts include media (video, images)? | This helps determine whether users actively engage with multimedia or if we should limit media upload options | Natalia | 
| 7 | 4 | How many users have used the platform over the last 30 days? | This can help us show our potential investors that our platform has a certain number of users and that our audience is growing | Paulina | 
| 8 | 4 | What is the mean interaction time per view | Advertisers would be interested in knowing which views have the most engagement, therefore this information could be sold  | Juan Sebastian | 
| 9 | 4 | What percentage of challenges that are in partnership with a brand are being completed? | This could be valuable information to possible partnerships to show the effectiveness of an alliance with us | Santiago | 
| 10 | 5 | Which category has the most accumulated upvotes? | This is a type 5 question because it combines user experience and analytics. It improves user experience by identifying the most interacted-with category, and it aids analytics by revealing optimal ad placement opportunities in those high-engagement areas. | Camilo | 

### Sprint 4
| No.| Type | Question | Purpose | Assigned Person |
| ---| --- | --- | --- | --- |
| 1 | -- | -- | -- |
| 2 | -- | -- | -- | 
| 3 | -- | -- | -- | -- |
| 4 | -- | -- | --| -- | 
| 5 | 3 | What percentage of posta have comments?  | This provides insights on how relevant the feature is for users, which helps prioritize the importance of improving/maintaining the feature | Juan Sebastian | 

## Eventual Connectivity Strategies
| Id | Functionality | Event description | System response | Possible anti-patterns | Caching + Retrieving strategy | Storage Type | Stored data type |
| --- | --- | --- | --- | --- | --- | --- | ---|
| 1 | Add comment to a post | Adding a comment to a post when there is no connection | Information should be queued for being sent when signal is available again | 8, 9 | 4 | 3.b [flutter], 2.b [iOS] | JSON |
| 2 | Add AI-Generated description to a post | Adding AI-generated description to a post based on its image when there is no connection | 2,3 | 2 | NA | NA |
| 3 | Object recognition for trash storage | Capturing image of trash storage to recognize when there is no connection | 2,3 | 2 | NA | NA |

## Implemented Features - Local Storage, Multithreading, Caching Strategies (Flutter)
| Feature | Local Storage Strategies | Multithreading Strategies | Caching Strategies |
| ---- | ---- | ----- | ----- |
| Add comment to a post | --|  -- |  -- |
| Add AI-Generated description to a post |  -- |  -- |  -- |
| Object recognition for trash storage |  -- |  -- |  -- |



## Implemented Features - Local Storage, Multithreading, Caching Strategies (Swift)
| Feature | Local Storage Strategies | Multithreading Strategies | Caching Strategies |
| ---- | ---- | ----- | ----- |
| Add comment to a post | Files + User Defaults |  Task + Async Execution |  -- |
| Add AI-Generated description to a post |  -- |  -- |  -- |



## Ethics Video