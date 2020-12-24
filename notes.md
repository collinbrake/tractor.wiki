### Notes About Farm-ng Tractor Code

- **The root level Makefile is a script to invoke cmake among other things**
  
  - `cd build/ && make -j <cores>` to build C++ code
  - don't run `make cpp` unless cmake config has changed or other reason
  
- **Testing**
  
  - `build/modules/core/cpp/farm_ng/log_playback --help`
  - `.setup.bash && python -m farm_ng.core.ipc`
    - in another shell tab run `build/modules/core/cpp/farm_ng/ipc_logger`
      - every process advertises itself and will be seen on the ipc log
  - Web portal
    - `PORT=8080 build/go/farm_ng_webservices`
    - go to localhost:8080 in a browser
      - if the ipc_logger is running, it should show up in the processes block on the right
    - Could write a python script and display data here
  
- **Task 2: Read `.bag` files into farm-ng protobuf format**

  - Building Perception Module
    - [CMakeList.txt](https://github.com/ethanrublee/tractor/blob/ccd458c0b900331542eea8da51088ece66bd3188/modules/perception/cpp/farm_ng/perception/CMakeLists.txt)
      - [Line 6](https://github.com/farm-ng/tractor/pull/168/files#diff-c077623ba6649742c5d9fbc4a7cda40ab47af78f2be991a64169f67c561d8c90R6)
        - Includes all cpp files and headers in build?
        - Uses frame_grabber library
  - Important files in [this pull request](https://github.com/farm-ng/tractor/pull/168/files)
    - `camera_pipeline.proto`
      - Defines `CameraConfig` with `enum` for camera model (435i, Azure Kinect, etc)
    - `depthmap.proto`
      - Defines `Depthmap` as a protobuf `message`
        - Has `enum Range`
        - stores the pixel data as a `farm_ng.core.Resource` from `farm_ng/core/resource.proto`
    - `image.proto`
      - now includes a `Depthmap` in addition to other resource for color image
        - `CameraConfig is assumed to be the same as for the color image
    - `kinematics.proto`
      - Stores machine location
  - [This file is the template for the program I need to make](https://github.com/farm-ng/tractor/blob/master/modules/perception/cpp/farm_ng/create_video_dataset.cpp)
  - Ethan is creating programs and protobufs to capture and create a video dataset from scratch
    - This piece converts bag files to videos so we can make a dataset from what we have already captured

- **Notes from Task 2 Meeting with Farm-ng, 2020-12-23**

  - Important reference files, objects, and functions:

    - camera_pipeline.proto
      - contains the `CameraConfig` message
    - frame_grabber_intel
      - Factor out functions we need from here into a header file for modularity
        - `SetCameraModelFromRs`
        - `RS2FrameToMat`
          - We need to create parallel function `RS2FrameDepthToMat`
            - Either just in `rs2_bag_to_log.cpp` or in the above mentioned header file

    - `CameraModel` should be populated from the bag file intrinsics
    - `VideoStreamer` should be extended to depth/jpeg
      - `if mode == jpegSequence:`
        - write image to disk
          - use formated number string for frame name

  - Project concepts/principles

    - A `farm-ng.core.Resource` can hold anything with a path, i.e. a video or image
    - Every program has a `.proto` file with the same name
      - There is a message for each of the following objects
        - `<program_name>Configuration`
          - holds all data necessary to run program
          - this may come from a configuration file sent on the event bus by another program (the GUI) or may be populated by command line flags (`gflags`)
            - comment out `on_event` in our program since we are not interested in any topics, such as GUI commands
            - `DEFINE_string` or `bool` or `int` for each command line flag (ex `create_video_dataset.cpp`)
            - `string name = 1` is the output path of the directory the resource (result) is stored in
        - `<program_name>Status`
          - for our use case, this will just be the number of frames written
        - `<program_name>Result`
          - for our use case, a resource in the form of a jpg sequence
          - stored at `<program_name>Configuration.name`
          - output name set using `ArchiveManager.set_path`

  - Code base overview

    - The Farm-ng codebase is a distributed system, not a monolith
      - It is made up of *many* programs, written in various languages that all run concurrently to form the whole
    - Thus, interprocess communication is a big deal
      - Using UDP
      - [UDP vs TCP](http://www2.imm.dtu.dk/courses/02220/2016/W4/InterprocessCommunication.pdf)
      - When a process starts, it broadcasts its IP address and a list of topics it is interested in.
        - `EventBus.AddSubscriptions()`
      - Processes send and receive serialized Protobuf packets
        - `EventBus.send()`or `EventBus.receive()`
        - The browser can also receive these packets
          - Ideally, all data visualization and debugging happens in the browser instead of with `cv2.imshow()`
        - Protobuf handles schema changes over time (added fields)
    - ROS messages is a parallel type of serialization that was developed before Protobuf existed
    - `on_event` callback is called every time a packet is received, or with every `EventBus.receive()`
