@echo off
setlocal enabledelayedexpansion

:: Set the directory to save files
set "directory=%USERPROFILE%\Desktop"

:: Ensure the directory exists
if not exist "%directory%" mkdir "%directory%"

:: Define the list of filenames (you can customize this list)
set "filenames=index.html register.html styles.css scripts.js login.php register_user.php add_to_domain.php log_action.php send_notification.php approve_user.php pending_requests.php user_requests.sql users.sql domain_logs.sql admin_logs.sql notification_logs.sql fetch_tables.php fetch_table_structure.php add_field_to_table.php update_table_structure.php database_dashboard.php edit_table.php"

:: Loop through each filename and create the file
for %%F in (%filenames%) do (
    type nul > "%directory%\%%F"
    echo Created file: %%F
)

:: Notify user
echo All files created successfully in "%directory%".
pause
