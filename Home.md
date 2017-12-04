Bar Code Terminal:




Login Screen:

This is were the programs starts. User can log in with his badge number either by writing it to the textbox or using bar code scanner. The scanner automatically presses enter so the user does not have to click or tap the login button which is provided for manual use. Only badge numbers that are found in the connected database are valid login credentials and an incorrect badge id results in an error message. The login screen also contains a configuration button that can be used to change the database server and login information. For now this feature is disabled and the variables are declared final since the program should run with the default values. If the user logs in with the number '000' the admin view opens.

Worker view:

The workers view fetches the available jobs from the database and displays them on the table. Only jobs with the Boolean variable finished set to '0' are displayed since the user does not need to see inactive jobs. The user can select from the available jobs and use to buttons to either start, pause, resume or end jobs. Starting a job records the starting time onto the database. Pause job records the time when the pause starts and sets the Boolean paused to '1'. Resuming a job checks the current time and deducts it from the pause time and adds the amount into the Onholdtime variable so they can be deducted from the total hours spend on the job at the job end. End job records the end time and sets the ended Boolean to '1' and the start time and end time are compared and the total times are recorded to the TotalHours variable (OnholdTime is deducted from the total amount).    







 



