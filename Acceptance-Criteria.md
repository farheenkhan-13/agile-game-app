# Acceptance Criteria (Given – When – Then)

### US-01: Select Car from Garage
- **Given** the player is on the Garage screen.
- **When** the player browses available cars and clicks **Select Car**.
- **Then** the chosen car model and its speed/handling stats are loaded for the race.

### US-02: Car Driving Controls
- **Given** a race has started on the track.
- **When** the player presses accelerate, brake, or steer inputs.
- **Then** the car accelerates, decelerates, or turns smoothly without leaving track boundaries.

### US-03: Live Race HUD (Speedometer & Timer)
- **Given** the player is actively driving on the circuit.
- **When** the vehicle speed changes or a second elapses.
- **Then** the HUD updates the speed in km/h, current gear, and lap timer in real time.

### US-04: Drift & Nitro Boost
- **Given** the player's nitro meter is at 100% from drifting around corners.
- **When** the player presses the **Nitro** button.
- **Then** the car's top speed increases by 20% for 3 seconds and the nitro meter resets to zero.

### US-05: Lap Time Recording
- **Given** the player has passed all mandatory track checkpoints.
- **When** the car crosses the finish line.
- **Then** the exact lap time (in `mm:ss.ms` format) is saved and compared against the personal best.

### US-06: Garage Vehicle Upgrades
- **Given** the player has sufficient in-game race credits.
- **When** the player purchases a Tier-2 Tire or Engine upgrade.
- **Then** the credits are deducted and the car's acceleration or grip bar increases immediately.

### US-07: Global Track Leaderboard
- **Given** multiple racers have completed valid laps on a track.
- **When** the player opens the Leaderboard tab.
- **Then** racers are ranked from fastest lap time to slowest lap time.

### US-08: Weekly Weather Challenge (Admin)
- **Given** the track admin is logged into the Admin Panel.
- **When** the admin selects "Night Rain – Mumbai Coastal Circuit" and clicks **Publish**.
- **Then** the challenge event appears live on all players' home screens.
