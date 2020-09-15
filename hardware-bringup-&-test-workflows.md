## SW Update
```
# Preconditions:
#   - Ensure the tractor is on a wifi network with internet access
#   - Ensure there are no local changes
#.  - Ensure you are in the root-level `tractor` directory
# Examples: 
#  ./scripts/switch.sh 999
#  ./scripts/switch.sh master
./scripts/switch.sh <PR# or master>

# Update system dependencies, update startup scripts, build the latest code
make

# Make any necessary configuration changes
# Examples:
#   ./env.sh python -m farm_ng.wifi ap

# Restart the tractor
sudo reboot
```

## HW Test Sequence
- sudo reboot, or hard reboot
- clear the estop 
- pair the PS4 controller 
Before pressing the deadman or L2 button... 
- move the right joystick left and right full extent
- move left joystick up and down full extent 
- press the deadman and test the forward reverse on joystick 
- press the deadman and test the right and left joystick  
- test the cruise control on the keypad - forward and reverse, nudge left and right
- test the stop button in the middle after setting the cruise control into forward. 
- test the stop button in the middle after setting the cruise control in reverse.
- actuate the indexing by pressing the square button from a dead stop
- then press the x button to start the index recording sequence 
- set direction with the cursor keys, 
- then press the triangle for however many seconds to go at speed
- then press the diamond for how many seconds to stop
- adjust speed while operating 
- adjust time of go length while operating 
- adjust time of stop length while operating
- hit stop button and confirm the robot stops
- hit X button to reactivate the increment.  
- stop increment with stop button. 

## Edge Case Testing
******(for now we will press the stop button before clearing any estop!!)******
- Put it in forward and estop the robot.  Clear the estop and insure the robot does not continue on its prior path. 
- Bring it up to speed and estop the robot.  Insures that the dynamic braking resistors are working.  
- Ensure the mechanical handbrake works on both wheels

## Log Collection
```
# Save and upload a log to the farm-ng/tractor-logs repository
cd tractor
./scripts/collect-logs.sh
```






