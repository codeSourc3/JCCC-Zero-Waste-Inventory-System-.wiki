# Use Cases
## Logging in
The user needs to be able to log in. _Do we log in with username and password, email and password, or JCCC credentials?_

Based on that login, they will be identified as either an Admin or Intern.

Intern has the following abilities:

* Create tasks
* Update tasks
* Delete tasks
* "Take up" (Claim) a task
* Scan a barcode
* Change user information
* Remove claimed tasks
* Weigh a bin
* Pick up a bin
* Deliver a bin
* Swap out a bin

Admin has all the abilities an Intern has but can also add and remove Interns.

## Pick Up
The user is notified to pick up a bin [Possible name: PickupBinRequest]. User arrives at the location and scans the bins' QR Code with their phone. The client app looks up the bin to make sure it's the right one (Bin ID is encoded in the QR code). It marks the bin as "being picked up". The user then delivers the bin to be weighed. This is when the pickup task is considered to be completed. This should create another task in the "shared task list" calling for the bin to be weighed.

