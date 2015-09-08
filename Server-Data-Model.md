### UML diagram
<a href="https://dl.dropboxusercontent.com/u/79973663/vCom/Wiki%20Images/Server%20Model.png">
![Server Data Model](https://dl.dropboxusercontent.com/u/79973663/vCom/Wiki%20Images/Server%20Model.png)
</a>

### Notes
* The attribute currentInboxSize in the User class is a derived attribute that contains the size (in bytes) of not read messages that are stored for the user
* Settings class:
  * maxFileSize restricts the maximum size files can have that are transmitted between users
  * maxKnownUserCount specifies how many users can be stored in the database
  * maxOnlineUserCount specifies how many users can be online simultaneously
  * messageLifeTime specifies how long messages are stored
  * scheduledUpdate type specifies the type of update to perform when an UpdateAction is scheduled

### Original file
The original file containing the model can be found here: https://dl.dropboxusercontent.com/u/79973663/vCom/Models/Model.asta