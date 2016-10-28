# STEP BY STEP

## Creating the Master View
1. Create New -> Project -> Master/Detail Application
2. Create a custom View class derived from UITableViewCell -> This will become the V of the MVC for your main page. 
3. In Storyboard, assign this new class as the class for the Table View. You wiil find this in Master
4. Create a struct or class (which one would you prefer?) for the Model of the MVC. Create an array of these model objects in the Controller. (A TableViewController is already created for you by XCode).
5. Add labels in the prototype cells for Title and Date. Create outlets from them to your View class. Make them strong references
6. In your Table View Controller, find the tableview function that returns an Int; change that to return the count of the array elements
7. In your Table View Controller, find the tableview function that returns a cell. Set the cell values to the values from the array and return the cell

At this point if everything was hooked up correctly you should see your values show up on screen. 

