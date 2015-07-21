## Objective
Things 2 Bring is an app that keeps control of what is needed for an event and what each person gets bring.

## Audience
The target market is all those persons that are trying to organize or helping out in an event. The users can go from friends planning a reunion to leaders planning an event.

## Experience
The user would get to use this app when trying to find an easier way of communicating and deciding who is bringing what to the event, once they open it they would be able to create their event and the list of things that are needed, the next step would be to invite the contributors to the event and that way they can each tag their selves in the thing they can bring and how much they are bringing.

## Technical
### External Services
    * Facebook API
    * Parse
    * Google Maps SDK
### Screens 
**LaunchScreen** has the name on the center and different tones of greens are used.

**Login Screen** in this screen you can either login, login with Facebook or sign up.

**Sign Up Screen** here you see 3 text fields which ask for your email, password and repeat password.

**Events Screen** (Main Screen) here you can se the events there is a segment control where you can choose which events to see in the table, the options are Hosting or Guest. Depending on the option you choose the table will be filled and divided in sections depending on the date, you can click on the event to see the things 2 bring list and tag your self in one go the items. There is a plus sign in the top right corner which would take you to the create event view and you will return to this view after saving the event or canceling it.

**Create Event Screen** this screen consists of various text fields, an image view and 2 buttons that help you set up your event. There is a button in the image view which you can use to change the image/icon that would be displayed in the events detail page, also you can se a button in the right of the address text field, this button takes you to a map view where you can drop a pin in the events location. The last to buttons that are at the bottom of the screen are the "Add things to bring" and "Invite Friends", the first one takes you to the Create List View form which you can return after being done or canceling the creation; the other button takes you to the Invite friend screen.

**Create List Screen** in this screen you can see a table view, if there is no item there is only one cell that lets you create an item when you click on it. To create the item a view appears with a text field for the name and a counter to add the total of items of that kind needed. You can see the save and cancel buttons of the navigation bar.

**Invite Friends** here you can se three different tags on the top where you can choose between the different way of inviting persons to the event the options are: Facebook, Email and Contacts. Depending on your decision the table will fill up.

**Map View Drop Pin** this screen shows a map and in the lower center you can see a pin that drops when you tap on it you cans see the exact address on the top in a white box under the navigation bar. You can move the pin by moving the map. After the pin is dropped you can click done and the address would be displayed in the Create Event View to which you will return.

**Event Icon Screen** you get to this screen by clicking on the pencil on the image view in the Create Event screen, in this screen you can select one of the predesigned icon or upload a picture from your phone. The view consist of a Collection view.

**Things to Bring Screen** you can get here from the detail view of an event, the view has a table view with the items needed. Each cell has a counter, text field and progress bar. If you want to bring that item you click on the + sign in the cell depending on the amount you can bring. If you click on the cell you can see who is bringing that item.

**Profile Screen** You can access this screen from the event view which has a button on the left side of navigation bar. This screen shows your information like name, email, password, profile picture, etc. And you can change your password by clicking in the edit button in the navigation bar, this button adds a textfield and then you need to fill your current password and new password and click save. There is a back button in the navigation bar to go back to the events screen.

### View/View Controllers/Classes
   LoginViewController
   SignupViewController
   EventsViewController
   EventViewController
   CreateEventViewController
   ThingstoDoViewController
   ProfileViewController
   MapViewController
   IconsViewController
   RSVPViewController
   AddItemTableViewCell
   ItemTableViewCell
   ImageCollectionViewCell
### Data Models.
   User

   Events

   Items
   
   ...

## MVP Milestones
### Week 3
   Mock ups: 2 days
   Prototyping : 1 day
   ADD: 1 day
### Week 4
   Start App
   Parse setup and connection: 1 day
   Events View/Detail View: 1 days
   Thing To Bring View : 1 Day
   Create Event View (NO INVITE FRIENDS OR MAP) : 2 days
      Create List: 1 day 
      Event Icon: 1 day
### Week 5
   Saving Events and Lists in Parse: 2 days
   Invite Friends (Facebook Connection, Contacts, Email) : 2 days
   Tagging in items (Saving Tags) : 1 day
   Get 5 persons to use it.
### Week 6
  Handeling RSVP of each event and user (Friends Going): 1 day
  Fix bugs if found in Week 5: 1 day
  Profile View: 2 day
### Week 7
  Implementing map : 2 days
  Make first time using tutorial
  Test & Edit 
### Week 8
   Prepare for uploading to App Store