# Content

###  List of features

| Implemented feature | functionality specialization | Description |
| --- | --- | --- |
| Adding photos from camera on posts | uses a sensor in the phone | User can upload a photo taken by the phone's camera for uploading the image on the post |
| Home/posts page | answers type 2 question | We can see the most popular tags among users, interactions with the UI demonstrating the general UX and how our users interact generally with the app |
| Suggestions based on user's location | is context aware | Use sensors to perceive a situation, match sensory stimuli to a context, trigger actions based on the recognized context and adapt their behavior based on changes in their operating context |
| Object recognition for validating challenges | is considered smart feature | Uses 'intelligent' image recognition mixed with the camera's sensor to recognize what object we are recycling, and validates with geolocalization if the user is in the correct location |
| Login/Signup | allows users authentication | Implements authentication with email and password |
| Points near me using Google Maps services | uses external services | Uses Google Maps services to know what recycling points are near me |

## Eventual connectivity strategies

| Id | Functionality | Event description | System response | Possible antipatterns | Caching + Retrieving strategy | Storage Type | Stored data type |
| --- | --- | --- | --- | --- | --- | --- | ---|
| 1 | Upload posts | When uploading posts the phone has no signal | Information should be queued for being sent when signal is available again | 8, 9 | 4 | 3.b [flutter], 2.c [iOS] | Strings |
| 2 | Home/posts page | When entered in home page there is no available internet connection | App looks for data in Hive Local Storage to retrieve posts saved in the box called 'posts' and show the most recent saved content | 4 | 3, 4 | 3.a [flutter], 2.c [iOS] | JSON |
| 3 | Object recognition for validating challenges | user tries to use object recignition for validating a challenge | since API needs available connection, the button should be inactive and when pressed show a toast that mentions that there is not network available, please try again when connected | 3, 4 | 2, 6 | --- | --- |
| 4 | Login | User is trying to log in without a connection | User should be able to login with the last email used, it will be stored in cache | 8 | 3 | 1.a [flutter] 2.a [iOS] | Strings |
| 5 | Points near me using Google Maps services | user tries to find recycling points near the user whithout signal | since API needs available connection, the map should be replaced with a text that mentions that there is not network available, please try again when connected | 3, 4 | 2, 6 | --- | --- |

## Business Questions

| Type | Question | Purpose |
| --- | --- | --- |
| 1 | What is the most common reason for app terminations (e.g., force closes, out-of-memory errors)? | As a development team, this helps us determine where we should focus our efforts to improve app performance |
| 1 | How long does it take for the app to launch? | As a development team, this helps us measure the app's performance to try and enhance it. |
| 2 | What is the mean interaction time from the user with the app? | A comparison month by month would give us and insight on the performance of the engagement strategies to adjust them and make the experience of the user on the app better |
| 3 | Which screens are most viewed by users within the app? | This provides insights on user preferences to refine the app's layout and promote popular content effectively |
| 3 | What percentage of the uploaded content is categorized by the user?  | If people are not categorizing the content it could be an indicator that we need to remove the feature |
| 3 | How long does it take for a person to complete the challenges? | As developers it helps us understand the use of the "challenges" functionality and modify the quantity or content of these |
| 4 | How many users have used the platform over the last 30 days? | This can help us show our potential investors that our platform has a certain number of users and that our audience is growing |
| 4 | How many users do we have in the database, broken down by age group and gender? | Information is valuable. When disclosing the data management we can add clauses of sharing the data with interested parties or use it ourselves to send publicity to the user directly based on their demographics |
| 4 | What percentage of challenges that are in partnership with a brand are being completed? | This could be valuable information to possible partnerships to show the effectiveness of an alliance with us |
| 5 | Which category has the most accumulated upvotes? | This is a type 5 question because it combines user experience and analytics. It improves user experience by identifying the most interacted-with category, and it aids analytics by revealing optimal ad placement opportunities in those high-engagement areas. |

