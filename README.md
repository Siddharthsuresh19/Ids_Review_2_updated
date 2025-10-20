🔐 Intrusion Detection and Response System (IDS)
📖 Overview

This project is a simple Intrusion Detection and Response System designed to monitor login attempts, detect suspicious activities, and automatically block malicious IP addresses.
It uses Machine Learning (LSTM model) for anomaly detection and provides a Streamlit-based dashboard to visualize and manage events in real time.

⚙️ Features

📊 Real-time monitoring of login attempts from server/logs/login_attempts.csv

🤖 LSTM-based detection model to identify suspicious patterns

🚫 Automatic blocking of malicious IPs (stored in defender/blocked_ips.txt)

🧾 Audit logging of system responses (defender/audit_logs/)

🖥️ Interactive dashboard built using Streamlit

Ids_Review_2_updated/
│
├── server/
│   └── logs/
│       └── login_attempts.csv        # Stores login attempts
│
├── defender/
│   ├── model/
│   │   └── lstm_model.h5             # Trained LSTM model
│   ├── blocked_ips.txt               # List of blocked IPs
│   └── audit_logs/                   # System audit records
│
├── ids_monitor.py                    # Main monitoring script



Tech Stack

Python

TensorFlow / Keras

Pandas & NumPy

Streamlit

Joblib

Future Enhancements

Hardware based detection can be made using any microcontroller
Add email or SMS alerts for detected intrusions
Integrate with a firewall API for live blocking
├── dashboard.py                      # Streamlit web dashboard
└── README.md                         # Project documentation
