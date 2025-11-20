<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

# ⚙️ osTicket Post-Install Configuration Guide

This guide walks through the required initial setup steps inside the osTicket Admin and Agent Control Panels to customize the workflow for staff and users.

---

# Configuration Steps: 
---
### 1. Initial Access & Panel Acknowledgment
* Log in to the **Agent/Analyst Login Page** (`http://localhost/osTicket/scp/login.php`) using the administrator credentials.
    * <img width="848" height="558" alt="Screenshot (25)" src="https://github.com/user-attachments/assets/1c19c220-041b-4b14-a682-4f6480a5e3ce" />


### 2. Configure Roles (Permissions Grouping)
* Navigate to **Admin Panel** -> **Agents** -> **Roles**.
* Click **Add New Role** (e.g., **Supreme Admin**) and define specific permissions for **Tickets**, **Tasks**, and the **Knowledgebase**.
    * *Focus on the Permissions tab.*
    * <img width="1220" height="835" alt="Screenshot (26)" src="https://github.com/user-attachments/assets/b5c52fed-754c-4382-9167-ade47a0f2c6e" />

### 3. Configure Departments (Ticket Visibility)
* Navigate to **Admin Panel** -> **Agents** -> **Departments**.
* Click **Add New Department** (e.g., **SysAdmins**) and configure its properties, including **Type (Public/Private)** and **Outgoing Email Settings**.
    * <img width="1187" height="878" alt="Screenshot (27)" src="https://github.com/user-attachments/assets/a999b26f-c44f-4fc7-ad91-f3c47b1d06fc" />

### 4. Configure Teams
* Navigate to **Admin Panel** -> **Agents** -> **Teams**.
* Click **Add New Team** (e.g., **Online Banking**) and fill in the **Team Information**.
    * <img width="1168" height="836" alt="Screenshot (28)" src="https://github.com/user-attachments/assets/e9e71b88-e17b-49b1-b4d8-794d15d37312" />

### 5. Configure Agents (Workers)
* Navigate to **Admin Panel** -> **Agents** -> **Add New**.
* **Account Tab:** Fill in the agent's details (Name, Email, Username, Password). Check **Administrator** as needed.
    * <img width="1188" height="879" alt="Screenshot (29)" src="https://github.com/user-attachments/assets/27b01174-f375-404f-9658-7e6c09ab17ad" />
* **Access Tab:** Set the **Primary Department** (e.g., SysAdmins) and assign the appropriate **Role**.
    * <img width="1195" height="662" alt="Screenshot (30)" src="https://github.com/user-attachments/assets/c0d2467d-b66c-4ecc-bc00-957af0afb521" />

### 6. Configure Users (Customers)
* Navigate to the **Agent Panel** -> **Users** tab.
* Click **Add New User** and fill in the customer's details (e.g., Karen, Ken).
    * <img width="1195" height="662" alt="Screenshot (30)" src="https://github.com/user-attachments/assets/e27b5c4f-3a15-44a8-8e1b-ab9e642d5658" />

### 7. Configure SLA (Service Level Agreements)
* Navigate to **Admin Panel** -> **Manage** -> **SLA**.
* Click **Add New SLA Plan** (e.g., **Sev-A**). Define the **Grace Period** (e.g., 1 hour) and **Schedule** (e.g., 24/7).
    * <img width="1172" height="811" alt="Screenshot (32)" src="https://github.com/user-attachments/assets/ee9b9b8f-8705-4df3-812d-a512dff3fc17" />

### 8. Configure Help Topics
* Navigate to **Admin Panel** -> **Manage** -> **Help Topics**.
* Click **Add New Help Topic** (e.g., **Password Reset**) to categorize incoming user requests.
    * <img width="1170" height="804" alt="Screenshot (33)" src="https://github.com/user-attachments/assets/68f3e388-9d9d-40f2-95a7-5e9f1f6a4bb9" />

---
**Your osTicket Help Desk is now fully installed and configured!**
