# Sample - Follow the template (copy and then complete)

> Directory (ies): List here the main directories 

> Purpose:Describe here what the source code assigned to your group does, 

> Dependencies with other Groups: G2, etc...


# 1. Group
> Directory (ies): List here the main directories 

> Purpose:Describe here what the source code assigned to your group does, 

> Dependencies with other Groups: G2, etc...


#2. Group ....

# 4. Group
> Directories: 
- src/main/java/de/dennisguse/opentracks/chart
- src/main/java/de/dennisguse/opentracks/data/models (used in resolving [#177](https://github.com/rilling/OpenTracksConcordia/issues/177))
- src/main/java/de/dennisguse/opentracks/services (used in resolving [#177](https://github.com/rilling/OpenTracksConcordia/issues/177))
- src/main/java/de/dennisguse/opentracks (used in resolving [#177](https://github.com/rilling/OpenTracksConcordia/issues/177))

> Purpose: The source code assigned to the group is used to display statistics that are frequently updated.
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

> Dependencies:

# 6. Group
> Directories: src/main/java/de/dennisguse/opentracks/

> Purpose: Add different states of START,STOP, RESUME to the tracking feature along with additional visual enhancements.




> Dependencies: 

# 10. Group
> Directories: src/main/java/de/dennisguse/opentracks/viewmodels

> Purpose: TODO

> Dependencies: