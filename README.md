
# MySQL Replication Setup on AWS EC2

This guide explains how to set up **MySQL asynchronous replication** across **3 Ubuntu-based AWS EC2 instances** — 1 primary (master) and 2 replicas (slaves).

---

## **Steps**

### **1. Launch EC2 Instances**
- Create **3 Ubuntu EC2 instances** (t2.micro is fine for testing).
- Assign them to the **same VPC** for internal communication.
- **Label them:**
  - `EC2-1` → Primary (Master)
  - `EC2-2` → Replica 1
  - `EC2-3` → Replica 2

---

### **2. Configure Security Groups**
- Edit the security group of all 3 instances:
  - **Port:** `3306` (MySQL default)
  - **Source:**  
    - **VPC CIDR** (e.g., `10.0.0.0/16`) for internal node-to-node communication.
    - **Optional:** Your **public IP** if you want to connect from your machine.
- Save changes and ensure all instances can reach each other over port `3306`.

---

### **3. Install MySQL on All Instances**
SSH into each instance:
```bash
ssh -i key.pem ubuntu@<EC2-public-ip>
```

Install MySQL:
```bash
sudo apt update
sudo apt install mysql-server -y
```

Enable & start MySQL:
```bash
sudo systemctl enable mysql
sudo systemctl start mysql
```

---

### **4. Configure the Primary (Master)**
On **EC2-1 (Primary)**:
```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Update:
```ini
bind-address = 0.0.0.0
server-id = 1
log_bin = /var/log/mysql/mysql-bin.log
binlog_do_db = dummy   # Optional: Replicate only this database
```

Restart MySQL:
```bash
sudo systemctl restart mysql
```

---

### **5. Create a Replication User**
Login to MySQL:
```bash
sudo mysql
```

Create a replication user:
```sql
CREATE USER 'repl'@'%' IDENTIFIED WITH mysql_native_password BY 'StrongPassword123!';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
FLUSH PRIVILEGES;
```

---

### **6. Get Master Status**
Still on the **primary**:
```sql
FLUSH TABLES WITH READ LOCK;
SHOW MASTER STATUS;
```

Note down:
- **File** → e.g., `mysql-bin.000001`
- **Position** → e.g., `154`

*(Keep this session open to maintain the lock until replicas are configured.)*

---

### **7. Configure Each Replica**
On **EC2-2 & EC2-3 (Replicas)**:
```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Update:
```ini
bind-address = 0.0.0.0
server-id = 2   # Use 3 for the other replica
relay-log = /var/log/mysql/mysql-relay-bin.log
```

Restart MySQL:
```bash
sudo systemctl restart mysql
```

---

### **8. Point Replicas to the Primary**
Login to MySQL on each **replica**:
```bash
sudo mysql
```

Run:
```sql
STOP SLAVE;
CHANGE MASTER TO
  MASTER_HOST='<PRIMARY-PRIVATE-IP>',
  MASTER_USER='repl',
  MASTER_PASSWORD='StrongPassword123!',
  MASTER_LOG_FILE='mysql-bin.000001',
  MASTER_LOG_POS=154;
START SLAVE;
```

---

### **9. Verify Replication**
On each **replica**:
```sql
SHOW SLAVE STATUS\G
```
Look for:
```
Slave_IO_Running: Yes
Slave_SQL_Running: Yes
```

On the primary:
```sql
UNLOCK TABLES;
```

---

### **10. Test Replication**
On the **primary**:
```sql
CREATE DATABASE dummy;
USE dummy;
CREATE TABLE test (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50));
INSERT INTO test (name) VALUES ('Hello MySQL Replica!');
```

On each **replica**:
```sql
USE dummy;
SELECT * FROM test;
```
You should see the same row replicated.

---

## **Verification**
- `SHOW SLAVE STATUS\G` → Confirms replication state.
- `Slave_IO_Running: Yes` and `Slave_SQL_Running: Yes` → Replication is active.

---

## **Optional Hardening**
- Change the default root authentication:
```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'NewStrongPassword!';
FLUSH PRIVILEGES;
```
- Use **private IPs** for replication traffic.
- Restrict replication user access to specific hosts instead of `%`.

---

This setup provides a **basic asynchronous MySQL replication** across 3 AWS EC2 instances for high availability and redundancy.