| No.| Type | Question | Purpose | Assign Person | Implication |
| ---| --- | --- | --- | --- | --- |
| 1 | 1 | What is the most common reason for app terminations (e.g., force closes, out-of-memory errors)? | As a development team, this helps us determine where we should focus our efforts to improve app performance | Pre requisite | Logs |
| 2 | 1 | How long does it take for the app to launch? | As a development team, this helps us measure the app's performance to try and enhance it. | Pre requisite | Logs |
| 3 | 2 | What is the user's progress in a specific challenge? | It allows users to track their progress in specific challenges, ideally motivating them to increase their usage of the app. Additionally, it helps us identify different challenges with particularly high or low participation | Pre requisite | Logs |
| 4 | 3 | Which screens are most viewed by users within the app? | This provides insights on user preferences to refine the app's layout and promote popular content effectively | Pre requisite | Logs |
| 5 | 3 | What percentage of the uploaded content is categorized by the user?  | If people are not categorizing the content it could be an indicator that we need to remove the feature | Pre requisite | Database / PowerBI |
| 6 | 3 | How many posts include media (video, images)? | This helps determine whether users actively engage with multimedia or if we should limit media upload options | Natalia | Database / PowerBI |
| 7 | 4 | How many users have used the platform over the last 30 days? | This can help us show our potential investors that our platform has a certain number of users and that our audience is growing | Paulina | logs|
| 8 | 4 | What is the mean interaction time per view | Advertisers would be interested in knowing which views have the most engament, therefore this information could be sold  | Juan Sebastian | logs | 
| 9 | 4 | What percentage of challenges that are in partnership with a brand are being completed? | This could be valuable information to possible partnerships to show the effectiveness of an alliance with us | Santiago | crear campo IsBranded en challenges y en power BI |
| 10 | 5 | Which category has the most accumulated upvotes? | This is a type 5 question because it combines user experience and analytics. It improves user experience by identifying the most interacted-with category, and it aids analytics by revealing optimal ad placement opportunities in those high-engagement areas. | Camilo | Database / Power BI |


## Multi-threading/concurrency strategy

### Flutter

#### Asynchronously loading map markers when the user enters the app. 

To improve user experience and performance, we implemented an asynchronous loading strategy using multithreading where we are focusing on the near-me feature where we can see the points "near me" using Google Maps services. This allows the map markers to be loaded in the background without blocking the user interface, so users can start using the app immediately while data is being fetched. We followed these steps:

1. In the MapViewModel, we define a list of markers and a _loaded flag

The MapViewModel is in charge of fetching and storing the recycling locations (map markers). We use a boolean _loaded flag to make sure the data is only fetched once, even if the user visits the map multiple times.

```dart
class MapViewModel extends ChangeNotifier {
  final LocationService _locationService = LocationService();

  List<Marker> _markers = [];
  bool _loaded = false;

  List<Marker> get markers => _markers;
  bool get isLoaded => _loaded;

  Future<void> loadMarkers() async {
    if (_loaded) return;

    _markers = await _locationService.fetchMapMarkers();
    _loaded = true;
    notifyListeners();
  }
}
```

This loadMarkers() function runs asynchronously and pulls the marker data from Firestore only if it hasn't been loaded yet.

2. In the Points screen, we inject the MapViewModel using ChangeNotifierProvider

To give access to the MapViewModel in the NearMe tab, we wrap that widget in a ChangeNotifierProvider. 

```dart
TabBarView(
  controller: _tabController,
  children: [
    ChangeNotifierProvider(
      create: (_) => MapViewModel(),
      child: NearMe(),
    ),
    Challenges(tabController: _tabController),
    Rewards(tabController: _tabController),
  ],
);
```

This is important: without this step, the NearMe widget would not be able to access the ViewModel or the markers.

3. In the NearMe widget, we trigger the loading of map markers in the background when the widget is initialized

In the initState of NearMe, we use Future.microtask() to safely call loadMarkers() after the widget tree is built. This avoids context-related errors and ensures that the operation doesn’t block the main UI thread.

```dart
@override
  void initState() {
    super.initState();
    _getCurrentLocation();
    //_fetchRecyclingCenters();
    Future.microtask(() {
      final viewModel = context.read<MapViewModel>();
      viewModel.loadMarkers().then((_) {
        print("✅ TEST: Se cargaron ${viewModel.markers.length} marcadores:");
        for (var m in viewModel.markers) {
          print(
              "- ${m.markerId.value} | ${m.position.latitude}, ${m.position.longitude}");
        }
      }).catchError((e) {
        print("❌ Error en NearMe ViewModel: $e");
      });
    });
  }
```

By doing this, the app remains smooth and interactive even if the internet is slow or if Firebase takes time to respond.

4. When the UI builds, the map displays both the user’s location and the markers from the ViewModel

In the build method, we use context.watch<MapViewModel>() to reactively get the updated list of markers once they are loaded.

```dart
final mapViewModel = context.watch<MapViewModel>();

    return Scaffold(
      body: _currentPosition == null
          ? const Center(child: CircularProgressIndicator())
          : GoogleMap(
              initialCameraPosition: CameraPosition(
                target: _currentPosition!,
                zoom: 14,
              ),
              onMapCreated: (controller) => _mapController = controller,
              markers: {
                Marker(
                  markerId: const MarkerId("current_location"),
                  position: _currentPosition!,
                  icon: BitmapDescriptor.defaultMarkerWithHue(
                      BitmapDescriptor.hueBlue),
                  infoWindow: const InfoWindow(title: "Your Location"),
                ),
                ...mapViewModel.markers,
              },
            ),
    );
```

The UI will automatically update when the markers are ready, thanks to Provider.

5. One way to verify that the background loading is working using the console

Once the app loads the NearMe tab, the terminal will show the number of loaded markers and their coordinates, which helps you verify the async task:

![image](https://github.com/user-attachments/assets/b286f297-74a2-4b20-b0ff-3c1609666a51)

### Swift

#### Asynchronously loading map locations when the user enters the app. 

To implement this, we used the async execution strategy as following:

1. On the MapViewModel we declare a locationsLoaded, which determines if the map locations have been loaded or not. This will be useful in later steps. 

```swift
@Published var locations: [MKPointAnnotation] = []
@Published var locationsLoaded: Bool = false
```

2. On the MainTabBar, which is the first view the user encounters once logged in, we call the fetchLocations() function from the MapViewModel (an async function). In this case we use Task in order to create an async execution from within a sync context. 

```swift
.onAppear {
            //Create the async task of fetching map locations
            Task {
                print("SENT ASYNC LOCATION FETCHING")
                await mapViewModel.fetchLocations()
            }
        }
```

3. On the MapViewModel, the fetchLocations() async function is in charge of pulling the location data from the database and loading it into the map. Once it finishes processing the information, it updates the locationsLoaded. 

```swift
// Async function to fetch locations from Firestore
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
```

4. To ensure that locations are not constantly fetched, in the viewDidLoad() method of the MapViewModel, we include an if statement to verify the fact that locations are already fetched. If they are (which should be the case most of the times), the locations are painted in the map. 

```swift
// Fetch locations asynchronously if not already loaded
if !locationsLoaded {
   Task {
        await fetchLocations()
    }
}
else {
    paintLocations()
}
```

One way to verify that this async execution works is through terminal messages. Once logged in, the following information should appear before entering PointsView (which contains the map). 

<img width="329" alt="Screenshot 2025-04-22 at 7 21 51 PM" src="https://github.com/user-attachments/assets/77ea257d-0e79-4c9d-a44a-512b039609cb" />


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

#### Local Storage **with SQLite** for recent posts *(“Network-first → Cache”)*  

We transitioned from using `SharedPreferences` to a structured SQLite database to efficiently handle offline caching of recent posts. With SQLite, the app reliably caches up to 15 posts locally, enhancing offline usability and data consistency.

Here's the updated flow with SQLite:

```
┌────────────────────┐
│  Firestore stream  │   (with Internet)
└─────────┬──────────┘
          │               _cachePosts(posts)
          ▼
┌────────────────────┐
│  PostsRepository   │─────► SQLite DB ◄─────╮
└─────────┬──────────┘                       │
          │                                  │ (without Internet)
          ▼                                  │
 Stream<List<PostModel>>                     │
          │                                  │
          ▼                                  │
┌────────────────────┐                       │
│      Home UI       │◄──────────────────────╯
└────────────────────┘
```

**1. Create or update the database table**

To store posts locally, we defined a structured SQLite table with relevant post attributes, enabling faster and structured data retrieval.

```dart
// post_database.dart  (onCreate method)
await db.execute('''
  CREATE TABLE posts(
    id TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    text TEXT NOT NULL,
    user TEXT NOT NULL,
    asset TEXT,
    upvotes INTEGER NOT NULL,
    upvotedBy TEXT,
    tags TEXT,
    comments TEXT
  )
''');
```

**2. Write-through caching after each Firestore retrieval**

When posts are fetched successfully from Firestore, they're immediately saved to SQLite using transactional inserts, guaranteeing data consistency even if errors occur during the insertion.

```dart
// posts_repository.dart (_cachePosts method)
final topPosts = posts.take(15).toList();  // limit to recent 15 posts
await _database.savePosts(topPosts);       // Insert or update in SQLite
```

**3. Decide data source dynamically based on connectivity**

The repository checks connectivity at runtime to determine whether to load data directly from Firestore or fall back to the local SQLite database.

```dart
// posts_repository.dart (getPosts method)
final hasInternet = await Connectivity().checkConnectivity() != ConnectivityResult.none;

if (hasInternet) {
  // Online: Fetch from Firestore and update local SQLite cache
  await for (final snap in postsStream) {
    final posts = snap.docs.map((d) => PostModel.fromFirestore(d)).toList();
    _cachePosts(posts); // cache fresh data locally
    yield posts;
  }
} else {
  // Offline: Load cached data from SQLite
  yield (tag == null)
      ? await _database.getPosts()
      : await _database.getPostsByTag(tag);
}
```

**4. Consuming the cached stream in UI layer**

The UI remains clean and decoupled, receiving posts via a stream without any explicit database or caching logic. This ensures clear separation of concerns.

```dart
// home.dart (UI layer)
StreamBuilder<List<PostModel>>(
  stream: _postsRepository.getPosts(tag: _selectedChip),
  builder: (_, snap) {
    if (!snap.hasData) return CircularProgressIndicator();
    final posts = _applySearchFilter(snap.data!);
    return ListView.builder(
      itemCount: posts.length,
      itemBuilder: (_, i) => _postCard(posts[i]),
    );
  },
);
```

**Why SQLite?**

- **Structured Storage**: Faster querying and easy maintenance due to a well-defined schema.
- **Transactional Integrity**: Ensures reliable insertions and updates, protecting against partial writes.
- **Scalability**: Efficiently handles larger datasets compared to simpler key-value stores like SharedPreferences.


### Swift

#### Local storage to add a post (mixed with EC)

To allow users to post without an internet connection, posts are first stored securely on the device and automatically synchronized with Firebase/Cloudinary once connectivity is restored.

**Details of the storage strategy:**

1. Persistence: data persists indefinitely until synchronization succeeds.
2. App-Specific Private: The data is accessible only to the app.
3. Data consists of structured files (JSON) stored in an app sandbox.

### How it works:

When the user taps the Post button, the app checks network connectivity. If the device is offline, the app immediately stores the post data locally with the following structure:

<img width="349" alt="image" src="https://github.com/user-attachments/assets/99c77dd7-7f35-4e41-b719-615eeae192a5" />

This local storage is managed by the PostCacheManager. It generates a unique identifier (UUID) for each post, encodes the content, and saves it as a JSON file within a dedicated cache directory:

<img width="476" alt="image" src="https://github.com/user-attachments/assets/bbd7a17d-f78f-4dd0-bae3-0687e7a41a9a" />
<br>
<img width="476" alt="image" src="https://github.com/user-attachments/assets/a595ac5b-7e7b-4f7f-9004-5ca3ec001af3" />

To track these pending posts, the identifier is stored separately in an array within UserDefaults.
<img width="461" alt="image" src="https://github.com/user-attachments/assets/3978278a-6f11-4fd9-89ca-a756baa09e92" />

Once the internet connection is restored, the posts are synchronized from the queue. Finally, the queued posts are manually deleted.
<br>
<img width="348" alt="image" src="https://github.com/user-attachments/assets/99981c74-d34c-4339-b4ef-a150d0fc2c50" />


## Caching strategy

### Flutter

To guarantee users always see fresh content when online and can browse at least 10 posts when offline, we implemented a **“Network First, then Cache”** strategy using **SharedPreferences**. Below is a step-by-step breakdown with code snippets taken directly from **`Home.dart`**.

---

#### 1. Prepare data for JSON

Firestore returns types like `Timestamp` that aren’t JSON‑friendly. We recursively convert any `Timestamp` (and nested structures) into primitive values:

```dart
/// Convert any non‑JSON‑friendly value (e.g. Timestamp)
/// into a serializable format.
Map<String, dynamic> _sanitize(Map<String, dynamic> raw) {
  final out = <String, dynamic>{};
  raw.forEach((k, v) {
    if (v is Timestamp) {
      out[k] = v.millisecondsSinceEpoch;
    } else if (v is Map) {
      out[k] = _sanitize(v.cast<String, dynamic>());
    } else if (v is List) {
      out[k] = v
          .map((e) => e is Map
              ? _sanitize(e.cast<String, dynamic>())
              : e)
          .toList();
    } else {
      out[k] = v;
    }
  });
  return out;
}
```

---

#### 2. Write the cache after each successful fetch

Once we receive data from Firestore, we take the first 10 posts, sanitize them, and store them in SharedPreferences:

```dart
Future<void> _cachePosts(List<Map<String, dynamic>> posts) async {
  final prefs = await SharedPreferences.getInstance();
  final sanitized = posts.take(10).map(_sanitize).toList();
  await prefs.setString('cached_posts', jsonEncode(sanitized));
  if (kDebugMode) {
    print(' cache updated (${sanitized.length} items)');
  }
}
```

---

#### 3. Read the cache in offline mode

When there’s no connectivity, we load the JSON string from SharedPreferences and decode it back into a list of maps:

```dart
Future<List<Map<String, dynamic>>> _getCachedPosts() async {
  final prefs = await SharedPreferences.getInstance();
  final raw = prefs.getString('cached_posts');
  return raw == null
      ? []
      : List<Map<String, dynamic>>.from(jsonDecode(raw));
}
```

---

#### 4. Choose between Firestore or cache when rendering

In the `build` method, we use a single `FutureBuilder` to check connectivity. If **offline**, we load from cache; if **online**, we listen to Firestore and then call `_cachePosts`:

```dart
Expanded(
  child: FutureBuilder<ConnectivityResult>(
    future: Connectivity().checkConnectivity(),
    builder: (context, connSnap) {
      if (!connSnap.hasData) {
        return const Center(child: CircularProgressIndicator());
      }
      final offline = connSnap.data == ConnectivityResult.none;

      // OFFLINE → LOAD CACHE
      if (offline) {
        return FutureBuilder<List<Map<String, dynamic>>>(
          future: _getCachedPosts(),
          builder: (context, cacheSnap) {
            if (!cacheSnap.hasData) {
              return const Center(child: CircularProgressIndicator());
            }
            final cached = cacheSnap.data!;
            if (cached.isEmpty) {
              return const Center(child: Text('No cached posts available'));
            }
            final filtered = _applySearchFilter(cached);
            return _buildPostsList(filtered);
          },
        );
      }

      // ONLINE → FIRESTORE + UPDATE CACHE
      return StreamBuilder<QuerySnapshot>(
        stream: postsStream,
        builder: (context, snap) {
          if (!snap.hasData) {
            return const Center(child: CircularProgressIndicator());
          }
          final dataMaps = snap.data!.docs.map((d) {
            final m = d.data() as Map<String, dynamic>;
            m['id'] = d.id;
            return m;
          }).toList();

          _cachePosts(dataMaps); // update cache
          final filtered = _applySearchFilter(dataMaps);
          return _buildPostsList(filtered);
        },
      );
    },
  ),
),
```

---

> **Strategy summary**  
> 1. **Network First**: on Home load, attempt to fetch from Firestore.  
> 2. **Write‑through Cache**: store the latest 10 posts locally in SharedPreferences.  
> 3. **Offline Fallback**: when offline, load posts from the local cache.

### Swift

## Ethics video

* [Link to video](https://uniandes-my.sharepoint.com/:v:/g/personal/j_mercado_uniandes_edu_co/EUMim5tmZQtKuqMQ_S4aDboBPlQDHs_zljVeG_NKdVzS1g?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=yuHPai)

