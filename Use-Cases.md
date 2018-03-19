(match)
### Use Case 1.1 <br>
| Item  | Description |
| :------------- | :------------- |
| Title  | *Requester ADD task* |
| Primary Actor | Task requester  |
| Goal | Add task |
| Trigger| The user presses the "New task" button |
| Precondition | Requester knows the detail of the task he/she wants to request |
| Postcondition | Requester's task being successfully post |
| Basic Flow | 1. The user adds a new task <br> 2. the user inputs detail of the task( a title, brief description etc) <br> 3. Save the task <br> 4. The task being post online with initial status: requested |
| Exceptions | invalid input <br> ... |	
|Constrain| 1. the task name has to be shorter than 30 characters <br> 2. the password has to contain integer and characters and has a length between 10 to 20. <br> 3. the description has to be shorter than 300 characters|
|Related artifact| US 01.01.01 <br> US 01.01.02 <br> US 01.01.03 |

***
(Request fixing 1.2 and 1.3)

### Use Case 1.2 <br> 
| Item  | Description |
| :------------- | :------------- |
| Title  | *Requester VIEW task* |
| Primary Actor | Task requester  |
| Goal | VIEW task |
| Trigger| The user Click the "my task" in filter |
| Precondition | user decides to View the detail of the post |
| Postcondition | user's task detail being presented |
| Basic Flow | 1. The user select the details of the certain task(s) <br> 2. The tasks that are posted by user will show up with tile and status will be on the right side |
| Exceptions | ... |
|Related UC| UC 1.1|
|Constrain| None|
|Related artifact| US 01.02.01|

### Use Case 1.3 <br> 
| Item  | Description |
| :------------- | :------------- |
| Title  | *Requester EDIT task* |
| Primary Actor | Task requester  |
| Goal | EDIT task |
| Trigger| The user Click the exist item on screen and edit the detailed content |
| Precondition | Requester knows the detail of the task he/she wants to request |
| Postcondition | Requester's edited task being successfully post |
| Basic Flow | 1. The user Click the existed post from the view screen for more than 3 seconds <br> 2. A pop-up interface asked if the user decide to delete or edit the item <br> 3. The user press "edit" option <br> 4. The task being repost online |
| Exceptions |  invalid input <br>  there is provider bid on this task<br>... |	
| Related UC| UC 1.2|
| Constrain| 1. the task name has to be shorter than 30 characters <br> 2. the password has to contain integer and characters and has a length between 10 to 20.<br> 3. the description has to be shorter than 300 characters|
|Related artifact| US 01.03.01 <br> US 01.01.02 <br> US 01.01.03|

### Use Case 1.4 <br> 
| Item  | Description |
| :------------- | :------------- |
| Title  | *Requester DELETE task* |
| Primary Actor | Task requester  |
| Goal | DELETE task |
| Trigger| The user Click the exist item on screen for 3 seconds and select the DELETE option on the pop-up window |
| Precondition | Requester decides to remove the post |
| Postcondition | Requester's task being successfully removed |
| Basic Flow | 1. The user Click the existed post from the view screen for more than 3 seconds <br> 2. A pop-up interface asked if the user decide to delete or edit the item <br> 3. The user press delete the selected task(s) <br> 4. The task being removed online |
| Exceptions |  None<br>... |	
| Constrain| 1. can't delete item that does not exist (have to have items in list)| 
|Related artifact| US 01.04.01|
***
(2.1 is rewritten for match picture example)

