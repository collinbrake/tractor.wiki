### Notes About Farm-ng Tractor Code

- The root level Makefile is a script to invoke cmake among other things
  - `cd build/ && make -j <cores>` to build C++ code
  - don't run `make cpp` unless cmake config has changed or other reason
- Testing
  - `build/modules/core/cpp/farm_ng/log_playback --help`
  - `.setup.bash && python -m farm_ng.core.ipc`
    - in another shell tab run `build/modules/core/cpp/farm_ng/ipc_logger`
      - every process advertises itself and will be seen on the ipc log
  - Web portal
    - `PORT=8080 build/go/farm_ng_webservices`
    - go to localhost:8080 in a browser
      - if the ipc_logger is running, it should show up in the processes block on the right
    - Could write a python script and display data here
