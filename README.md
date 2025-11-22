# 🚆 Real-Time Indian Railways Telegram Complaint Administration System

Automated **real-time classification of Indian Railways complaints** received via a Telegram Bot into **Emergency** and **Feedback** categories using **Apache Spark, Kafka, MySQL, and PHP**.  
The complete cluster is deployed on **AWS EC2**, with **AWS RDS** handling all database operations.

---

## 📌 Project Overview
This system processes real-time complaints sent by Telegram users regarding the Indian Railways.  
The complaints are:

1. **Received** through a Telegram Bot  
2. **Streamed** to Apache Kafka  
3. **Processed & Classified** in real time using Apache Spark  
4. **Stored** in MySQL (AWS RDS)  
5. **Displayed** on a PHP web dashboard for administrators  
6. **Responded** back to users automatically via Telegram  

---

## 🛠️ Technology Stack

### **Backend Processing**
- Apache Spark  
- Apache Kafka  
- Zookeeper  

### **Database**
- MySQL (AWS RDS)

### **Web Interface**
- PHP  
- HTML, CSS, Bootstrap  
- jQuery, JavaScript, AJAX  

### **Machine Learning**
- Python  
- scikit-learn  
- Spark MLlib  

### **Deployment**
- AWS EC2  
- AWS RDS  

### **Messaging**
- Telegram Bot API  

---

## 📁 Project Structure

RailSewa-FinalYearProject/
├── kafka_file/ # Kafka streaming scripts (Telegram Bot Producers)
├── railways/ # PHP web interface
├── parsing_raw_tweets/ # Pre-processing utilities
├── saved_model/ # Trained ML models
├── data/ # Training datasets
├── assets/ # Static web assets
├── live_processing.py # Real-time processing script
├── new_live_processing.py # Updated Spark streaming logic
├── train_model.py # ML model training script
├── sparksupport.py # Spark helper utilities
└── IR-Complaint-Feedback-Mgmt-System.ipynb # Development notebook

yaml
Copy code

---

## ⚙️ Pre-Requisites

### **System Requirements**
- Python 3.x  
- Apache Spark (3-node cluster recommended)  
- Apache Kafka + Zookeeper  
- MySQL (AWS RDS)  
- XAMPP server  
- Telegram Bot Token  

---

## ☁️ AWS Setup

1. Launch EC2 instances:  
   - Master  
   - Slave 1  
   - Slave 2  
   - XAMPP server  

2. Setup AWS RDS for MySQL  
3. Configure SSH communication  
4. Configure Spark cluster (≥ 3 nodes)

---

## 🤖 Telegram Bot Setup

1. Open Telegram → search **@BotFather**  
2. Send `/newbot`  
3. Complete setup  
4. Copy bot token  
5. Add to `.env`:

TELEGRAM_BOT_TOKEN=your_bot_token

yaml
Copy code

---

## 🔧 Installation & Setup

### **1. Database Setup (AWS RDS)**

```bash
mysql -h "DB-ENDPOINT" -P 3306 -u "username" -p
Create database & tables:

sql
Copy code
CREATE DATABASE twitter;
USE twitter;

CREATE TABLE tweets (
    id int AUTO_INCREMENT PRIMARY KEY,
    tweet varchar(280),
    username varchar(50),
    pnr bigint(10),
    prediction int(1),
    tweet_id bigint(10),
    latitude decimal(10,8),
    longitude decimal(11,8),
    time TIMESTAMP,
    response_status int(1),
    response varchar(280)
);

CREATE TABLE admin (
    id int AUTO_INCREMENT PRIMARY KEY,
    username varchar(50),
    password varchar(255),
    email varchar(100)
);
2. Start Zookeeper (master, slave1, slave2)
bash
Copy code
zkServer.sh start
3. Start Kafka Brokers
Master:

bash
Copy code
cd kafka
nohup bin/kafka-server-start.sh config/server.properties &
Slaves:

bash
Copy code
cd kafka
nohup bin/kafka-server-start.sh config/server.properties &
Create topic (once):

bash
Copy code
bin/kafka-topics.sh --create --zookeeper localhost:2181 \
--partitions 1 --topic twitterstream --replication-factor 1
4. Start Kafka Consumers
bash
Copy code
bin/kafka-console-consumer.sh --bootstrap-server localhost:2181 \
--topic twitterstream --from-beginning &
5. Start Streaming from Telegram
bash
Copy code
python kafka_file/stream_data.py &
6. Train ML Model
bash
Copy code
spark-submit train_model.py
7. Start Real-Time Processing
bash
Copy code
spark-submit --packages org.apache.spark:spark-streaming-kafka-0-8_2.11:2.1.0 \
new_live_processing.py
8. Install PHP Dependencies
bash
Copy code
composer install
9. Start Web Server
bash
Copy code
sudo /opt/lampp/lampp start
Access:

Dashboard: http://<server-ip>/railways/

phpMyAdmin: http://<server-ip>/phpmyadmin/

⚙️ Configuration
Telegram Token
Add to .env:

ini
Copy code
TELEGRAM_BOT_TOKEN=your_bot_token
Update DB Credentials
Files to edit:

new_live_processing.py

railways/config.php

🚀 Usage Flow
User sends complaint to Telegram Bot

Kafka receives complaint

Spark classifies: Emergency / Feedback

MySQL stores complaint

Admin dashboard displays complaint

Admin responds

Telegram Bot sends reply to user

⭐ Features
✔ Real-time complaint ingestion
✔ ML-based emergency classification
✔ Spark streaming analytics
✔ Web dashboard for admins
✔ Automated Telegram responses
✔ PNR extraction
✔ Optional GPS extraction
✔ Historical log tracking

📄 License
MIT License

🤝 Contributing
PRs and issues are welcome!

🙏 Acknowledgments
Apache Spark

Apache Kafka

Telegram Bot API

yaml
Copy code

---

If you want:

📌 badges → *build, license, contributors*  
📌 architecture diagram (PNG or Mermaid)  
📌 screenshots section  
📌 demo GIF  

Just tell me and I’ll add them!