### Use Case 2.1 <br> 
| Item  | Description |
| :------------- | :------------- |
| Title  | *Task detail for Requester* |
| Primary Actor | Task requester or Task provider |
| Goal | VIEW task |
| Trigger| The user Click the exist task on screen |
| Precondition | A list of task appears |
| Postcondition | Chosen task details being presented |
| Basic Flow | 1. The User enters own tasks interface <br> 2. the tasks will show up as a list (the task will have its status listed beside which to be one of: requested, bidded, assigned, or done. <br> 3. the task details will show up after user click(select) an item in the list in a new interface. |
| Exceptions |   ... |
| Constrain| 1. can't delete item that does not exist (have to have items in list)| 
|Related Artifact| US 02.01.01 <br> US 02.02.01 <br> US 05.05.01|
|TA Feedback Part2| the user story is for both provider and requester|

### Use Case 3.1 <br>
| Item  | Description |
| :------------- | :------------- |
| Title  | *Profile with unique username and contact information* |
| Primary Actor | User |
| Goal | VIEW profile and detect if certain information is unique |
| Trigger| The user Click "my profile" in the filter |
| Precondition | user decides to View the details of own profile |
| Postcondition | user's profile details being presented |
| Basic Flow | 1. The User enters the account information includes information in the profile which includes phone number and email address <br> 2. The user hand in the information to server; if certain information is not unique there will be pop-ups to guide the user <br> 3. after the account is registered press "my profile" in the filter to view own information in different fields |
| Exceptions |  invalid input <br> ... |
| Constrain| 1. has to be unique 2. username between 8 to 20 characters 3.the password has to contain integer and characters and has a length greater than 8 characters.  | 
|Related artifact| US 03.01.01|
|TA Feedback part2| 1. set password length to be more than 8 characters <br> 2. specify the contact information|

### Use Case 3.2 <br> 
| Item  | Description |
| :------------- | :------------- |
| Title  | *EDIT own profile* |
| Primary Actor | User |
| Goal | EDIT profile |
| Trigger| The user Click the "edit button" after entered the profile interface |
| Precondition | user decides to edit the profile information |
| Postcondition | user's profile information being updated |
| Basic Flow | 1. The User enters profile from the main interface <br> 2. The user edits the details(phone number, email address) <br> 3. The user updates the information which includes the phone number and email address in different fields <br>4. the user presses the "save" button. |
| Exceptions | invalid input <br> ... |
|Related UC| UC 3.1|
|Constrain| 1. has to be unique 2. username shorter than 20 characters 3.the password has to contain integer and characters and has a length greater than 8.|
|Related Artifact|US 03.02.01|

### Use Case 3.3 <br> 
| Item  | Description |
| :------------- | :------------- |
| Title  | *present and get user's certain information visible* |
| Primary Actor | User |
| Goal | get visible information |
| Trigger| The user Click the username of other users |
| Precondition | user decides to see the information of a user |
| Postcondition |  some information of that user being showed in a new interface |
| Basic Flow | 1. The User clicks the username of the other user  <br> 2. a new interface present contact information and the username of that user， if the user is a provider the rating will also show up. <br> 3. copy the contact information from the new interface|
| Exceptions | lost internet connection <br>... |
| Constrain| 1. can't view details of item that does not exist (have to have items in list)| 
|Related Artifact|US 03.03.01|

### Use Case 4.1 <br> 
| Item  | Description |
| :------------- | :------------- |
| Title  | *search for tasks* |
| Primary Actor | Provider |
| Goal | get tasks contained all the specific words (present details if needed) |
| Trigger| The Provider Click the "Seach" button |
| Precondition | Provider decides to search for tasks |
| Postcondition | Qualified tasks are being displayed in a new interface |
| Basic Flow | 1. The provider enters keywords  <br> 2. search for the result(s) <br> 3. has a new interface contained all the qualified tasks with status being marked beside <br>  4.  user can choose to check more information(task requester username, title, status, lowest bid so far (if any)) |
| Exceptions |  invalid input <br>... |
| Constrain| 1. keyword shorter than 20 characters <br> 2.Results of search limited to those tasks with status ‘requested’ or ‘bidded’  <br> keywords should be less than 20 characters|
|Related Artifact|US 04.01.01 <br> US 04.02.01|
|TA Feedback part2| 1. Results of search limited to those tasks with status ‘requested’ or ‘bidded’ <br> 2. add characters limit on keyword|

### Use Case 5.1
| Item  | Description |
| :------------- | :------------- |
| Title  | *Make a bid* |
| Primary Actor | Provider |
| Goal | Make a bid of a chosen task |
| Trigger| The user press on "Send price" button in task detail interface |
| Precondition | Task detail interface being shown |
| Postcondition | The lowest bid of chosen task updated |
| Basic Flow | 1. The user press on a task <br> 2. A new interface (including its title, description, status, and lowest bid so far, if any) appears, which allows the user to input monetary amount and shows "Send price" button <br> 3. The user inputs the monetary amount he/she will like to accept this task, then press "Make a bid" <br> 4. The task detail interface appears again with the updated bid <br> 5. A notification of "Successfully bided" comes out |
| Exceptions | ... |	
| Related UC | UC 4.1 <br> UC 5.2 |
| Constraint | The input monetary amount must lower than current bid |
| Related artifact | US 05.01.01 , US 02.01.01 , US 02.02.01 |


### Use Case 5.2
| Item  | Description |
| :------------- | :-------------|
| Title  | *Provider's bided list* |
| Primary Actor | Provider |
| Goal | Show a list of task that user has bided |
| Trigger| The user press "Bidded" button on scroll down menu |
| Precondition | scroll down interface shows|
| Postcondition | A list of bided task being shown, if any |
| Basic Flow | 1. The user press "Bidded" button on scroll down menu <br> 2. a list of tasks that the user have bidded on, each with its task requester username, title, status, lowest bid so far, and my bid, is shown. If there isn't any task available, show "You don't have any bidden task" |
| Exceptions | ... |
| Related UC | UC 4.1 |
| Constraint | Must under provider account |
| Related artifact | US 05.02.01 |


### Use Case 5.3
| Item  | Description |
| :------------- | :-------------|
| Title  | *Requester bid notification* |
| Primary Actor | Requester |
| Goal | Notify user when someone bid on his/her task |
| Trigger| Someone bid on requester's task |
| Precondition | Requester has at least one task |
| Postcondition | A bid notification being shown |
| Basic Flow | 1. Someone bids on user's task <br> 2. A notification appears on top of screen with name of the task |
| Exceptions | ... |
| Constraint | Must under requester account |
| Related artifact | US 05.03.01 |


### Use Case 5.4
| Item  | Description |
| :------------- | :-------------|
| Title  | *Requester's bided task* |
| Primary Actor | Requester |
| Goal | Show a list of task that has bidden by providers |
| Trigger| The user press "Bidded" button on scroll down menu |
| Precondition | Sidebar interface shows|
| Postcondition | A list of user's task that has bidden by providers being shown, if any |
| Basic Flow | 1. The user press "Bidded" button on scroll down menu <br> 2. A list of user's tasks with status bidded is shown. If there isn't any task available, show "You don't have any task with status bidded" |
| Exceptions | ... |
| Related UC | UC 1.2 |
| Constraint | Must under requester account |
| Related artifact | US 05.04.01 |

### Use Case 5.5
| Item  | Description |
| :------------- | :------------- |
| Title  | *Bid list in Task detail for Requester* |
| Primary Actor | Task requester |
| Goal | VIEW bid list in certain task |
| Trigger| The user Click the exist task on screen |
| Precondition | A list of task appears |
| Postcondition | Chosen task details with bid list being presented |
| Basic Flow | 1. The User presses "my task" button in the main interface after log in <br> 2. the tasks will show up as a list (the task will have its status listed beside which to be one of: requested, bidded, assigned, or done. <br> 3. the task details with a list of bids will show up after user select a task.|
| Exceptions | ... |
| Constrain| Must under requester account| 
|Related Artifact|US 05.05.01|
| TA Feedback Part2| Add missed US 05.05.01 |


### Use Case 5.6
| Item  | Description |
| :------------- | :-------------|
| Title  | *Accept a bid*  |
| Primary Actor | Requester |
| Goal | Accept a bid of a task |
| Trigger| Long click one of the bid and choose start |
| Precondition | The task has at least one bid |
| Postcondition | The chosen bid being accepted and change task status |
| Basic Flow | 1. The Requester long click one of the bids in task detail interface <br> 2. An alert dialog appears, "What do you want to do with this bidder?" with options "delete", "start" and "cancel" <br> 3. User press "start" <br> 4. The bid being accepted and the status of this task change to Assigned |
| Exceptions | cancel |
| Related UC | UC 2.1 |
| Constraint | Must under requester account |
| Related artifact | US 05.06.01 |


### Use Case 5.7
| Item  | Description |
| :------------- | :-------------|
| Title  | *Decline a bid*  |
| Primary Actor | Requester |
| Goal | Decline a bid of a task |
| Trigger| Long click one of the bid and choose delete |
| Precondition | The task has at least one bid |
| Postcondition | The chosen bid being deleted from list |
| Basic Flow | 1. The Requester long click one of the bids in task detail interface <br> 2. An alert dialog appears, "What do you want to do with this bidder?" with options "delete", "start" and "cancel" <br> 3. User press "delete" <br> 4. The bid being deleted and the bidder is removed from the list |
| Exceptions | cancel |
| Related UC | UC 2.1 |
| Constraint | Must under requester account |
| Related artifact | US 05.07.01 |


### Use Case 6.1
| Item  | Description |
| :------------- | :-------------|
| Title  | *Provider's assigned list* |
| Primary Actor | Provider |
| Goal | Show a list of task that user has assigned |
| Trigger| The user press "Assigned" button on scroll down menu |
| Precondition | Scroll down interface shows|
| Postcondition | A list of assigned task being shown, if any |
| Basic Flow | 1. The user press "Assigned" button on scroll down menu <br> 2. Show a new interface including a list of tasks with its task requester username, title, status, and my accepted bid. If there isn't any task available, show "You don't have any assigned task" |
| Exceptions | ... |
| Related UC | UC 4.1 |
| Constraint | Must under provider account |
| Related artifact | US 06.01.01 |


### Use Case 6.2
| Item  | Description |
| :------------- | :-------------|
| Title  | *Requester's assigned task* |
| Primary Actor | Requester |
| Goal | Show a list of task that has assigned |
| Trigger| The user press "Assigned" button on scroll down menu |
| Precondition | Scroll down interface shows|
| Postcondition | A list of user's task that has assigned being shown, if any |
| Basic Flow | 1. The user press Assigned <br> 2. A list of user's tasks with status assigned is shown. If there isn't any task available, show "You don't have any task with status assigned" |
| Exceptions | ... |
| Related UC | UC 1.2 |
| Constraint | Must under requester account |
| Related artifact | US 06.02.01 |


### Use Case 7.1
| Item  | Description |
| :------------- | :-------------|
| Title  |  *Requester end task* |
| Primary Actor | Requester |
| Goal | change the status of task when it's assigned |
| Trigger| Requester press button in detail interface of an assigned task |
| Precondition | The requester has at least one assigned task |
| Postcondition | The assigned task being changed to Done or Requested |
| Basic Flow | 1. The user opens the detail interface of an assigned task <br> 2. The user press "Done" or "Requested" button at the bottom of the screen <br> 3. Update the task status to the status that user choose|
| Exceptions | ... |
| Related UC | UC 2.1 |
| Constraint | Must under requester account |
| Related artifact | US 07.01.01 , US 07.02.01 |


### Use Case 8.1
| Item  | Description |
| :------------- | :-------------|
| Title  | *Offline editing* |
| Primary Actor | Requester |
| Goal | Update offline editing when regaining connectivity |
| Trigger| User save the task when lost connection |
| Precondition | No internet connection |
| Postcondition | Task being updated |
| Basic Flow | 1. User submits a task <br> 2. App check connection, if offline, save the task to local file <br> 3. Constantly check for regaining connection, once connection recovered, loadout local file and update it to server |
| Exceptions | Never regaining connectivity |
| Related UC | UC 1.3 |
| Constraint | Must under requester account |
| Related artifact | US 08.01.01 |

### Use Case 9.1
| Item  | Description |
| :------------- | :-------------|
| Title  | *Photographs attach* |
| Primary Actor | Requester |
| Goal | Attach further viewable photographs for task |
| Trigger| User attach one or more photographs on task |
| Precondition | User has a task for photographs to be added |
| Postcondition | Photographs being attached to a task |
| Basic Flow | 1. User creates a task <br> 2. User attach one or more photographs associated with this task <br> |
| Exceptions | Photographs type doesn't support |
| Related UC | UC 1.1 |
| Constraint | Must under requester account and Each photograph to be under 65536 bytes in size |
| Related artifact | US 09.01.01 <br> US 09.03.01|

### Use Case 9.2
| Item  | Description |
| :------------- | :-------------|
| Title  | *Photographs view* |
| Primary Actor | Requester, Provider|
| Goal | View photographs attached with a task |
| Trigger| User view photographs attached with a task |
| Precondition | Task has photographs as attached |
| Postcondition | Photographs attached with a task shown |
| Basic Flow | 1. User view a task <br> 2. The photographs attached with this task shown <br> |
| Exceptions | User viewed a task while another user is attaching another photo |
| Related UC | UC 1.2 |
| Constraint | Must under requester account |
| Related artifact | US 09.02.01 |

### Use Case 10.1
| Item  | Description |
| :------------- | :-------------|
| Title  | *Requester specify geolocation* |
| Primary Actor | Requester |
| Goal | Specify further viewable geolocation to a task |
| Trigger | User create or edit task |
| Precondition | User has a task and map renders on device |
| Postcondition | Geolocation being saved with a task |
| Basic Flow | 1. User add or edit a task <br> 2. User specify geolocation on a map |
| Exceptions | Map doesn't render  |
| Related UC | UC 1.3 <br> UC 1.1 |
| Constraint | Must under requester account |
| Related artifact | US 01.01.01 <br> US 01.03.01 |

### Use Case 10.2
| Item  | Description |
| :------------- | :-------------|
| Title  | *View Task Geolocation* |
| Primary Actor | Requester, Provider |
| Goal | View geolocation info associated with a map |
| Trigger| User view a task |
| Precondition | User has a task |
| Postcondition | Geolocation of task being shown |
| Basic Flow | 1. User edit / view a task <br> 2. Geolocation shown with the map |
| Exceptions | Map doesn't render |
| Related UC | UC 1.3 <br> UC 1.2 |
| Constraint | Map need to be shown |
| Related artifact | US 01.01.02 <br> US 01.01.03 |

### Use Case 10.3
| Item  | Description |
| :------------- | :-------------|
| Title  | *Provider Task Map Overview* |
| Primary Actor | Provider |
| Goal | 5 km of provider's current location's task shown on the map with status |
| Trigger| Provider wants to view tasks with 5km range and status on map  |
| Precondition | Task being posted |
| Postcondition | Information shown on the map |
| Basic Flow | 1. User clicks button for task map overview <br> 2. App checks user location, renders the map and show all the task of 5 km range on the map |
| Exceptions | No task has being posted |
| Related UC | UC 10.1 |
| Constraint | Tasks shown must be in the range 5 km |
| Related artifact | US 10.01.01 |

### Wow Factor
| Item  | Description |
| :------------- | :-------------|
| Title  | *rate the provider* |
| Primary Actor | requester |
| Goal | Give rating to the provider |
| Trigger| Provider wants to rate the provider  |
| Precondition | Task is finished |
| Postcondition | the rating is done and saved into system |
| Basic Flow | 1. the user click the "done" button to change the state of the task <br> 2. there is a pop-up with provider's photo and contact information, requester can rate the provider at the bottom of the screen 3. click the star(max five and min zero) and finish the rating|
| Exceptions | 1. The task is not finished|
| Related UC | UC Wow factor|
| Constraint | requester have to mark the task status as "done" before rating |
| Related artifact | US Wow factor |
| TA Feedback Part2| add wow factor (rating for the provider)|
| TA Feedback Part3| 1. Wow factor not only viewing in profile <br> 2. be able to show up with username and contact information <br> 3. rating page after finish the task|

### Wow Factor 2
| Item  | Description |
| :------------- | :------------- |
| Title  | *Sort bid list for requester based on provider's average rating* |
| Primary Actor | requester |
| Goal | VIEW bid list sorted based on provider's average rating |
| Trigger| The user Click the exist task on screen |
| Precondition | A list of task appears |
| Postcondition | Chosen task details with bid list being presented |
| Basic Flow | 1. The User presses "my task" button in the main interface after log in <br> 2. the tasks will show up as a list (the task will have its status listed beside which to be one of: requested, bidded, assigned, or done. <br> 3. the task details with a list of bids will show up after user select a task.|
| Exceptions | ... |
| Constrain| Must under requester account| 
|Related Artifact|US 05.05.01|
| TA Feedback Part2| Add missed US 05.05.01 |