# F1TENTH Reactive Controller Competition

## 1. Author Information

| Information | Details |
|---|---|
| Full Name | Truong Pham Gia Bao |
| University | Tongmyong University |
| Country | South Korea |

---

## 2. Main Features

- **Reactive Controller:** Follow-the-Gap algorithm for autonomous driving.
- **LiDAR Obstacle Avoidance:** Detecting obstacles and selecting safe driving directions.
- **Static Obstacle Challenge:** Navigating around five static obstacles.
- **Dynamic Obstacle Challenge:** Multi-vehicle racing and overtaking.
- **Multi-Vehicle Simulation:** One Ego vehicle and three opponent vehicles.
- **Lap Counter:** Automatically monitoring completed laps.
- **Lap Time Monitoring:** Recording lap-time information.
- **Race Monitor:** Displaying real-time race information and vehicle status.

---

## 3. Project Structure

```text
F1Tenth-Repository/
│
├── src/
│   ├── controllers/
│   │   └── controllers/
│   │       ├── follow_the_gap.py
│   │       ├── race_monitor.py
│   │       └── ...
│   │
│   └── f1tenth_gym_ros/
│       ├── maps/
│       ├── launch/
│       └── config/
│
├── img/
│   ├── race_monitor.png
│   ├── lap_counts_output.png
│   ├── lap_times_output.png
│   └── race_monitor_summary.png
│
├── runsim
└── README.md
```

---

## 4. How to Run the Project

### Step 1: Open the project directory

```bash
cd ~/F1Tenth-Repository
```

### Step 2: Start the simulation

```bash
./runsim
```

### Step 3: Monitor the simulation

Open RViz to observe:
- Ego vehicle movement.
- LiDAR scan data.
- Map and obstacles.
- Opponent vehicles.

### Step 4: Observe autonomous driving

The Ego vehicle uses the Follow-the-Gap algorithm to detect obstacles and select a safe driving direction.

### Step 5: Monitor race information

The Race Monitor tracks:
- Completed laps.
- Lap counts.
- Lap times.
- Race status.

### Step 6: Stop the simulation

Press `Ctrl + C` in the terminal running the simulation.

---

## 5. Demo Videos

### Main Project Demonstration

This video demonstrates the autonomous racing simulation, including obstacle avoidance and multi-vehicle racing.

[![Main Project Demonstration](https://img.youtube.com/vi/Zsa4oP5Zw2A/0.jpg)](https://www.youtube.com/watch?v=Zsa4oP5Zw2A)

**YouTube:** https://www.youtube.com/watch?v=Zsa4oP5Zw2A

### Race Monitoring Update

This video demonstrates the additional lap counter and lap-time monitoring features.

[![Race Monitoring Update](https://img.youtube.com/vi/cHzKhxgB9Jk/0.jpg)](https://www.youtube.com/watch?v=cHzKhxgB9Jk)

**YouTube:** https://www.youtube.com/watch?v=cHzKhxgB9Jk

---

## 6. Race Monitoring Results

### 1. Race Monitor

The Race Monitor provides an overview of the racing simulation and displays race-related information.

![Race Monitor](img/race_monitor.png)

### 3. Lap Counter Output

The Lap Counter records the number of completed laps for each vehicle.

![Lap Counter Output](img/lap_counts_output.png)

### 4. Lap Time Output

The Lap Time Monitor records and displays the time taken to complete each lap.

![Lap Time Output](img/lap_times_output.png)

### 5. Race Monitor Summary

The Race Monitor Summary provides an overview of the collected lap counts and lap-time information.

![Race Monitor Summary](img/race_monitor_summary.png)

---

## 7. Conclusion

This project implements an autonomous racing system using ROS 2 and the F1TENTH Gym simulator.

The system combines the Follow-the-Gap algorithm, LiDAR-based obstacle avoidance, multi-vehicle simulation, lap counting, and lap-time monitoring.

The project demonstrates autonomous navigation, obstacle avoidance, and race performance monitoring in a simulated racing environment.

---

**Author:** Truong Pham Gia Bao  
**University:** Tongmyong University  
**Country:** South Korea
