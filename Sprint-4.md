# Content

---

## Value Proposition (based on features, BQs, revenue model, and collected data)

Our application acts as a social network for environmental awareness and sustainable living. Users can share recycling tips, find nearby recycling points, and participate in challenges to encourage eco-friendly habits. The platform prioritizes user-generated content with a voting system to highlight the most relevant and practical advice. Additionally, gamification elements, such as challenges and rewards, incentivize participation and long-term engagement. 

The features implemented in the app allow users to have a positive experience while on the app. Firstly, it makes community engagement simpler, by letting users create and categorize posts, as well comment on other user's content. Secondly, it improves their eco-friendly experience. Features like finding nearby locations and participating in challenges make the user feel rewarded for their behavior. Thirdly, out smart features allow users to take advantage of generative AI in their daily life, by registering challenge completion or automatically generating a post description based on a picture.  

While the app provides users a positive eco-friendly experience, it also collects a lot of useful information, not only for developers, but for advertisers too. We measure user engagement in terms of posts, activity in different views, and usage of the app and its features. This information could be useful for spotting trends, evaluating advertising efforts, and improving and prioritizing features. One of the most important factors of the data we collect is that it is not private or personal information, instead, it is obtained by aggregating usage events and metrics. By doing so, we ensure data privacy on a personal level for our users.

##### Revenue Model
* Sponsored Content – The app will collaborate with eco-friendly brands, recycling organizations, and sustainable product companies to promote their initiatives. Businesses can sponsor challenges ensuring their products or services reach an engaged audience interested in sustainability.

* Advertisements – Business can advertise their products and services in the app. This can be boosted by the data and information we collect from users, which can guide advertisers to select which types of posts or views receive the most engagement.  

##### Value Proposition
* Community-Driven Insights – Unlike generic online resources, the app provides locally relevant and practical sustainability tips contributed by real users.
* Centralized Information – Users can easily find verified recycling points, reducing the effort required to recycle properly.
* Gamification & Rewards – Challenges and reward-based incentives encourage continuous engagement and behavior change.
* Convenience & Accessibility – The app simplifies the process of finding recycling locations, learning eco-friendly habits, and tracking sustainability efforts in one place.
* Impactful Action – Users can contribute to a collective movement, making a tangible difference in environmental conservation while connecting with like-minded individuals.

---

## Optimizations

We found the most important optimization opportunities in home page, so we focused on this micro-optimizations

### Flutter

#### 1. Pre-Optimization Profiling

##### Tool: Flutter DevTools

##### CPU Profile (home)

> <img width="800" alt="image" src="https://github.com/user-attachments/assets/b94a2748-d3df-4f8a-b87d-09c617e5ebc7" />

##### Performance (home)

> <img width="800" alt="image" src="https://github.com/user-attachments/assets/a6527219-f32d-45e6-97d6-85a168fbc821" />

##### Memory (home)

> <img width="800" alt="image" src="https://github.com/user-attachments/assets/d2ebf4e4-7f6a-499c-ba33-87210a861754" />

##### Key Observations

| Issue               | Observation                                                                 |
|---------------------|------------------------------------------------------------------------------|
| **CPU Spikes**      | Flame chart showed heavy frame rendering loads due to frequent rebuilds.    |
| **Frame Jank**      | Timeline revealed frames consistently exceeding 16.6 ms, causing stuttering.|
| **Memory Growth**   | RSS and Dart heap usage increased over time due to unoptimized image loading.|
| **Rebuild Overhead**| Deep widget trees were rebuilt unnecessarily, especially during scroll.     |

---

#### 2. Optimization Strategy

| Technique                              | Justification                                                                 |
|----------------------------------------|------------------------------------------------------------------------------|
| **`const` constructors**               | Reduced widget rebuilds by enabling compile-time widget immutability.        |
| **`ListView.builder()`**               | Enabled lazy list construction for better memory and performance handling.   |
| **`CachedNetworkImage`**              | Reduced memory and network usage by caching frequently loaded images.        |
| **Widget Decomposition**              | Minimized rebuild area by isolating stateless UI sections into components.   |
| **`ValueNotifier` / `Consumer`**       | Localized state changes without affecting the entire list tree.              |

---

#### 3. Implementation

##### File Location:
`/lib/pages/home/home.dart`

##### A. Replaced Network Images

```dart
// Before
Image.network(post.imageUrl);

// After
CachedNetworkImage(
  imageUrl: post.imageUrl,
  placeholder: (context, url) => const CircularProgressIndicator(),
  errorWidget: (context, url, error) => const Icon(Icons.error),
);
```

##### B. Updated List Rendering

```dart
ListView.builder(
  itemCount: posts.length,
  itemBuilder: (context, index) {
    return PostCard(post: posts[index]);
  },
);
```

