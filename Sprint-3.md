# Content

## Eventual connectivity strategies

| Id | Functionality | Event description | System response | Possible antipatterns | Caching + Retrieving strategy | Storage Type | Stored data type |
| --- | --- | --- | --- | --- | --- | --- | ---|
| 1 | Upload posts | a | a | a | 3 | 3.b [flutter], 2.c [iOS] | Strings |
| 2 | Home/posts page | When entered in home page there is no available internet connection | App looks for data in Hive Local Storage to retrieve posts saved in the box called 'posts' and show the most recent saved content | 4 | 3, 4 | 3.a [flutter], 2.c [iOS] | JSON |
| 3 | Rewards page | a | a | a | 3 | 3.b [flutter], 2.c [iOS] | JSON |
| 4 | Object recognition for validating challenges | a | a | a | 2, 6 | TODO | |
| 5 | Login | User is trying to log in without a connection | User should be able to login with the last email used, it will be stored in cache | 8 | 3 | 1.a [flutter] 2.a [iOS] | Strings |
| 6 | Points near me using Google Maps services | a | a | a | 2, 6 | 3.b [flutter], 2.c [iOS] | JSON |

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

#### Local Storage for persistent logged in states

To implement a login/logout system that remembers the user’s session using SharedPreferences, we followed this strategy:

1. On Successful Login
After the user successfully logs in via Firebase authentication service, we stored a flag in local storage. Use the key _isLoggedIn_ and setted it to true. This flag will indicate to the app that the user has an active session.

> ![image](https://github.com/user-attachments/assets/315085a1-b2de-4ddf-b3ca-3dd67f465678)

2. On App Startup, When the app launches, before showing any screen, we implemented a check the value of isLoggedIn from SharedPreferences veryfying it through a SplashScreen that has a loader and verifies if the user is logged in or not.
If isLoggedIn == true, you can navigate directly to the home screen (or any protected route).
If isLoggedIn == false or not found, the app should show the login screen.

> ![image](https://github.com/user-attachments/assets/86294bb9-8a99-4faf-80dc-bea589cdcaec)

3. On Logout
When the user explicitly logs out, we update the isLoggedIn flag in SharedPreferences and set it to false.
Then, the app navigates back to the login screen and clear any relevant user data if necessary.

> ![image](https://github.com/user-attachments/assets/69ecb07d-8e8b-4b2c-bc06-2fec1750e112)

This approach ensures that the user won’t have to log in again every time the app is reopened, unless they manually log out.

#### LocalStorage with hive for recent posts (mixed with EC strategy)

To implement a “Network First, then Cache” strategy using Hive in Ecosphere, we followed a structure to ensure users always get the most up-to-date content when online, and a functional experience when offline.

1. Try Fetching Data from the Network First: When the app needs to display posts, it should first attempt to fetch them from the network. If the fetch is successful, the app should immediately update the UI with the fresh data and also store that data locally using Hive under the key 'posts'.

> ![image](https://github.com/user-attachments/assets/6a2c0a7d-2652-45c0-9685-fb493b0a30bd)

2. Store the Data in Hive for Future Use: Once the posts have been successfully fetched from the network, they are saved locally in a Hive box called 'posts'. This will serve as the fallback in case of no internet connection in the future.

> ![image](https://github.com/user-attachments/assets/8a20886d-9a13-4956-8994-ecad4cd5521b)

3. If the Network Fails, Load from Local Storage: If the app is offline or the network fetch fails , the app should open the 'posts' Hive box and retrieve the data stored previously. This allows the UI to still display content, even when the user is offline.

> ![image](https://github.com/user-attachments/assets/b291bea9-9142-4d4d-a564-4fd953c935d3)

### Swift

## Caching strategy

### Flutter

### Swift

## Ethics video

* [Link to video]()

