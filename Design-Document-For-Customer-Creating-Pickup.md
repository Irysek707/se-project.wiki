SITUATION

Feature to allow a customer to be able to set a pickup date for any of their orders is required. In order to achieve it basic infrastructure needs to be created a simple view where a method to change the pickup date should be callled.

DESIGN

A simple page to view all orders by user was created
![image](https://github.com/user-attachments/assets/a5f79476-3cb6-4864-a053-560204ceac21)

From there another page to view individual order was created which also allows booking

![image](https://github.com/user-attachments/assets/7161d0d6-475b-47cd-90a9-95bde6ad5c58)

A conscious decision was made to avoid interfaces. 

Relevant class diagram with all added classes

![image](https://github.com/user-attachments/assets/89c6b15d-bf47-481b-b93b-dde2a0127f38)


DISSCUSSION

More work could be done on improving UI
A button for scheduling delivery should be added
Cleanup of old handover slots could be done, if  there is no need for auditing