##### C. Decomposed PostCard

Split into smaller reusable widgets:

* PostHeader
* PostImage
* PostFooter

Ensure usage of const where applicable:

```dart
const SizedBox(height: 12);
const Text("Popular Posts");
```
---

#### 4. Post-Optimization Profiling Results

##### CPU Profile (home)

> <img width="800" alt="image" src="https://github.com/user-attachments/assets/78892e31-0c51-4253-bb94-d63c47d457df" />


Noticeably reduced stack depth and frequency of method calls.
* Improvement: Fewer rebuilds and optimized render passes due to widget decomposition and const constructors.
* Focus: Calls like Element.rebuild, StatefulElement.performRebuild, and RenderBox.paint now appear more efficiently managed.

##### Performance (home)

**Part-1**

> <img width="800" alt="image" src="https://github.com/user-attachments/assets/c6a8c7c7-7adf-44f9-a9f1-3b200bb3bdf6" />

Fewer (only one or two) red bars, stable and consistent frame timing around 55–60 FPS average.
* Improvement: Smoother UI interactions and better scroll performance.
* Analysis: Heavy frames have been mitigated, likely thanks to ListView.builder, better layout caching, and lighter widget trees.

**Part-2**

> <img width="800" alt="image" src="https://github.com/user-attachments/assets/a5af44c3-6ca3-4893-bf99-d4eb52698caf" />


Even, repetitive GPU raster patterns indicating predictable rendering cycles and better surface commit consistency.
* Improvement: Strong evidence of reduced layout shifts and render instability.
* Analysis: Animation and surface update frames are well-balanced, showing good separation of workload across threads.

##### Memory (home)

> <img width="800" alt="image" src="https://github.com/user-attachments/assets/5200293b-6568-4992-b778-24bc370baf70" />


RSS reduced to ~635 MB, and heap allocation more stable over time (around 21 MB allocated, 19 MB Dart usage).
* Improvement: Better memory management likely due to CachedNetworkImage and widget caching.
* Analysis: Garbage collection (GC) is now active (purple triangles), and memory doesn’t grow indefinitely, which suggests successful leak reduction.

---

#### 5. Conclusion

The micro-optimization process improved:

* Frame rendering stability
* Resource management and memory efficiency
* User experience consistency

The approach demonstrates the value of profiling tools and targeted optimization to enhance both performance and ethical inclusivity for users across various devices.

---

### Swift

#### 1. Pre-Optimization Profiling

##### Tool: Xcode Profiling

##### Time Profiler (home)

<img width="800" alt="Screenshot 2025-05-22 at 4 44 49 PM" src="https://github.com/user-attachments/assets/2a15c88d-495d-4553-993f-4dbfdf8e171e" />

##### Allocations (home)

<img width="800" alt="Screenshot 2025-05-22 at 4 52 16 PM" src="https://github.com/user-attachments/assets/e5138db9-00f2-4bc4-b685-e7d675ffb2ea" />

##### Leaks (home)

<img width="800" alt="Screenshot 2025-05-22 at 7 12 51 PM" src="https://github.com/user-attachments/assets/1637065d-349b-413a-9cf9-4ca1f1cf62e6" />

##### Key Observations

| Issue               | Observation                                                                 |
|---------------------|------------------------------------------------------------------------------|
| **Main Thread Mini Spikes**      | The main thread CPU Usage graphic shows many mini spikes, along with loop-related tasks being the heaviest .    |
| **Memory Allocation**   | Moments in which data is pulled from the database and organized in the app show high growth and #persistent values.|
| **Memory Leaks**| When the Home feed is being fetched and organized, there are 48 memory leaks.     |

#### 2. Optimization Strategy
When reviewing our code, we found that there were plenty moments in which we used for-each loops instead of indexed ones. This affects background performance and short-term memory allocation, because it instantiates an iterator. In contrast, indexed loops use memory indexing directly. 

There are 2 instances in which this is relevant:
1. Fetching pending comments, both in the ViewModel and the CacheManager.
2. Fetching NearMe points. This is important because point fetching is a process that happens asynchronously when the user enters the homepage. Therefore, it may have an impact on performance and memory allocation. 


#### 3. Implementation

##### A. Improved *manageCommentQueue* in view model:

