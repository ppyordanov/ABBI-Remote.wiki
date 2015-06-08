Functional requirements using the MoSCoW rating system:

**Android client**:

- battery status
- sound status
- sound volume
- battery warnings
- battery animations
- sound modes
  - continuous playback
  - intermittent playback
  - .wav file playback
- bluetooth device scanning
- multiple bluetooth device connection - using a multi-threading implementation
- activity levels detection
- motion detection (external libraries/ code inclusion)
- data logging functionality to be used by the server application
- bracelet status modes (hyper-active, moving, idle)

**Web Server**:

- client data logging
- data statistics display
- sorted statistical data based on user-specific filters (most, least active bracelet)
- control bracelet configuration wirelessly
- check bracelet status (modes, settings, etc.)
- DiscoverMyAbbi functionality
- activity levels visualization (using the data logs for the gyroscope, compas and accelerometer sensors)
- possibly store bracelet meta-data (ID, description)

*Kinect interaction facilitation