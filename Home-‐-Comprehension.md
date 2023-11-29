# Sample - Follow the template (copy and then complete)

> Directory (ies): List here the main directories 

> Purpose:Describe here what the source code assigned to your group does, 

> Dependencies with other Groups: G2, etc...


# 1. Group
> Directory (ies): 
- src\main\java\de\dennisguse\opentracks\data\models\WeatherInfo.java
- src\main\java\de\dennisguse\opentracks\services\WeatherFetchService.java
> Purpose: The main purpose was to retrieve the weather information on the day/time when the workout ended for the given location.  
- Issue [#189](https://github.com/rilling/OpenTracksConcordia/issues/189)
- API Example: http://api.weatherstack.com/current?access_key=fa97a8d025bc2ed677edfd981a7491b7&query=73.9484834,-72.09889
> **Purpose 1: Create a Model Class for Weather Info** 
- Issue [#231](https://github.com/rilling/OpenTracksConcordia/issues/231)
The source code creates a Weather Information Model class to map attributes like temperature, wind speed, humidity, and wind direction.

> **Purpose 2: Create a Service Class for Weather Data retrieval** 
- Issue [#232](https://github.com/rilling/OpenTracksConcordia/issues/232)
The source code creates a service class for Weather Data retrieval and implements helper methods like `getHttpURLConnection`, `getURL`.

> **Purpose 3: Implement a Method to Fetch Weather Data from Latitude and Longitude.**
- Issue [#233](https://github.com/rilling/OpenTracksConcordia/issues/233)
The source code implements a method `getWeatherData` that fetches weather data based on passed latitude and longitude.

> **Purpose 4: Extract function to get Temperature.**
- Issue [#234](https://github.com/rilling/OpenTracksConcordia/issues/234)
The source code implements a method `getTemperature` that fetches temperature data from the weather information.

> **Purpose 5: Extract function to get Wind Speed.**
- Issue [#235](https://github.com/rilling/OpenTracksConcordia/issues/235)
The source code implements a method `getWindSpeed` that fetches wind speed data from the weather information.

> **Purpose 6: Extract function to get Humidity.**
- Issue [#236](https://github.com/rilling/OpenTracksConcordia/issues/236)
The source code implements a method `getHumidity` that fetches Humidity data from the weather information.

> **Purpose 7:Extract function to get Wind Direction.**
- Issue [#237](https://github.com/rilling/OpenTracksConcordia/issues/237)
The source code implements a method `getWindDirection` that fetches wind direction-based data from the weather information.

### Impact of `WeatherInfo.java`
- **Model Enhancement**: Adding new fields for extended weather information will increase the complexity of `WeatherInfo.java` the class. Every additional attribute will require updates to serialization/deserialization logic and possible changes to Parcelable implementations, which can affect performance during object transmission.
- **Timestamping**: Including a timestamp for when the weather data was fetched will necessitate additional logic to handle time zones and daylight saving time, increasing the complexity of date and time management in the application.
- **GPS Data Storage**: Storing GPS coordinates will involve ensuring precision and potentially dealing with edge cases around geographical data handling.

### Impact of `WeatherFetchService.java`

- **API Interactions**: Integrating real-time and historical weather data fetching will add complexity to the API interactions. This includes handling API rate limits and response parsing for the new data points.
- **GPS Integration**: Incorporating GPS data to fetch location-specific weather data will require the service to handle additional parameters and potentially new logic for geolocation-based querying.
- **Security Measures**: Moving from a hardcoded API key to a secure key management system will enhance security but will require implementing new libraries or services, potentially impacting the application startup time and performance.


> Dependencies with other Groups: G2, etc...


# 2. Group 
> Directory (ies):
- src/main/res/xml/settings_announcements.xml
- src/main/res/values/strings.xml
- src/main/res/values/settings.xml
- src/main/java/de/dennisguse/opentracks/settings/PreferencesUtils.java
- src/main/java/de/dennisguse/opentracks/services/announcement/VoiceAnnouncementUtils.java
- src/main/java/de/dennisguse/opentracks/util/CTime.java

> Purpose: 

Time announcement Speech output [#178](https://github.com/rilling/OpenTracksConcordia/issues/178)

The source code should implement the Time of day announcement feature on select intervals.   

> **Purpose 1: Add a button to toggle the announcement switch for the current time.
> **Purpose 2: Add utility function to get current time of the system for issue.
> **Purpose 3: Introduce the utility class `SpeechTxtForTime` within the `de.dennisguse.opentracks.util` package. 
> **Purpose 4: Declare the necessary String variables in the settings.xml file and strings.xml file for the toggle switch which allows the user to toggle the announcement of the current time in specified intervals.
> **Purpose 5: Add setter method setVoiceAnnounceTime for setting voice_announce_time_key. This method allows setting the value of the voice announce time preference.
> **Purpose 6: Call the shouldVoiceAnnounceTime function using new classes CTime and SpeechTxtForTime.



Speech Output:
"Time: 14:45", "Total Route: 22KM". "Pace: 4:49", etc.

> Dependencies with other Groups: G2

# 3. Group 
> Directory (ies):
- src/main/java/de/dennisguse/opentracks
- src/main/java/de/dennisguse/opentracks/TrackListActivity.java
- src/main/res/layout/track_list.xml
- src/main/res/drawable/ic_activity_timer_24dp.xml
- src/main/res/menu/timer_menu.xml

> Purpose: 

> **Purpose 1:Adding a Timer Dropdown Menu**
- Issue [#218](https://github.com/rilling/OpenTracksConcordia/issues/218)
Designing a timer icon and a corresponding dropdown menu that allows user to select some time to delay the tracking

> **Purpose 2:Show an information popup for selected time**
- Issue [#219](https://github.com/rilling/OpenTracksConcordia/issues/219)
When user selects a delayed time there should be a popup showing that the tracking will start after the selecting delay time

> **Purpose 3:Design a label popup information**
- Issue [#220](https://github.com/rilling/OpenTracksConcordia/issues/220)
Design the front end for the popup shows the corresponding information when the delayed time is selected

> **Purpose 4:Implement the delayed start time**
- Issue [#221](https://github.com/rilling/OpenTracksConcordia/issues/221)
Change the code to work according to the delayed time selected from the menu when cliking the start button

> **Purpose 5:Design Timer overlay**
- Issue [#222](https://github.com/rilling/OpenTracksConcordia/issues/222) 
Design the UI for the countdown time overlay that will be displayed if the user chooses to start at a delayed time

> **Purpose 6:Implement the countdown overlay**
- Issue [#224](https://github.com/rilling/OpenTracksConcordia/issues/224) 
Design the UI for the countdown timer overlay appears on start tracking and close once the timer is finished

> **Purpose 7:Handle the delay time.**
- Issue [#225](https://github.com/rilling/OpenTracksConcordia/issues/225) 
  This implements a method which handles the delayed time, sets the delay time according to the time selected in the menu

> Dependencies with other Groups:
- There are no dependencies with other groups.



# 4. Group
> Directories: 
- src/main/java/de/dennisguse/opentracks
- src/main/java/de/dennisguse/opentracks/chart
- src/main/java/de/dennisguse/opentracks/data/models (used in resolving [#177](https://github.com/rilling/OpenTracksConcordia/issues/177))
- src/main/java/de/dennisguse/opentracks/services (used in resolving [#177](https://github.com/rilling/OpenTracksConcordia/issues/177))
- src/main/java/de/dennisguse/opentracks/services/announcement (used in resolving [#185](https://github.com/rilling/OpenTracksConcordia/issues/185))
- src/main/java/de/dennisguse/opentracks/util (used in resolving [#185](https://github.com/rilling/OpenTracksConcordia/issues/185))
- src/androidTest/java/de/dennisguse/opentracks/introduction (used in resolving [#298](https://github.com/rilling/OpenTracksConcordia/issues/298))
- src/main/res/values/strings.xml (used in resolving [#297](https://github.com/rilling/OpenTracksConcordia/issues/297))

> Purpose1: The source code assigned to the group is used to display statistics that are frequently updated.
(to be enhanced)
- Issue [#177](https://github.com/rilling/OpenTracksConcordia/issues/177)
Issue was to give user option to select one of the 3 feature (show speed, distance or heart rate) that user needs and show that data in the notification. The feature uses multiple files. The files that were used for resolving this files are (not all files have code changes but were dependent for execution)

   - `Startup.java`: The `Startup` class serves as the application's entry point, handling important initialization procedures, version logging, preferences setup, and crash handling. It identifies the process for crash reporting, manages the SQLite database name, and sets default unit and night mode preferences.
   
   - `TrackListActivity.java`: `TrackListActivity` manages the display of tracks in OpenTracks. It handles permissions, UI initialization, user interface actions, menu handling, GPS and recording status, and more. The activity supports track deletion, loader callbacks, search functionality, and various lifecycle methods.
   
   - `TrackRecordingManager.java`: `TrackRecordingManager` manages track recording, including starting, ending, and updating track information. It handles data storage, altitude corrections, and marker insertion. The class is designed to handle the recording of tracks, track points, and associated statistics.
   
   - `TrackRecordingService.java`: `TrackRecordingService` manages track recording as a foreground service in Android. It handles track recording, notifications, voice announcements, and periodic updates. The service ensures continued operation in the background and utilizes a `WakeLock` to keep the CPU awake.
   
   - `TrackRecordingServiceConnection.java`: `TrackRecordingServiceConnection` acts as a wrapper for managing the connection to `TrackRecordingService` in an Android application. It provides methods for starting, binding, unbinding, stopping the service, adding markers, and stopping track recording.
   
   - `TrackRecordingServiceNotificationManager.java`: `TrackRecordingServiceNotificationManager` manages the content of notifications shown by `TrackRecordingService`. It creates a notification channel, initializes the notification builder, and updates notification content based on the track point, statistics, and preferences.
   
   - `Distance.java`: The `Distance` class represents a distance measurement and provides utility methods for working with distances. It supports various unit conversions, arithmetic operations, and comparisons.
   
   - `DistanceFormatter.java`: `DistanceFormatter` is responsible for formatting distances based on the specified unit system, decimal count, and distance threshold. It follows the builder pattern for customization and provides methods for formatting distances.
   
   - `HeartRate.java`: The `HeartRate` class is a simple data model representing a heart rate value. It is implemented as a record, providing immutability and simplicity.
   
   - `HeartRateZones.java`: `HeartRateZones` is a utility class for determining text color associated with heart rate zones. It uses a specified maximum heart rate and predefined zones to determine the
   
   - `Speed.java`: The `Speed` class represents a speed value and provides utility methods for handling speed conversions. It supports various constructors for creating instances based on different parameters, static methods for mathematical operations, and instance methods for conversions between different unit systems.
   
   - `SpeedFormatter.java`: `SpeedFormatter` is responsible for formatting speed values based on the specified unit system and whether the result should be in speed or pace. It follows the builder pattern for customization and provides methods for formatting speeds.

   - `string.xml`: This is an XML file, typically used in Android development to define resources like strings, arrays, and other UI-related elements.

   - `IntroductionActivityTest.java`: `IntroductionActivityTest` essentially automates interactions with UI elements and verifies whether certain expected behaviors or states are achieved within the IntroductionActivity of the Android application.

> Purpose2: The source code assigned to the group is used to announce the user's statistics and needs to be edited to include motivational quotes also (speech output).
- Issue [#185](https://github.com/rilling/OpenTracksConcordia/issues/185)
Issue was to give user option to select one of the 3 feature (show speed, distance or heart rate) that user needs and show that data in the notification. The feature uses multiple files. The files that were used for resolving this files are (not all files have code changes but were dependent for execution)

   - `VoiceAnnouncementManager.java`: The `VoiceAnnouncementManager` class serves as the voice announcement handler. Meaning it handles when (at a time or distance schedule) and which announcement (stats or quotes) should be spoken.

   - `VoiceAnnouncement.java`: The `VoiceAnnouncement` class serves to announce the statistics or message by calling the text to speech functionality

   - `VoiceAnnouncementUtils.java`: The `VoiceAnnouncementUtils` class serves as a sort of middleware between the voice announcements and the sentences to be spoken. It appends multiple statistics together like time and distance and when it comes to motivational message announcements, it randomizes between them for a variety of encouragement quotes.
 
   - `MotivationalAnnouncements.java`: The `MotivationalAnnouncements` class is to show modularity and it contains a set of predefined messages set by the developer that serves as the string to be passed to the function that would be called in a class to convert the text to speech.

   - `TextToSpeech Class`: This class handles the core functionality of announcing the messages. The package `android.speech.tts` is used in this to synthesize speech from text for immediate playback. An instance of this class is created and then used  whenever an announcement should be made. At the end, the instance is stopped and tts service is shutdown.
   - Voice announcement is a service as part of the OpenTracks application. One of the important aspect of this service is that it is able to perform tasks at regular intervals of time by keeping track of statistics related to the Time. After performing the desired tasks, the service could be stopped.
   - All the statistics related to the Distance, time, speed and other activities could be accessed through this and could be announced to the user. 

> Dependencies: There are no dependencies with any other groups.

# 5. Group
### Directories modified: 
* src/main/java/de/dennisguse/opentracks/TrackListActivity.java
* src/main/java/de/dennisguse/opentracks/TrackRecordingActivity.java
* src/main/java/de/dennisguse/opentracks/TrackStoppedActivity.java
* src/main/java/de/dennisguse/opentracks/services/TrackRecordingService.java
* src/main/java/de/dennisguse/opentracks/services/announcement/VoiceAnnouncement.java
* src/main/res/drawable/ic_baseline_play_arrow_24.xml
* src/main/res/layout/interval_list_view.xml
* src/main/res/layout/statistics_recorded.xml
* src/main/res/layout/track_recording.xml
* src/main/res/layout/track_stopped.xml
* src/main/res/menu/track_menu_custom.xml

### Purpose:
* Ensure the initial screen provides a seamless and user-friendly experience.
* Implement a clearly visible and labeled START/STOP/RESUME button for straightforward user interaction.
* Address any existing or newly created bugs within the corresponding execution flow.

### Explanation:
* `TrackListActivity.java`: The `TrackListActivity` class extends `AbstractTrackDeleteActivity` to implement functionality that displays a list of all previously or recently completed tracks. This class interacts with the `TrackRecordingService` and `TrackRecorded` activity to retrieve detailed information about the tracks.
* `TrackRecordingActivity.java`: The `TrackRecordActivity` class extends `AbstractActivity` to implement functionality for displaying, recording, or resuming a track activity. It is designed to ensure that the screen remains active and presents pertinent information about the current tracking session based on the selected option.
* `TrackStoppedActivity.java`: The `TrackStoppedActivity` class extends `AbstractTrackDeleteActivity` to implement functionality that displays details of the currently executing track, for both pause and stop actions. This class interacts with `TrackEditActivity.java` to present the relevant elements of the tracking status.
* `TrackRecordingService.java`: The `TrackRecordingService` class primarily orchestrates the comprehensive functionality of tracking speed, distance, and time. It achieves this by interfacing with relevant programs that handle GPS, clock, and other necessary components. Additionally, the class interacts with the `NotificationManager` to present notifications that convey information about the current tracking status.
* `VoiceAnnouncement.java`: The `VoiceAnnouncement` class is tasked with converting digital statistics of the current tracking into modulated speech.

### Dependencies:

# 6. Group
## Directories
- src/main/res/layout/track_stopped.xml
- src/main/res/layout/track_recording.xml
- src/main/res/layout/track_list.xml
- src/main/java/de/dennisguse/opentracks/TrackListActivity.java
- src/main/java/de/dennisguse/opentracks/TrackRecordingActivity.java

## Purpose

### Start/Stop Button Modification:
- Refined the Start/Stop button to be more descriptive and user-friendly. The updated design ensures clarity, making it intuitively understandable for users to initiate or halt processes.

### Consistent UI Enhancement Across Views:
- Implemented a cohesive design approach by updating all related buttons in various views that share the same purpose. This consistency not only improves the overall aesthetics but also streamlines user interaction.

### Introduction of Pause and Resume Functionality:
- Introduced additional states and buttons, such as the Pause and Resume buttons, to provide users with more control over ongoing processes. This enhancement allows users to temporarily halt and later resume tasks according to their preferences.

### Extended Functionality Integration:
- Implemented the necessary functionality to ensure that each button performs its intended action seamlessly. This includes backend enhancements to enable the buttons to execute tasks effectively, ensuring a smooth and responsive user experience.

## Explanation

1. Track Stopped Screen (src/main/res/layout/track_stopped.xml):
This file governs the layout of the screen accessed when the user pauses tracking. Notably, adjustments have been made to the Resume and Finish buttons to address a specific issue. Styling elements have been incorporated in alignment with documented requirements.
2. Track List Screen (src/main/res/layout/track_list.xml):
Responsible for defining the layout structure of a screen displaying a list of tracks and associated UI elements. Modifications to this file primarily focus on introducing a styled "START WORKOUT" button, contributing to a more user-friendly interface.
3. Track List Activity (src/main/java/de/dennisguse/opentracks/TrackListActivity.java):
This Java file plays an important role in managing the Track List screen. Team members have worked on improving the intuitiveness of the "Start" button, making colour adjustments for visual appeal, and refining the functionality related to the "Stop/Resume" action.
4. Track Recording Screen (src/main/res/layout/track_recording.xml):
The UI of the hold-to-stop button has been enhanced for improved clarity and accessibility. The button, now labelled "HOLD TO STOP," ensures a more intuitive understanding of its functionality during ongoing processes.
5. Track Recording Activity (src/main/java/de/dennisguse/opentracks/TrackRecordingActivity.java):
This Java file governs the functionality of the "stop" button, which has been transformed into a "pause" function within the "holdToStopButton." Users can now temporarily halt ongoing activities and resume them seamlessly. Additionally, colour and layout modifications have been applied to align with specified design requirements.

## Enhancement request:

### Issue #192: Change START button

**Problem:** Currently the start button is not clearly labeled.
**Solution:** The button buttons were modified so that they have different states: START,STOP, RESUME. and be even label that way + different colour which enhances the overall UI experience. Buttons were also changed so that they were more intuitive and user friendly.

**Subtask 1:** Update the Resume and Finish button in the pause mode #248
update the Resume and Finish button in the pause mode in accordance with the issue which allows users pause functionality.

**Subtask 2:** Change Start button functionalities. #249
Created the START button and added its necessary functionalities.

**Subtask 3 :** Modify button functionality and color update. #250
Enhanced the intuitiveness of the "Start" button by making color modifications for a more visually appealing design. Additionally, adjusted the functionality to improve user understanding, particularly in relation to the "Stop" action.

**Subtask 4 :** Change the colors and layout of the button. #251
Modified both the color and layout of the button in accordance with the specified requirements, ensuring that the changes align with the desired design specifications.

**Subtask 5 :** Modify hold to pause button to be more descriptive. #252
The existing hold-to-pause button was modified to be more descriptive and display a better design with a dark background tint and utilizing a monospace font. Its linked functionality dictates its behavior.

**Subtask 6 :** Add a updated Start Button to the layout and style it accordingly. #253
The button is crafted to align visually with the app's overarching design, displaying a dark background tint and utilizing a monospace font. Its behavior, including the actions triggered upon clicking the button, is determined by its associated functionality.

**Subtask 7 :** Make changes in Start button to better suit the requirements. #254
Revised the operation of the 'Stop' button to now function as a 'Pause' button within the 'HoldToStopButton' feature.

# 7. Group
## Directories
- `src/main/res/values/`
- `src/main/res/xml/`
- `src/main/java/de/dennisguse/opentracks/settings/`
-  `src/main/java/de/dennisguse/opentracks/services/announcement/`

## Purpose

-   The view layer code lies in the file settings_announcement.xml.
    
-   So the source code lies in the announcement folder in services. There are mainly 3 files namely VoiceAnnouncement.java, VoiceAnnouncementManager.java and VoiceAnnouncement.java
    
-   VoiceAnnouncementManager.java is responsible for setting up the text to speech service as well as stop it at the end of sprint. It also has functions which sets the frequency of announcements based on user settings. Also, it checks if the service has been setup and act as a middleware between Manager and Util.
    
-   VoiceAnnouncement.java has all the special use case functions as changing the focus of announcement to different modes, check for tts service. Lastly, VoiceAnnouncementUtils.java implements the method of checking the metrics, whether it is miles, metres. Km etc. It also has one announce() method which takes all of the statistics and build a text string of what to announce based on the stats and user preference and return it to Manager which actually runs the text-to-speech service to announce the track stats.



## Enhancement Request

### Issue #181: Current Heart Rate as Speech Output
- **Problem**: The existing speech output options only allow selecting average heart rates, lacking the functionality to announce the current heart rate during short sprints.

- **Proposed Solution**: Introduce an option to select and vocalize the current heart rate (as displayed on the interface) for speech output. Additionally, include a preference setting to enable/disable this feature.

1. **SubTask 1: Add UI for Announcement of Current Heart Rate in Settings** (#269) - Development of user interface elements within settings to accommodate the selection of the current heart rate for vocal output.

2. **SubTask 2: Make a Function to Return Boolean Based on User Preference** (#270) - Create a function to determine the user's preference setting for enabling or disabling the current heart rate announcement.

3. **SubTask 3: Make a Unit Test Case Function for User Preference** (#271) - Develop unit test cases to validate the functionality of user preference settings related to the heart rate announcement.

4. **SubTask 4: Locate and Implement the Heart Rate Voice Announcement based on UI** (#272) - Implement the functionality to vocalize the current heart rate based on the user's selection in the settings.

5. **SubTask 5: Integrate the Heart Rate Data from the Sensor** (#273) - Integration of heart rate data from sensors to accurately capture real-time heart rate values for speech output.

6. **SubTask 6: Integrate Max Heart Rate Announcement at the End of Sprint** (#274) - Incorporate functionality to announce the maximum heart rate achieved at the end of a sprint activity.

7. **# Quality Assurance for Issue #181** (#275) - Responsible for ensuring code integrity, identifying bad coding practices, and verifying successful code compilation for implemented feature.


# 9. Group
> Directories : src/main/java/de/dennisguse/opentracks/publicapi/

### Purpose :
The Java classes are part of an Android application that involves tracking outdoor activities such as running, cycling, etc. The classes are designed to expose certain functionalities through a public API, allowing external components to interact with the application. The three classes—`AbstractAPIActivity`, `StartRecording`, and `StopRecording`—are essential in managing the lifecycle of tracking activities, starting and stopping recording sessions, and handling related tasks.

### Classes : 

1. **AbstractAPIActivity.java:**
   - **Purpose:** This class serves as the base activity for API-related actions, providing a common structure for handling API requests. It extends the `AppCompatActivity` from Android, indicating that it is a user interface component.
   - **Key Features:**
      - **Service Connection:** Establishes a connection to the `TrackRecordingService`, a critical component responsible for managing the recording of activities.
      - **API State Checking:** Verifies if the public API is enabled through user preferences.
      - **Lifecycle Management:** Initiates the necessary actions during the activity lifecycle, including creation and finishing based on API availability.
      - **Toast Notification:** Displays a notification if the public API is disabled.

2. **StartRecording.java:**
   - **Purpose:** This class extends `AbstractAPIActivity` and focuses on initiating the recording of a new activity track.
   - **Key Features:**
      - **Starts New Track:** Utilizes the `TrackRecordingService` to commence a new activity track.
      - **Metadata Update:** Updates the track metadata based on the provided bundle of information, such as track name, activity type, and description.
      - **Dashboard Integration:** Optionally starts a dashboard if the public API dashboard feature is enabled.
      - **Foreground Service:** Configures the service to run in the foreground.

3. **StopRecording.java:**
   - **Purpose:** Also extending `AbstractAPIActivity`, this class handles the conclusion of an ongoing activity recording.
   - **Key Features:**
      - **Ends Current Track:** Utilizes the `TrackRecordingService` to end the current activity track.
      - **Export:** Initiates the export of recorded activity data, such as workout details.
      - **Foreground Service:** Inherits the configuration for running the service in the foreground.
      - **Post-Stop Service Control:** Specifies whether to stop the service after the recording is stopped.

### Relation of Each Class:
1. **AbstractAPIActivity -> StartRecording:**
   - `StartRecording` extends `AbstractAPIActivity`, inheriting its structure and functionality.
   - `StartRecording` provides the concrete implementation of the `execute` method required by `AbstractAPIActivity`.
   - The `execute` method in `StartRecording` is called when the `TrackRecordingService` connection is established, initiating the recording of a new activity track.

2. **AbstractAPIActivity -> StopRecording:**
   - Similar to `StartRecording`, `StopRecording` extends `AbstractAPIActivity`.
   - `StopRecording` provides the concrete implementation of the `execute` method.
   - The `execute` method in `StopRecording` is triggered when the `TrackRecordingService` connection is established, ending the current activity track and triggering the export of activity data.

3. **StartRecording <-> StopRecording:**
   - Both `StartRecording` and `StopRecording` share a common base class, `AbstractAPIActivity`.
   - They exhibit a similar structure and lifecycle management, ensuring a consistent approach to handling API-related actions.
   - While `StartRecording` focuses on initiating activity recording, `StopRecording` concentrates on concluding recording and exporting data.

### Additional Classes used:

1. **ContentProviderUtils.java**:
    - Handles interactions with the content provider, possibly for retrieving or modifying track-related information.

2. **RecordingData.java**:
    - Contains data related to the ongoing recording, likely providing access to the current track being recorded.

3. **TrackRecordingService.java**:
    - Manages the recording of tracks, exposing methods to start, stop, and retrieve information about ongoing recordings.

4. **ExportUtils.java**:
    - Contains utilities for exporting workout data, presumably related to tracks or recordings. 



# 10. Group

### Directories: 
* src/main/java/de/dennisguse/opentracks/viewmodels
* src/main/java/de/dennisguse/opentracks/settings/PreferencesUtils.java

### Purpose: 
1. The code within the `viewmodels` directory is dedicated to presenting the user's movement statistics and related details, such as time, distance, and speed. The classes contained in this directory include:

   -  `ClockViewHolder.java`- This class functions as a view holder specifically tailored for displaying a clock, showcasing the current date and time.

   - `GenericStatisticsViewHolder.java`- Designed for view holders used in presenting statistics related to recorded tracks in the app, this class encompasses details such as the current date and time, user's covered distance, moving time, total time, and speed metrics (max speed, moving speed, and average speed) throughout the entire movement. The class hierarchy offers a modular and extensible framework for displaying statistics.
      
   - Subclasses of `GenericStatisticsViewHolder.java`- 
      - `Distance` - Represents distance-related statistics.

      - `TotalTime` - Represents total time-related statistics.

      - `MovingTime` - Represents moving time-related statistics.

      - `SpeedOrPace` (Abstract Class) - Represents either speed or pace statistics.

      - `PaceVH` - Represents pace statistics.

      - `AverageMovingSpeed` - Represents average moving speed-related statistics.

      - `AverageSpeed` - Represents average speed-related statistics.

      - `MaxSpeed` - Represents maximum speed-related statistics.

      - `AverageMovingPace` - Represents average moving pace-related statistics.

      - `AveragePace` - Represents average pace-related statistics.

      - `FastestPace` - Represents fastest pace-related statistics.

      - `Altitude` - Represents altitude-related statistics.

      - `Gain` - Represents altitude gain-related statistics.

      - `Loss` - Represents altitude loss-related statistics.

      - `Coordinates` - Represents location coordinates-related statistics.

   - `Mapping.java`- A utility class providing a method for establishing a mapping between string keys and callable objects responsible for instantiating specific instances of `StatisticViewHolder.java`. This mapping dynamically creates instances of view holders for various statistics based on string keys. The purpose is to centralize and offer a convenient way to create instances of different `StatisticViewHolder.java` subclasses using string identifiers. This proves useful in scenarios where the displayed statistics are configurable or dynamic, functioning as a factory for creating appropriate view holders.

   - `SensorStatisticsViewHolder.java`- This abstract base class for view holders handles the presentation of sensor-related and location-based statistics, including time, date, distance, and speed within an overall movement captured in a single stats record.

   - Subclasses of `SensorStatisticsViewHolder.java`- 

      - `SensorHeartRate` - Represents heart rate sensor-related statistics.

      - `SensorCadence` - Represents cadence sensor-related statistics.

      - `SensorPower` - Represents power sensor-related statistics.

   - `StatisticViewHolder.java`- Serving as a generic base, this class facilitates the creation of view holders capable of displaying diverse types of statistics in the app. The integration of data binding and the abstraction provided by this class presents a flexible and extensible approach for managing various statistics in a modular manner.

2. Calculate calories burnt Issue [#188](https://github.com/rilling/OpenTracksConcordia/issues/188). The primary problem is that the OpenTracks application lacks the functionality to compute the calories burnt during an exercise session. To address this issue, we are working on a solution that involves incorporating factors such as age, duration, weight, and the type of exercise to accurately calculate the calories burned. 
* We are using the below formula:
> * Calculate Basal Metabolic Rate (BMR): You can use the Harris-Benedict equation to estimate BMR.
> * For men: BMR = 88.362 + (13.397 x weight in kg) + (4.799 x height in cm) - (5.677 x age in years)
> * For women: BMR = 447.593 + (9.247 x weight in kg) + (3.098 x height in cm) - (4.330 x age in years)

Class used:
   -  `PreferencesUtils.java`-  Provides methods for interacting with Android's `SharedPreferences`. `SharedPreferences` is a key-value store where you can save primitive data types persistently across app sessions. This utility class abstracts the interaction with `SharedPreferences`, providing a convenient interface for the rest of the application to read and write preferences. It includes some error handling to account for potential mismatches in data types.

Following subtasks are generated for Issue [#188](https://github.com/rilling/OpenTracksConcordia/issues/188)

* Issue [#283](https://github.com/rilling/OpenTracksConcordia/issues/283): Get user default values from user preference.
* Issue [#284](https://github.com/rilling/OpenTracksConcordia/issues/284): Get user gender from user preference
* Issue [#285](https://github.com/rilling/OpenTracksConcordia/issues/285): Get user weight from user preference
* Issue [#286](https://github.com/rilling/OpenTracksConcordia/issues/286): Get user height from user preference
* Issue [#287](https://github.com/rilling/OpenTracksConcordia/issues/287): Get user age from user preference
* Issue [#288](https://github.com/rilling/OpenTracksConcordia/issues/288): Calculate calories based on Basal Metabolic Rate (BMR)


# 11. Group
Directories: `** Main Directories**`
              `1.src/main/java/de/dennisguse/opentracks/settings`
  	      `2.src/main/java/de/dennisguse/opentracks/ui/aggregatedStatistics`
              `3.src/main/res/value`
              `4.src/main/res/xml`
             `5.src/main/java/de/dennisguse/opentracks/ui/aggregatedStatistics/AggregatedStatisticsAdapter.java`
             `6.src/main/java/de/dennisguse/opentracks/settings/AggregatedStatsSettingsFragment.java`
             `7.src/main/java/de/dennisguse/opentracks/settings/MainSettingsFragment.java`
             `8.src/main/res/values/settings.xml`
             `9.src/main/res/values/strings.xml`
             `10.src/main/res/xml/settings_aggregated_stats.xml`
***
`

**Purpose**: Add the aggregated stats to the setting menu and displaying it whenever the user switches on the aggregated stats option.
         To comprehend the purpose and functionality of the source code assigned to our group, The key components and the roles within the context of a fitness or activity tracking application:
## explaination

1. **Enhancement of Aggregated Statistics Feature:**
   - The primary function of the source code is to enhance the application's ability to display aggregated statistics related to user activities. This includes metrics like total distance covered, total time spent on activities, average pace, and the fastest pace achieved.
   - The new feature being introduced is the calculation and display of total elevation gain. This is particularly relevant for users engaged in outdoor activities such as hiking, trail running, or mountain biking, where elevation gain is a significant metric.

2. **Customizable Dashboard Implementation:**
   - A significant portion of the source code is dedicated to creating a customizable dashboard for users. This dashboard allows users to select and display the statistics that are most relevant to them.
   - Customizability means users can choose to display metrics like total elevation gain, alongside other standard metrics, based on their personal preferences or the specific requirements of their fitness regime.

3. **Integration with Existing Application Structure:**
   - The source code is designed to integrate seamlessly with the existing structure of the application. This includes compatibility with data collection methods, user interface elements, and the overall design ethos of the app.
   - It should interact efficiently with the app's database to fetch and display the required data without significant performance impact.

4. **User Interface and User Experience Considerations:**
   - Part of the source code will focus on the user interface (UI) aspects, ensuring that the new features are accessible, easy to understand, and visually consistent with the rest of the application.
   - It should also consider the user experience (UX), ensuring that the process of customizing the dashboard is intuitive and adds value to the user's interaction with the app.

5. **Data Handling and Accuracy:**
   - Ensuring the accuracy of the data, especially for the newly introduced metrics like elevation gain, is crucial. The source code must include algorithms or methods for accurately calculating these metrics based on user activity data.
   - It must also handle data securely and efficiently, respecting user privacy and ensuring that the performance of the app is not compromised.

### **Subclasses of Aggregated Statistics**

`Distance - Represents distance-related statistics.`

`TotalTime - Represents total time-related statistics.`

`MovingTime - Represents moving time-related statistics.`

`SpeedOrPace (Abstract Class) - Represents either speed or pace statistics.`

`AverageMovingSpeed - Represents average moving speed-related statistics.`

`AverageSpeed - Represents average speed-related statistics.`

`MaxSpeed - Represents maximum speed-related statistics.`

`AverageMovingPace - Represents average moving pace-related statistics.`

`AveragePace - Represents average pace-related statistics.`

`FastestPace - Represents fastest pace-related statistics.`

`Altitude - Represents altitude-related statistics.`

`Gain - Represents altitude gain-related statistics.`

        
         

Dependencies: No dependenvies with other groups