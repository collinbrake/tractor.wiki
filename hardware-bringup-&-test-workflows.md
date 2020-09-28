## git Concepts

- In the `farm-ng` organization the majority of our source code is stored in the `farm-ng/tractor` repository.
- There are multiple copies of the original `farm-ng/tractor` repository that are allowed to diverge from each other. There's a local copy on each robot, and there are copies on Github (e.g. `ethanrublee/tractor`, `mabitter/tractor`). These copies are called _clones_, or _forks_.
- A _branch_ is a name for a state of a repository copy. Each repository copy can have multiple branches.
- git is very good at _merging_ branches non-destructively. If git can't figure out how to merge safely, it will ask for your help resolving a _merge conflict_.
- Most git workflows boil down to:
  - creating new branches
  - switching between branches
  - merging branches from one copy of a repository to another

## git Workflows

### I. Get to a known state

1. Ensure you're in the right directory

   ```bash
   cd ~/tractor
   ```

2. Ensure you don't have any local changes

   The following command should display `nothing to commit, working tree clean`

   ```bash
   git status
   ```

   If it doesn't, either:

   - manually undo any changes you've made
   - see the next section about how to save your local changes to a branch
   - if you're feeling brave, read about the `git reset` command

3. Update your view of the remote repositories

   ```bash
   git fetch --all
   ```

4. List the remote repository branches available for checkout

   ```bash
   git branch -r
   ```

5. Check out one of the remote repository branches into a new local branch

   ```bash
   git checkout -b <local-branch-name> <remote-repository-name>/<remote-branch-name>

   # for example
   git checkout -b fix-velocity-control ethanrublee/fix-velocity-control
   ```

### II. Make a local change and save it so I can iterate on it

1. Get to a known state (see above)

2. Edit a file

   - Open `steering.py` in your text editor, change something, and save the file.

3. Checkout a new local branch to keep track of your changes

   ```bash
   git checkout -b `steering-experiments-09-15`
   ```

4. Review the files you've edited

   ```bash
   git status
   ```

5. Add the files you've edited to the "staging area"

   ```bash
   git add <filename or path>

   # for example
   git add python/*
   ```

6. Review the files in the staging area

   ```bash
   git status
   ```

7. Commit the contents of the staging area

   ```bash
   git commit -m <commit message>

   # for example
   git commit -m "Change default turn radius to 0.5m"
   ```

8. Your change is now safely managed in git, locally.

   To return to it at anytime:

   ```bash
   git checkout <local-branch-name>

   # for example
   git checkout steering-experiments-09-15
   ```

### III. Merge in changes from another branch into your local branch

1. Check out a local branch (see II.8 above)

2. Update your view of the remote repositories

   ```bash
   git fetch --all
   ```

3. List the remote repository branches available to merge

   ```
   git branch -r
   ```

4. Merge a remote repository branch into your local branch

   ```bash
   git merge <remote-repository-name>/<remote-branch-name>

   # for example, merge the latest changes from the farm-ng master branch
   git merge farm-ng/master

   # or, merge the changes from a PR
   git merge ethanrublee/configurable-turn-radius
   ```

5. Ensure all submodules are up to date

   ```bash
   git submodule update --init --recursive
   ```

### IV. Push my local changes to Github for backup and team collaboration

```bash
TODO
```

### V. Make git aware of an additional remote repository

```bash
git remote add <remote-nickname> <remote-url>

# for example
git remote add ethanrublee https://github.com/ethanrublee/tractor.git
```

## Build and install

```bash

cd ~/tractor
make
sudo reboot

```

## Log Collection
```bash
# Save and upload a log to the farm-ng/tractor-logs repository
cd tractor
./scripts/collect-logs.sh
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

## SW Updates without Git
```bash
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




