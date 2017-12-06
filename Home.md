# Bar Code Time tracking terminal

* Used to track time spent on different tasks on different projects.
* Projects consist of multiple jobs.
* The app tracks time it takes to complete a job and then adds the time to the total hours spent on the whole project.
* App functions partly with the use of BAR codes.

## Purpose

* The app allows the production manager in a shop floor to calculate used hours and calculate project costs according to these results.
* App should be easy to use and should not disturb the shop floor workflow too much.
* Using an app eliminates the use of paper and by hand calculation of results.
* Target users are workers in a typical industrial process workers and management.

## Usage example:

1. Employee scans his/her ID badge using the supplied Bar Code scanner
2. Employee selects a job he/she wants to start from a list of jobs using a touchscreen interface.
3. He/she taps on the ‘Start Job’ –button. A timer starts tracking the time used on the jobs in the background.
4. Employee starts working on the job.
5. When the job is finished the employee returns to the terminal and taps on the ‘End Job’ –button, or alternatively    pauses the Job with ‘Pause Job’ –button.
6. The app totals the amount of time it took to finish the job and adds it to project’s total hours.


## Program Structure

### Login Screen:
![](https://github.com/Junni01/BCTerminal/blob/master/img/Login.PNG?raw=true)
This is were the programs starts. User can log in with his badge number either by writing it to the textbox or using bar code scanner. The scanner automatically presses enter so the user does not have to click or tap the login button which is provided for manual use. Only badge numbers that are found in the connected database are valid login credentials and an incorrect badge id results in an error message. The login screen also contains a configuration button that can be used to change the database server and login information. For now this feature is disabled and the variables are declared final since the program should run with the default values. If the user logs in with the number '000' the admin view opens.

### Worker view:
![](https://github.com/Junni01/BCTerminal/blob/master/img/WorkerView.PNG?raw=true)
The workers view fetches the available jobs from the database and displays them on the table. Only jobs with the Boolean variable finished set to '0' are displayed since the user does not need to see inactive jobs. The user can select from the available jobs and use to buttons to either start, pause, resume or end jobs. Starting a job records the starting time onto the database. Pause job records the time when the pause starts and sets the Boolean paused to '1'. Resuming a job checks the current time and deducts it from the pause time and adds the amount into the Onholdtime variable so they can be deducted from the total hours spend on the job at the job end. End job records the end time and sets the ended Boolean to '1' and the start time and end time are compared and the total times are recorded to the TotalHours variable (OnholdTime is deducted from the total amount).

### Admin view:
![](https://github.com/Junni01/BCTerminal/blob/master/img/AdminView.PNG?raw=true)
Using the admin view the user can check how much time has been spent on different projects and hours. This part is for the projects managers, the projects consist of the jobs that the workers complete. The total amount of time spent on a project is displayed on the table. User can add, delete or end projects as he wishes. At the moment only the jobs function, so when a worker ends a job the total hours are counted to the total hours and on hold hours are deducted from it. Also the admin can't add or delete jobs yet since I need to rework the table structure to be able to link the jobs to projects more easily. 







 



