Project: Automated Project Bootstrapping & Process Management
This project is meant to build a shell script (setup_project.sh) that automates the creation of the workspace,
configures settings via the command line, and handles system signals gracefully for a Student Attendance Tracker.

Script carries out 4 main functions when it runs

1) Creation of the attendance_tracker_{input} directory which contains the Helpers directory, reports directory and attendance_checker.py file.
- The {input} is whatever the user types when asked to enter the username.
- The Helpers directoryy which is found in the attendance_tracker_{input} directory contains the  assets.csv, config.json files
- The reports directory found in the attendance_tracker_{input} directory contains reports.log

2) Dynamic Configuration:  prompts you to update the Warning (default 75%)
and Failure (default 50%) thresholds, then performs an in-place edit of
the nested thresholds object in config.json using sed.

3) Process Management (Trap): catches SIGINT (Ctrl+C) / SIGTERM,
archives the incomplete project, then removes the directory.

4) Environment Validation: runs python3 --version and verifies the full
directory structure is intact.

How to run setup_project.sh 
- Copy the https link of the  deploy_agent_dboyo-lgtm  repository on my github website
- On the home directory of your local terminal type git clone and paste the copied link from step 1
- Navigate to the deploy_agent_dboyo-lgtm directory using the cd command 
- use chmod +x setup_project.sh which gives permission to all to run the script
- Then use the ./setup_project.sh or bash setup_project to run the script
- First the attendance_tracker_{input} directory is created and a message is displayed for you to type your username which is the input
- Navigate to the attendance_tracker_{input} using cd attendance_tracker_{input}
- Use the ls command if you are interested in seeing all the newly created directories and files
- You will be asked to input the warning value which is 75 and the failure value which is 45 

How to trigger the archive feature
While the script is running (at any prompt or mid-execution), press Ctrl+C.
The trap will:
1) Bundle the current state into attendance_tracker_{input}_archive.tar.gz
2) Delete the incomplete attendance_tracker_{input}/ directory

Now your script has successfully been run and you are good to go.  

Video link: https://drive.google.com/file/d/1L7S736fUU1AcQtzNW3WTf_MrcfwK5ez_/view?usp=drive_link
