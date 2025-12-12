# Class 01

Created by: Mahmudul Hasan 
Created time: December 10, 2025 2:58 PM
Category: Basics & Intro
Last edited by: Mahmudul Hasan 
Last updated time: December 10, 2025 3:51 PM

[Session 01_ Introduction to Splunk.pdf](Session_01__Introduction_to_Splunk.pdf)

## **What is Splunk?**

Splunk is a software used to **search, analyze, and visualize machine-generated data** (logs created by websites, apps, operating systems, devices, etc.).

---

### **Machine-generated data**

Any time you:

- open a website
- use an app
- log in to Windows/Mac/Linux
    
    logs get created automatically.
    
    These logs = **machine-generated data**.
    

---

## **Why Splunk is useful?**

- It can handle **huge data** (even terabytes).
- Used in areas like **research**, **stock market**, **IT monitoring**, **cybersecurity**, etc.
- Helps make **data-driven decisions** by checking past data and predicting trends.

---

### **Types of data Splunk reads**

- **Structured** → tables, CSV, Excel
- **Semi-structured** → JSON, logs
- **Unstructured** → images, videos, text files

---

## **What you can create in Splunk**

- Reports
- Dashboards
- Alerts
- Tags
    
    Useful for business analysis and monitoring.
    

---

### **Splunk Product Types**

1. **Splunk Enterprise**
    - Used when servers/data are stored **on-premise** (in-house server rooms).
    - Common in banks, law firms, stock markets (for security reasons).
2. **Splunk Cloud**
    - Runs on **AWS, Azure, GCP**.
    - No need to maintain your own servers.
    - Splunk team manages everything 24/7.
3. **Splunk Light**
    - A **lighter version** of Splunk Enterprise.
    - Limited features (like Facebook Lite).
    - Good for small setups.

---

## **Main Features of Splunk**

### **1. Data Ingestion**

Bringing data into Splunk—even if it is **huge (1TB/day)**.

### **2. Data Indexing**

Storing the data in Splunk so it can be searched later.

### **3. Searching**

Once data is indexed, you can search and analyze it.

### **4. Alerts (like “smoke alarms”)**

Splunk can notify you when something goes wrong.

Example:

`“If CPU usage ≥ 85%, send an alert email.”`

Alerts help monitor servers, applications, networks, etc.

### **5. Dashboards**

Visual representation of data → charts, graphs, summaries.

![image.png](image.png)