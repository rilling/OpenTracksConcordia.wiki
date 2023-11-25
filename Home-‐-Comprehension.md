# Sample - Follow the template (copy and then complete)

> Directory (ies): List here the main directories 

> Purpose:Describe here what the source code assigned to your group does, 

> Dependencies with other Groups: G2, etc...


# 1. Group
> Directory (ies): List here the main directories 

> Purpose:Describe here what the source code assigned to your group does, 

> Dependencies with other Groups: G2, etc...


# 2. Group 
> Directory (ies):
- src/main/res/xml/settings_announcements.xml
- src/main/res/values/strings.xml
- src/main/res/values/settings.xml
- src/main/java/de/dennisguse/opentracks/settings/PreferencesUtils.java
- src/main/java/de/dennisguse/opentracks/services/announcement/VoiceAnnouncementUtils.java
- src/main/java/de/dennisguse/opentracks/util/CTime.java

> Purpose: Implemented the Time of day announcement feature on select intervals.
* For example: 
Speech Output:
"Time: 14:45", "Total Route: 22KM". "Pace: 4:49", etc.

> Dependencies with other Groups: G2


# 4. Group
> Directories: 
- src/main/java/de/dennisguse/opentracks
- src/main/java/de/dennisguse/opentracks/chart
- src/main/java/de/dennisguse/opentracks/data/models (used in resolving [#177](https://github.com/rilling/OpenTracksConcordia/issues/177))
- src/main/java/de/dennisguse/opentracks/services (used in resolving [#177](https://github.com/rilling/OpenTracksConcordia/issues/177))
- src/main/java/de/dennisguse/opentracks/services/announcement (used in resolving [#185](https://github.com/rilling/OpenTracksConcordia/issues/185))
- src/main/java/de/dennisguse/opentracks/util (used in resolving [#185](https://github.com/rilling/OpenTracksConcordia/issues/185))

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

> Purpose2: The source code assigned to the group is used to announce the user's statistics and needs to be edited to include motivational quotes also (speech output).
- Issue [#185](https://github.com/rilling/OpenTracksConcordia/issues/185)
Issue was to give user option to select one of the 3 feature (show speed, distance or heart rate) that user needs and show that data in the notification. The feature uses multiple files. The files that were used for resolving this files are (not all files have code changes but were dependent for execution)

   - `VoiceAnnouncementManager.java`: The `VoiceAnnouncementManager` class serves as the voice announcement handler. Meaning it handles when (at a time or distance schedule) and which announcement (stats or quotes) should be spoken.

   - `VoiceAnnouncement.java`: The `VoiceAnnouncement` class serves to announce the statistics or message by calling the text to speech functionality

   - `VoiceAnnouncementUtils.java`: The `VoiceAnnouncementUtils` class serves as a sort of middleware between the voice announcements and the sentences to be spoken. It appends multiple statistics together like time and distance and when it comes to motivational message announcements, it randomizes between them for a variety of encouragement quotes.
 
   - `MotivationalAnnouncements.java`: The `MotivationalAnnouncements` class is to show modularity and it contains a set of predefined messages set by the developer that serves as the string to be passed to the function that would be called in a class to convert the text to speech.



> Dependencies:

# 6. Group
> Directories: src/main/java/de/dennisguse/opentracks/

> Purpose: Add different states of START,STOP, RESUME to the tracking feature along with additional visual enhancements.




> Dependencies: 

# 10. Group
> Directories: src/main/java/de/dennisguse/opentracks/viewmodels

> Purpose: The code within the `viewmodels` directory is dedicated to presenting the user's movement statistics and related details, such as time, distance, and speed. The classes contained in this directory include:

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

> Dependencies: