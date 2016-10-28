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

## Creating the Detail

1. Add the labels for title and date in the DetailView (in StoryBoard).
2. Add outlets from the labels into the detailView Controller.
3. Add instance vars to the controller to track the labels. 
4. Modify the viewdidLoad  to include
        ```super.viewDidLoad()```
        ```self.titleLabel.text = titleString```
        ```self.dateLabel.text = dateString```
5. Locate the function prepareForSegue in the Table View Controller. 
This is the entry point for the display view. 
6. After appropriate checks, set the title and string of the DetailViewController with the contents from the cell that was just tapped. The cell is already provided to you as sender. You simply have to type cast the same

That's it. Now when you tap the entries in the master, you should see the details popup. You can tap the back navigation to get back to the Master.

## Creating a new entry

Here are the high level steps. The rest is left as an exercise to you

1. Add a NewViewController in your storyboard.
2. Add a Right bar button on the Master navigation bar. 
3. Create a modal segue from this button to the new View Controller.
4. Add the TextFields for entry in the New View Controller
5. Hook them up in the code (Hint: use outlets)
6. Add a done button to the new view and hook that up to a submit function.
Now comes the tricky part. The array is maintained by the View controller so you would want to delegate the adding of the entries to the controller. 
1. Create a Protocol (equivalent of an interface) in the controller that supports a single function that takes 2 strings.
2. Create an instance of the protocol as a member of the new View controller 
3. Locate the prepareForSegue in the TableViewController, get the newViewController and set its delegate as this (meaning the tableViewController)
4. Add the protocol as a parent of the TableViewController, the compiler will complain about the missing function.
5. Implement the same as follows
    ```func receivedNewReminder(title: String, timestamp: String) {```
        ```let reminder = Reminder(title: title, timestamp: timestamp)```
        ```reminders.append(reminder)```
        ```self.tableView.reloadData()```
    ```}```
Notice the tableview.reloadData (remember every controller holds a var for its view UIView -> view, UITableView -> tableview and so on) is needed for the the table to refresh

6. Finally add the following code to the submit function of the NewviewController
    ```@IBAction func submit(sender: UIButton) {```
        ```delegate.receivedNewReminder(reminder.text!, timestamp: timestamp.text!)```
        ```self.dismissViewControllerAnimated(true, completion: nil)```
    ```}```


And that's it. Now you have a fully functional table view with entries and ability to add new ones. 






