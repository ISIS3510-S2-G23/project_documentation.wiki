# Content

## Eventual connectivity strategies

| Id | Functionality | Event description | System response | Possible antipatterns | Caching + Retrieving strategy | Storage Type | Stored data type |
| --- | --- | --- | --- | --- | --- | --- | ---|
| 1 | Upload posts | a | a | a | 3 | 3.b [flutter], 2.c [iOS] | Strings |
| 2 | Home/posts page | a | a | a | 1 | 3.a [flutter], 2.c [iOS] | JSON |
| 3 | Rewards page | a | a | a | 1 | 3.b [flutter], 2.c [iOS] | JSON |
| 4 | Object recognition for validating challenges | a | a | a | 2, 6 | TODO | |
| 5 | Login/Signup | | a | a | a | 1 | 1.a [flutter] 2.a [iOS] | Strings |
| 6 | Points near me using Google Maps services | a | a | a | 5 | 3.b [flutter], 2.c [iOS] | JSON |

## Business Questions

| Type | Question | Purpose |
| --- | --- | --- |
| 1 | What is the most common reason for app terminations (e.g., force closes, out-of-memory errors)? | As a development team, this helps us determine where we should focus our efforts to improve app performance |
| 1 | How long does it take for the app to launch? | As a development team, this helps us measure the app's performance to try and enhance it. |
| 2 | What is the median interaction time from the user with the app? | A comparison month by month would give us and insight on the performance of the engagement strategies to adjust them and make the experience of the user on the app better |
| 3 | Which screens are most viewed by users within the app? | This provides insights on user preferences to refine the app's layout and promote popular content effectively |
| 3 | What percentage of the uploaded content is categorized by the user?  | If people are not categorizing the content it could be an indicator that we need to remove the feature |
| 3 | How long does it take for a person to complete the challenges? | As developers it helps us understand the use of the "challenges" functionality and modify the quantity or content of these |
| 4 | How many users have used the platform over the last 30 days? | This can help us show our potential investors that our platform has a certain number of users and that our audience is growing |
| 4 | How many users do we have in the database, broken down by age group and gender? | Information is valuable. When disclosing the data management we can add clauses of sharing the data with interested parties or use it ourselves to send publicity to the user directly based on their demographics |
| 4 | What percentage of challenges that are in partnership with a brand are being completed? | This could be valuable information to possible partnerships to show the effectiveness of an alliance with us |
| 5 | Which category has the most accumulated upvotes? | This is a type 5 question because it combines user experience and analytics. It improves user experience by identifying the most interacted-with category, and it aids analytics by revealing optimal ad placement opportunities in those high-engagement areas. |

## Multi-threading/concurrency strategy

### Flutter

### Swift

## Strategy for managing local storage

### Flutter

### Swift

## Caching strategy

### Flutter

### Swift

## Ethics video

* [Link to video]()

