<p align="center">
  <img src="Linux%20Maintenance%20Automation%20Pipeline.png" alt="Linux System Maintenance Automation" width="100%">
</p>

# 🐧 Linux System Maintenance Automation

\<p align="center">   \<img src="system-maintenance-banner.png" alt="Linux System Maintenance Automation" width="100%"> \</p>

\<h3 align="center">🚀 Automating Linux Server Maintenance using Shell Scripting & Jenkins\</h3>

---

## 📌 Project Overview

This project demonstrates the automation of routine Linux system maintenance tasks using **Bash Shell Scripting** and **Jenkins Pipeline**.

The main objective is to simplify manual system administration tasks by automating disk usage monitoring, memory usage reporting, and old log file cleanup.

Jenkins is used to execute the maintenance script automatically on a scheduled basis and maintain execution logs.

## 🎯 Project Objectives

- 🖥️ Automate routine Linux system maintenance.
- 💾 Monitor disk space utilization.
- 🧠 Check memory usage.
- 🧹 Remove old log files to maintain system cleanliness.
- ⚙️ Automate script execution using Jenkins.
- 📋 Generate and archive execution logs.

## 🛠️ Technologies Used

| Technology        | Purpose                   |
| ----------------- | ------------------------- |
| 🐧 Linux          | Operating System          |
| 🐚 Bash Scripting | Maintenance automation    |
| 🔧 Jenkins        | CI/CD pipeline automation |
| 📂 Git            | Version control           |
| 🐙 GitHub         | Source code management    |

## ⚙️ Project Features

### 1. 💾 Disk Usage Monitoring

- Uses `df -h` to check disk space.
- Displays filesystem usage in a human-readable format.

### 2. 🧠 Memory Monitoring

- Uses `free -h` to display memory usage.
- Helps monitor available and used memory.

### 3. 🧹 Log File Cleanup

- Uses the Linux `find` command.
- Identifies `.log` files older than 7 days under `/var/log`.
- Removes matching files using `rm`.

### 4. 🚀 Jenkins Automation

- Automatically checks out source code.
- Executes the shell script.
- Runs daily using a Jenkins cron trigger.
- Captures execution output using `tee`.
- Archives the maintenance log as a Jenkins artifact.

## 🔄 Jenkins Pipeline Workflow

```text
        GitHub Repository
                |
                ▼
        Jenkins Pipeline
                |
                ▼
       Checkout Source Code
                |
                ▼
       System Maintenance
                |
       ┌────────┼─────────┐
       ▼        ▼         ▼
    Disk     Memory    Log File
   Usage     Usage     Cleanup
       |        |         |
       └────────┼─────────┘
                |
                ▼
       Generate Execution Log
                |
                ▼
       Archive Jenkins Artifact
                |
                ▼
          Pipeline Status
```

## 📁 Project Structure

```text
system-maintenance/
│
├── Jenkinsfile
│
├── system-maintenance.sh
│
└── README.md
```

## 💻 How to Run the Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/Chaitali1506/system-maintenance.git
```

**Step 2: Navigate to the project directory**

```bash
cd system-maintenance
```

**Step 3: Give executable permission**

```bash
chmod +x system-maintenance.sh
```

**Step 4: Execute the script**

```bash
./system-maintenance.sh
```

**Note:** The log cleanup operation uses `sudo`. Run it with appropriate permissions. Review the target directory and deletion criteria before executing on a production server.

## 🔧 Jenkins Configuration

1. Create a Pipeline job in Jenkins.
2. Configure the GitHub repository in SCM.
3. Select the `Jenkinsfile` from the repository.
4. Configure an agent with the required Linux utilities.
5. Run the pipeline using **Build Now**.
6. Check the console output.
7. Verify the archived `system-maintenance.log` artifact.

**⏰ Scheduled Execution:**

```groovy
triggers {
    cron('0 0 * * *')
}
```

This schedules the pipeline to run daily at midnight according to the Jenkins controller's timezone.

## 📊 Expected Output

```text
===== System Maintenance Started =====

===== Disk Usage =====
Filesystem      Size   Used   Avail   Use%

===== Memory Usage =====
              total   used   free

===== Cleaning old log files =====

===== Maintenance Completed =====
```

## 📚 What I Learned

- Practical Linux system administration.
- Writing and executing Bash scripts.
- Automating repetitive tasks.
- Creating Jenkins Declarative Pipelines.
- Scheduling automated jobs using cron.
- Capturing and archiving Jenkins build logs.
- Understanding real-world DevOps automation.

## 🔮 Future Enhancements

- 📧 Email notifications for pipeline status.
- 📊 Disk usage threshold alerts.
- 📈 Advanced system monitoring.
- 🛡️ Improved error handling and safe cleanup with dry-run support.

## 👩‍💻 Author

**Chaitali Kale**

Aspiring DevOps Engineer

🔗 **GitHub:** [Chaitali1506](https://github.com/Chaitali1506)

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback!

**#Linux #DevOps #ShellScripting #Jenkins #Automation #CI_CD #GitHub**
