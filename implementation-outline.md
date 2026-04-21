# Implementation Outline


## Frontend:
1. If we are providing functionality to enable this feature for selected persons or channels Or by default for All.then in frontend we have to provide a toggle button to enable/disable this feature.

for this go to user's profile which you want to select or channel which you want to select and there will be a toggle button to enable/disable this feature in the notification section.

2. If user is away for more than 10 minutes then show a notification to the user to check the missed messages. for the John and 4 others are waiting for your reply design a notification bar which will be shown on top of the chat window.

3. User also has option to notification preferences to change the time interval for the notification. 

## Backend:

1. design a database schema to store the notification preferences of the user with timestamp of messages.

- Count unique senders
- Count messages
- Highlight mentions separately

2. when user backs from away state send signal that user is back and gather all the messages which are not read by the user and show the notification bar to the user to check the missed messages.



## Integration work and verification

1. design a database schema to store the notification preferences of the user with timestamp of messages.

2. write test cases to verify the functionality of the feature.

3. After performing test cases create a test cases sheet and mention points needs to do manually.





 

