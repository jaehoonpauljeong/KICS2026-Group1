# KICS2026-Group1
This is the project for Group1 in Data Modeling Class.


# SDN QoS Control System  
Ubuntu 20.04 LTS,
Python 3.8,
Ryu Controller (v4.34) + Mininet (2.3.0) + YANG Model + Flask Decision Engine  

This document provides full installation steps and a complete test manual for running an SDN-based QoS control system.  
The system prioritizes video traffic by throttling file download traffic based on real-time monitoring, YANG-modeled policies, and Ryu OpenFlow control.

---

## 1. Install Required Python Libraries

```bash
pip install ryu pyang flask
```

---

## 2. Install Mininet

```bash
cd ~
git clone https://github.com/mininet/mininet.git
cd mininet
sudo PYTHON=python3 util/install.sh -a
```

### Verify Mininet Installation

```bash
python3 -c "import mininet; print(mininet.__file__)"
```

### Run Basic Mininet Test

```bash
sudo mn
mininet> pingall
mininet> exit
```

---

## 3. Test Manual  
**Four terminal windows are required.**  
Each command must be executed in a separate terminal.

---

## 3.1 Download the Project

```bash
cd ~
git clone https://github.com/jaehoonpauljeong/KICS2026-Group1.git
```

---

## 3.2 Run the Ryu QoS Controller

```bash
cd KICS2026-Group1
ryu-manager qos_ryu_app.py
```

### Expected Successful Output

```
loading app qos_ryu_app.py
loading app ryu.controller.ofp_handler
creating context wsgi
instantiating app qos_ryu_app.py of QoSController
module = module qos-policy
...
```

---

## 3.3 Run the Mininet Topology

```bash
cd KICS2026-Group1
sudo python3 mininet_topo.py
```

---

## 3.4 xterm for Traffic

```bash
mininet> xterm vSrv dSrv
```

---

## 3.5 Video Traffic

```bash
python3 traffic_video_abr.py #Must be entered in “Node: vSrv”.
```

---

## 3.6 File Download Traffic

```bash
python3 traffic_file.py #Must be entered in “Node: dSrv” window.
```

---

## 3.7 Decision Engine

```bash
python3 decision_engine_push_to_ryu.py
```

---

## 3.8 Network Monitoring

```bash
python3 current_network.py
```

---

## 3.9 In the “Node: vSrv” xterm, enter a playback duration of 100 and start it.

---

## 3.10 In the “Node: vSrv” xterm, select menu option 1 and enter 30 seconds.

---
