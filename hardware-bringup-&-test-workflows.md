Agenda: 

The Origin remote 'master' branch is the golden standard.  Theoretically this should work always.  This is the process we hope to help keep it that way, by testing any new code on the hardware before we merge pull requests. 

1. checkout the new branch from the author's fork 
2. reboot the hardware
3. run the physical testing sequence 


To update your repo to reflect Origin / Master
```
$ cd ./tractor
$ git checkout origin/master 
```


Updating local code to someone's branch. 
Start by ssh'ing into the tractor 
``` 
$ cd ~/tractor 
```

We can check the status of what branch we are on with
``` 
$ git status 
```

Add user as remote (using owner Ethan Rublee as example here)
``` 
$ git remote add ethanrublee https://github.com/ethanrublee/tractor.git
$ git fetch --all  (this is going to fetch code for all remote) 
```

Fetch target branch in question (likely on the pull request)
If you want to see what branches are available to checkout
``` 
$ git branch -v -a
```

To checkout a branch (pulling the code to your local machine for testing)
These steps will change based on the pull request... work with author to insure code is replicated / built properly.
```
$ git checkout tractor-config-proto-68
$ ~/tractor$ make protos
$ cd jetson
$ sudo ./install.sh
$ sudo reboot 
```


** Proposed Typical HW Test Sequence **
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

**Edge Case Testing **
******(for now we will press the stop button before clearing any estop!!)******
- Put it in forward and estop the robot.  Clear the estop and insure the robot does not continue on its prior path. 
- Bring it up to speed and estop the robot.  Insures that the dynamic braking resistors are working.  
- Insure the mechanical handbrake works on both wheels 
- 









