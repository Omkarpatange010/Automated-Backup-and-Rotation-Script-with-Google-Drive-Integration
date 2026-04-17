# Automated-Backup-and-Rotation-Script-with-Google-Drive-Integration

## Overview of the Project

This project is a fully automated backup management system built using a shell script. It compresses a specified project directory into a timestamped archive, stores it locally in a structured format, uploads it to Google Drive using CLI tools, and applies a rotational backup strategy (daily, weekly, monthly).

Additionally, the system logs all activities and sends a webhook notification upon successful backup.

## Instructions to Run the Script

1. Give execute permission

       chmod +x backup_script.sh

2. Run the script

       ./backup_script.sh

![Architecture](images/Screenshot%20(316).png)

3. Run without notification

       ./backup_script.sh 

## How to Install and Configure rclone (Google Drive)

Install rclone (on EC2/Linux)

    curl https://rclone.org/install.sh | sudo bash

Configure Google Drive

    rclone config

Follow steps:

New remote → name: gdrive

Storage → drive

Scope → Full access

Choose No for auto browser (EC2)

Use rclone authorize on local system

Paste token back into EC2

Test configuration

rclone ls gdrive:

![Architecture](images/Screenshot%20(318).png)

## How to Configure Retention Settings

Edit config.env:

DAILY_KEEP=7

WEEKLY_KEEP=4

MONTHLY_KEEP=3

Description:

Daily backups → keep last 7 days

Weekly backups → keep last 4 weeks

Monthly backups → keep last 3 months

## Example Usage and Expected Output

Run script

    ./backup_script.sh
    Sample Output (backup.log)
    Starting backup...
    Backup created: MyProject_20260409_075333.zip
    Upload successful
    Rotation completed
    Backup process completed

## Sample cURL Webhook with Payload

curl -X POST -H "Content-Type: application/json" \
-d '{"project":"MyProject","date":"20260409","status":"BackupSuccessful"}' \
https://webhook.site/your-unique-url

## Security Considerations

* Protect rclone.conf (contains access tokens)
* Avoid sharing webhook URLs publicly
* Carefully validate deletion logic in rotation
* Restrict access to backup directory (~/backups)
* Regularly rotate credentials and tokens
* Monitor logs (backup.log) for suspicious activity
* Automation (Cron Job)
crontab -e

Add:

0 2 * * * /home/ec2-user/backup-project/backup_script.sh

![Architecture](images/Screenshot%20(319).png)

## Conclusion

This project demonstrates real-world DevOps practices including:

* Automation using shell scripting
* Cloud storage integration
* Backup and disaster recovery strategy
* Scheduling using cron
* Monitoring via logs and webhooks
