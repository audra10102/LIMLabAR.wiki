# Valve Calibration Protocol 
#### 15/11/24

---

## Notes
- Rig 6 has short tubing - Check
- Remember to wipe excess reward from the valve after each protocol 

## Protocol 
### Reward Set Up
1. Prepare 6 falcon tubes with 3/4 Ensure milk 
2. Connect each tube to the 6 rigs via screw on cap 
3. Use the switch at the back of the feeder to run milk through to the tip of the valve. Wipe away any excess
4. Weigh an empty 50ml falcon tube with the cap and zero the scales
5. Mount the falcon tube at the opening of the feeder in the rig

### Rig Set Up
1. Access rigs remotely via AnyDesk
2. Open folders -> C Drive -> clamlab -> Bonsai -> Valve -> Valve Calibration (opens Bonsai)
3. Check which comp the valve is connected to in Valve Parameters -> rig.param.csv -> port valve (ie COM5)
4. Change the connection to corresponding COM on Bonsai 

### Parameters
1. Adjust how long the valve is open under 'Int' (ie valve 100 = 100 miliseconds)
2. Adjust how many pushes to run in each protocol under 'Take N' (ie Take N 10 = 10 pushes per round)

### Data Collection 
1. Create an Excel spreadsheet to record the volume of reward expelled at different time intervals, in the following format:

| Valve Interval (ms) | Weight of reward (g)|
|---------------------|---------------------|
| 100                 |                     |
| 100                 |                     |
| 200                 |                     |
| 200                 |                     |
| 300                 |                     |
| 300                 |                     |

2. Press F5 to run the protocol
3. At the end of the round, remove the falcon tube from the rig, and screw the lid on 
4. Weigh the falcon tube
5. Record the weight in the spreadsheet, at the corresponding time interval
6. Zero the weighing scales (you can leave the reward in the tube)
7. Repeat process, repeating the same valve interval twice before increasing to the next interval 

## Moving onto the next rig 
1. After calibrating the first rig, you can close the window in AnyDesk, and open the next rig by pressing the '+' button 