```swift
// Before
func manageCommentQueue() async {
        //Check if there are any pending comments
        let pendingComments = CommentCacheManager.shared.getPendingComments()
        
        //If there are any pending comments, upload them to the DB
        if pendingComments.isEmpty {
            print("No pending comments to upload")
            return
        }
        else {
            print("Adding pending comments")
            for (commentId, cachedComment) in pendingComments {
                print("Adding comment \(commentId)")
                addCommentToDB(postId: cachedComment.postId, updatedComments: cachedComment.updatedComments)
                CommentCacheManager.shared.removeComment(withId: commentId)
            }
        }
    }

// After
func manageCommentQueue() async {
        // Check if there are any pending comments
        let pendingComments = CommentCacheManager.shared.getPendingComments()

        if pendingComments.isEmpty {
            print("No pending comments to upload")
            return
        }

        print("Adding pending comments")

        // Retreive keys and values before iterating
        let keys = pendingComments.keys
        let values = pendingComments.values

        // Convert K,Vs into arrays
        let commentIds = Array(keys)
        let cachedComments = Array(values)

        // Use indexed loops instead of for each loops
        for i in 0..<commentIds.count {
            let commentId = commentIds[i]
            let cachedComment = cachedComments[i]
            
            print("Adding comment \(commentId)")
            addCommentToDB(postId: cachedComment.postId, updatedComments: cachedComment.updatedComments)
            CommentCacheManager.shared.removeComment(withId: commentId)
        }
    }
```

##### B. Improved *getPendingComments* in Comment cache manager:

```swift
// Before
func getPendingComments() -> [String: CachedComment] {
        var pendingComments = [String: CachedComment]()
        
        guard let pendingCommentIds = getPendingCommentIds() else {
            return pendingComments
        }
        
        for commentId in pendingCommentIds {
            let commentURL = cacheDirectory.appendingPathComponent(commentId)
            
            do {
                let data = try Data(contentsOf: commentURL)
                let cachedComment = try JSONDecoder().decode(CachedComment.self, from: data)
                pendingComments[commentId] = cachedComment
            } catch {
                print("Error retrieving cached comment \(commentId): \(error.localizedDescription)")
            }
        }
        
        return pendingComments
    }

// After
func getPendingComments() -> [String: CachedComment] {
        guard let pendingCommentIds = getPendingCommentIds() else {
            return [:]
        }

        let count = pendingCommentIds.count
        var pendingComments = Dictionary<String, CachedComment>()
        pendingComments.reserveCapacity(count)

        for i in 0..<count {
            let commentId = pendingCommentIds[i]
            let commentURL = cacheDirectory.appendingPathComponent(commentId)
            
            do {
                let data = try Data(contentsOf: commentURL)
                let cachedComment = try JSONDecoder().decode(CachedComment.self, from: data)
                pendingComments[commentId] = cachedComment
            } catch {
                print("Error retrieving cached comment \(commentId): \(error.localizedDescription)")
            }
        }

        return pendingComments
    }

```

##### C. Improved *getPendingComments* in Comment cache manager:

```swift
// Before
func fetchLocations() async {
        
        print("STARTED FETCHING LOCATIONS")
        let db = Firestore.firestore()
        
        do {
            let snapshot = try await db.collection("locations").getDocuments()
            if snapshot.isEmpty {
                print("No locations found")
                return
            }
            
            // Clear the previous annotations
            self.mapView.removeAnnotations(self.mapView.annotations)
            
            for document in snapshot.documents {
                let data = document.data()
                
                if let name = data["name"] as? String,
                   let geoPoint = data["location"] as? GeoPoint {
                    
                    let latitude = geoPoint.latitude
                    let longitude = geoPoint.longitude
                    
                    let annotation = MKPointAnnotation()
                    annotation.coordinate = CLLocationCoordinate2D(latitude: latitude, longitude: longitude)
                    annotation.title = name
                    annotation.subtitle = "Recycle Point"
                    
                    // Add annotation to mapView
                    DispatchQueue.main.async {
                        self.mapView.addAnnotation(annotation)
                        self.locations.append(annotation)
                        print("FETCHED \(annotation)")
                    }
                }
            }
            
            // Set locations loaded flag to true
            DispatchQueue.main.async {
                self.locationsLoaded = true
                print("FINISHED FETCHING LOCATIONS")
            }
        } catch {
            print("Error fetching locations: \(error)")
        }
    }


// After
func fetchLocations() async {
        print("STARTED FETCHING LOCATIONS")
        let db = Firestore.firestore()
        
        do {
            let snapshot = try await db.collection("locations").getDocuments()
            if snapshot.isEmpty {
                print("No locations found")
                return
            }
            
            // Prepare new annotations
            var newAnnotations: [MKPointAnnotation] = []

            let docs = snapshot.documents
            let count = docs.count

            for i in 0..<count {
                let data = docs[i].data()
                
                if let name = data["name"] as? String,
                   let geoPoint = data["location"] as? GeoPoint {
                    
                    let annotation = MKPointAnnotation()
                    annotation.coordinate = CLLocationCoordinate2D(
                        latitude: geoPoint.latitude,
                        longitude: geoPoint.longitude
                    )
                    annotation.title = name
                    annotation.subtitle = "Recycle Point"
                    
                    newAnnotations.append(annotation)
                    print("FETCHED \(annotation)")
                }
            }

            // Apply updates in one main-thread block
            DispatchQueue.main.async {
                self.mapView.removeAnnotations(self.mapView.annotations)
                self.mapView.addAnnotations(newAnnotations)
                self.locations = newAnnotations
                self.locationsLoaded = true
                print("FINISHED FETCHING LOCATIONS")
            }
            
        } catch {
            print("Error fetching locations: \(error)")
        }
    }
```

