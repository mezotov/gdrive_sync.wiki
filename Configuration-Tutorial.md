## Set up
### Step 1: Set Up Google Cloud & Credentials
1. Go to the Google Cloud Console.
2. Create a new project (e.g., "Mac Folder Sync").
3. In the sidebar, go to APIs & Services > Library. Search for Google Drive API and enable it.
4. Go to APIs & Services > OAuth consent screen. Select External, fill out the app name, and add your own email as a Test User (crucial, otherwise you can't log in).
5. Go to APIs & Services > Credentials. Click Create Credentials > OAuth client ID.
6. Select Desktop App as the application type, name it, and click Create.
7. Download the JSON file of your credentials, rename it to credentials.json, and save it in the folder where you'll keep your script.

### Step 2: Install Required Libraries
```bash
pip install google-auth-oauthlib google-api-python-client
```
Alternatively you can use the `requirements.txt` file in the project.

> First Run Note: The very first time you run this script manually in your terminal (`python gdrive_sync.py`), a browser window will pop up asking you to log into your Google Account and grant permissions. After you do this once, it saves a token.json file, and future runs will be entirely silent and automatic.

## Automate it on macOS using `launchd`
To make this run at a set interval (e.g., every 30 minutes) silently in the background, we use macOS's native service management tool, `launchd`.

1. Create a file named `com.user.gdrivesync.plist` in your `~/Library/LaunchAgents/ directory`.
2. Paste the following configuration into it (make sure to replace the paths to your specific Python installation and script location):
   
   ```XML
   <?xml version="1.0" encoding="UTF-8"?>
   <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
   <plist version="1.0">
   <dict>
      <key>Label</key>
      <string>com.user.gdrivesync</string>
      
      <key>ProgramArguments</key>
      <array>
          <string>/usr/bin/python3</string> 
          <string>/Users/YOUR_USERNAME/path/to/gdrive_sync.py</string>
      </array>
      
      <key>StartInterval</key>
      <integer>1800</integer>
      
      <key>WorkingDirectory</key>
      <string>/Users/YOUR_USERNAME/path/to/script_folder</string>
      
      <key>RunAtLoad</key>
      <true/>
   </dict>
   </plist>
   ```
3. Load the agent in Terminal to start the schedule:
   ```bash
   launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.user.gdrivesync.plist
   ```
   _(If you ever want to stop it, just replace bootstrap with bootout in the command above)._

## Automate on Windows
Because Windows handles background tasks differently, we will wrap your Python script in a simple batch (`.bat`) file. This ensures that the environment initializes correctly and that Python can easily find your `credentials.json` and `token.json` files.

### Step 1: Create a Batch File (`.bat`)
Open Notepad, paste the code below, and save it as `run_sync.bat` in the exact same folder where your Python script is located.

```
@echo off
:: Change directory to where the script lives so it finds the token/credentials
cd /d "C:\Users\YOUR_USERNAME\Documents\SyncFolder"

:: Run the script using your Python installation
python gdrive_sync.py
```
> (Be sure to replace the path with the actual location of your sync folder).

### Step 2: Set up Windows Task Scheduler
1. Click the Windows Start menu, type Task Scheduler, and press Enter.
2. In the right-hand Actions panel, click Create Basic Task...
3. Name the Task: Give it a clear name (e.g., Google Drive Smart Sync) and click Next.
4.Trigger: Select Daily and click Next.
   (Don't worry, we will change this to an hourly/minute interval in a moment).
5. Daily Settings: Leave the start time as-is and click Next.
6. Action: Select Start a program and click Next.
7. Program/script: Click Browse... and select the run_sync.bat file you created in Step 1. Then click Next, and then click Finish.

### Step 3: Make it Run Every 30 Minutes (or Custom Interval)
1. By default, a basic task only runs once a day. To make it repeat throughout the day:
   In the center pane of Task Scheduler, find your new task (Google Drive Smart Sync).
2. Right-click it and select Properties.
3. Go to the Triggers tab, click on the "Daily" trigger, and click Edit...
4. Under Advanced settings, check the box for Repeat task every:.
5. Select or type 30 minutes (or whatever interval you prefer) from the dropdown, and set the duration to Indefinitely.
6. Click OK.

### Step 4: Hide the Popping Command Prompt Window (Optional)
If you leave the settings as they are, a black Command Prompt window will flash on your screen every 30 minutes when the script triggers. To make it run completely in the background:

1. Still in the task's Properties window, go to the General tab.
2. Under Security options, change the setting to Run whether user is logged on or not.
3. Click OK.

> Note: Windows will ask you to input your computer password to confirm this change. Once saved, the script will run silently in the background, exactly like a native Windows background service, and you can monitor its activity anytime by checking your `sync_log.txt` file.

## What the Log Output Will Look Like
Your `sync_log.txt` file will look clean and structured like this:
```plaintext
2026-06-04 11:00:00 - INFO - --- Sync Started ---
2026-06-04 11:00:01 - INFO - Skipped: 'Notes.docx' already exists on Google Drive.
2026-06-04 11:00:01 - INFO - Attempting to upload: 'Q3_Budget.xlsx'
2026-06-04 11:00:03 - INFO - Successfully synced: 'Q3_Budget.xlsx' (ID: 1A2b3C4d...)
2026-06-04 11:00:03 - ERROR - Google Drive API Error uploading 'HugeVideo.mp4': User rate limit exceeded.
2026-06-04 11:00:03 - INFO - --- Sync Finished. Synced: 1, Failed: 1 ---
```
