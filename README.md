
# NetGuard

NetGuard is an offline-first background automation engine that tracks mobile signal data and uses smart location bucketing to warn you before you enter a network dead zone.


## introduction

NetGuard is a lightweight, proactive connectivity guard designed to run entirely on-device within Android mobile sandboxes (via Termux). The system works by running an automated background collector that logs live GPS coordinates alongside real-time cellular signal strength metrics (RSRP/RSRQ) straight into a fast local SQLite database. To protect your phone from slowing down, an intelligent resource-aware RAM Guard actively checks system memory before letting processing happen. When cleared, the Map Generator takes high-precision coordinates and groups them into simple 111-metre grid zones to map exactly where connections drop. By calculating your live trajectory, NetGuard projects your path forward and fires a pre-emptive alert before you lose signal, keeping your data safe and workflows uninterrupted—completely offline and without needing a cloud connection.
## Architecture Diagram

![Architecture Diagram](documents/screenshorts/Architecture_Diagram.png)


## Developer Setup Guide
⚠️ Development Status: Currently, NetGuard runs inside a developer sandbox environment (Termux). Setting it up requires installing F-Droid, provisioning Termux, and running command-line scripts, which may prompt security warnings regarding third-party software installations.
We are actively developing a centralized, native Android application (.APK). This upcoming release will consolidate the background collector, database, and map visualization into a single, one-click installation file—completely eliminating the need for Termux or manual environment provisioning.
1. Download and install F-Droid on your Android device.
2. Search for and install Termux (and Termux:API) strictly from the F-Droid repository (do not use the obsolete Google Play Store version).
3. Open Termux and update the core package manager repositories 
```bash
  pkg update && pkg upgrade -y
```
4. NetGuard relies on standard Linux utilities, Python bindings, and Android system API hooks. Run the following command inside Termux to install them:
```bash
  pkg install python git -y
```
5. Clone this repository to your Termux local storage container, set up your working directories, and install the data processing libraries:
```bash
  # Clone the repository
git clone https://github.com/girishkr77/network-connectivity-prediction-engine.git
cd netguard-predictive-connectivity

# Install necessary Python dependencies
pip install -r requirements.txt
```
6. Now, pull up your sleeves and ignite the engine:
```bash
python collector.py
```

<h2>Features</h2>
<ul>
  <li><strong>Early Warning Alerts:</strong> Real-time alerts triggered by your phone's GPS accuracy when heading toward a mapped red zone.</li>
  <br>
  <li><strong>Live Deadzone Prediction Context:</strong> 
    <a href="https://youtu.be/S4PvDri5DJo" target="_blank">Watch Part 1: How the 45° Trajectory & 500m Validation Engine Works</a>
  </li>
  <br>
  <li><strong>Live Deadzone Prediction and Notify:</strong> 
    <a href="https://www.youtube.com/shorts/Nrnch6RZW8A" target="_blank">Watch Part 2: Live In-Car Testing & Real-Time Notification Demo</a>
  </li>
  <br>
</ul>


- Completely Offline and Optimized
- click here for detailed framework compute and battery consumption detailes:
<a href="http://web-traffic-balancer-1674747677.ap-southeast-2.elb.amazonaws.com:81/" target="_blank">detailes</a>

![Completely Offline Preview](documents/screenshorts/NetGuard_Performance_Report_session_cleaned.png)

- centralized zoned map with network score.
- click here for detailed framework compute and batter consumption detailes:
<a href="http://web-traffic-balancer-230177058.ap-south-1.elb.amazonaws.com:83/" target="_blank">detailes</a>

![Completely Offline Preview](documents/screenshorts/central_mapped_zones.png)

- Background boot-loader deman
![Completely Offline Preview](documents/screenshorts/bootloaderengine.png)

- Smart network preduction
- click here for detailed framework compute and batter consumption detailes:
<a href="http://web-traffic-balancer-230177058.ap-south-1.elb.amazonaws.com:81/" target="_blank">detailes</a>

![Completely Offline Preview](documents/screenshorts/cellular_connectivity_4tier_dashboard.png)


## Demo

- live dead zone preduction demo context
<a href="https://youtu.be/S4PvDri5DJo" target="_blank">live demo part 1</a>

- live dead zone preduction demo of notification
<a href="https://www.youtube.com/shorts/Nrnch6RZW8A" target="_blank">live demo part 2</a>

- walkthrough of the project
<a href="https://www.youtube.com/watch?v=vlDChY7oLng" target="_blank">click here</a>


## Technical_design
 
<a href="http://web-traffic-balancer-230177058.ap-south-1.elb.amazonaws.com:84/Technical_Design.pdf" target="_blank">Technical document</a>

- See Data/predicted_sample_data.csv for sample predicted data. The full database instance is too large to share.

## 📁 Project Directory Structure

```text
netguard-predictive-connectivity/
├── data/
│   └── sample data
├── README.md            # Project overview, features, and setup guide everything
├── documents/
│   ├── technical_doc.md    # Full Technical Design Document
│   └── screenshots/        # required detailed
|── demo                    #Live notification and POC demo 
└── src                     #included all required scripts
```
## ToDo List

- Centralised Android Application: Develop a unified Android mobile application to deliver seamless, consistent functionality across all users.
- Public Network Connectivity Map: Publish an interactive, publicly accessible map featuring predictive network zones and connectivity scores to assist travellers.
- Network Telemetry Deployment: Deploy 30 dedicated physical devices across the city to harvest real-time network telemetry and data.
- Optimised AI Orchestration: Implement a tailored Qwen model architecture to orchestrate and deliver reliable, compute-aware notifications across varying device hardware.