#### 4. Post-Optimization Profiling Results

##### Time Profiler (home)

<img width="800" alt="Screenshot 2025-05-22 at 7 10 42 PM" src="https://github.com/user-attachments/assets/63f5298b-1ef4-4728-b268-1f4cfeafb689" />

As visible in the image, there are no mini-spikes in the Main Thread CPU Usage. Additionally, the loop-related tasks are no longer in the Heaviest-Task list. 

##### Allocation (home)

<img width="800" alt="Screenshot 2025-05-22 at 7 16 17 PM" src="https://github.com/user-attachments/assets/05159df5-eaa1-4183-92d7-7c0ae7205fdd" />

The main takeaway from this result is how Generation B (the one related to the homepage) has reduced in half its Growth and #Persistent values, which indicates a more efficient memory allocation

##### Leaks (home)

<img width="800" alt="Screenshot 2025-05-22 at 7 29 50 PM" src="https://github.com/user-attachments/assets/203b1ff9-6837-4e6f-9626-5964227eee9e" />

As seen in the image, there has is a significant decrease in memory leaks. This is visible in the nodes in the graphic, as well as the number of leaks in the panel below. 


#### 5. Conclusion

The micro-optimization process improved:

* CPU Usage and spikes
* Memory allocation
* Memory leaks


---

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

---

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
| 1 | 4 | What percentage of users who installed the app have created at least one album, and what is the average number of albums created by these users? | This provides insights on how engaged users are with a core feature, the segment users based on activity levels and help design campaigns or onboarding flows to encourage post creation | Natalia |
| 2 | 4 | What is the app's user retention percentage? | This is a way to show potential investors that we have high retention and that our app is interesting to users. | Paulina |
| 3 | 2 | What is the average time users spend adding a post? | This provides insights about if the posts UX is usable or not, if users are taking too much time uploading a post we can conclude it must be redefined | Camilo |
| 4 | 2 | How many news-related notifications those a user have?  | This provides understanding about how users are experiencing notifications, if they are used or if they don't read them | Santiago  | 
| 5 | 3 | What percentage of posts have comments?  | This provides insights on how relevant the feature is for users, which helps prioritize the importance of improving/maintaining the feature | Juan Sebastian | 

---

## Eventual Connectivity Strategies
| Id | Functionality | Event description | System response | Possible anti-patterns | Caching + Retrieving strategy | Storage Type | Stored data type |
| --- | --- | --- | --- | --- | --- | --- | ---|
| 1 | Add comment to a post | Adding a comment to a post when there is no connection | Information should be queued for being sent when signal is available again | 8, 9 | 4 | 3.b [flutter], 2.b [iOS] | JSON |
| 2 | Add AI-Generated description to a post | Adding AI-generated description to a post based on its image when there is no connection | 2,3 | 2 | NA | NA |
| 3 | Object recognition for trash storage | Capturing image of trash storage to recognize when there is no connection | 2,3 | 2 | NA | NA |
| 4 | View notifications | See cached notifications when there is no signal, if not, show a descriptive message. | 2,3 | 2 | NA | NA |

---

## Implemented Features - Local Storage, Multithreading, Caching Strategies (Flutter)
| Feature | Local Storage Strategies | Multithreading Strategies | Caching Strategies |
| ---- | ---- | ----- | ----- |
| View notifications | JSON file (path_provider) for notification persistence | `async/await`, `Future` (for API calls and file I/O)  |  LRU cache (in memory for last 100 notifications) |
| Add AI-Generated description to a post | PathUtils API on Android | Isolates (compute), Future + await + async handler | LRU cache |
| Object recognition for trash storage |  Hive |  -- |  Hive (Network-first → Cache) + Memory Cache (Images) |


## Implemented Features - Local Storage, Multithreading, Caching Strategies (Swift)
| Feature | Local Storage Strategies | Multithreading Strategies | Caching Strategies |
| ---- | ---- | ----- | ----- |
| Add comment to a post | Files + User Defaults |  Task + Async Execution |  -- |
| Add AI-Generated description to a post |  -- |  async/await |  NSCache |

---

## Ethics Video

* [link to video](https://uniandes-my.sharepoint.com/:v:/g/personal/j_mercado_uniandes_edu_co/EQzlPA6APlpLrM7JG07a784BiGoteAJONqrqNtuHQjeOyg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=nbbDtS)