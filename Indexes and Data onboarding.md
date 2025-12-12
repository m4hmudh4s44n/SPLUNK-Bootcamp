# Class 02

Created by: Mahmudul Hasan 
Created time: December 11, 2025 12:44 PM
Category: Indexing
Last edited by: Mahmudul Hasan 
Last updated time: December 11, 2025 11:06 PM

# Indexes & Data Onboarding

## **1. Splunk Data**

Splunk can take data from many sources:

- Files & folders
- Network events
- APIs
- CSV, JSON, XML, and even custom formats

---

## **2. What are Indexes?**

Indexes = **Storage place** where Splunk keeps processed data.

When Splunk indexes raw data:

- It **converts raw logs → searchable events**
- Stores them as flat files on the indexer

### **Types of Indexes**

1. **Event Indexes**
    - Default type
    - Can store any kind of log data
2. **Metrics Indexes**
    - Stores only **numerical data (metrics)**
    - Includes:
        - metric value
        - metric type
        - dimensions (labels)

### **Raw Data vs Events (Simple Difference)**

- **Raw Data** → Unprocessed original log lines
- **Events** → Cleaned, structured, searchable data after Splunk processes it

---

## **3. Adding Data into Splunk**

1. Go to **Add Data**
2. Click **Select File** → Upload any file
3. Choose **Sourcetype**
4. Fix any errors shown
5. Click **Next**
6. Select the **index** where the data should be stored
7. Click **Review**
8. Click **Submit**

---

## **4. Removing Data**

- Use the command:
    
    ```
    | delete
    ```
    
- ⚠️ **Dangerous command — permanently deletes data. [ DO NOT use without guidance. ]**