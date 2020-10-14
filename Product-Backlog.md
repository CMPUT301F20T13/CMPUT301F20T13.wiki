|**Title**||
|--|--|
|Description|Description|
|Story Points|Effort|
|Risk Level|TODO|
|Rationale|TODO|

|**Product Backlog**||
|--|--|
|Description|Form the initial partial user stories into a backlog of the product's requirements. For each user story, complete its rationale, its estimated size in story points, and risk level (i.e., low, medium, or high). These requirements will likely evolve and should be maintained up-to-date throughout the project. Make sure they are numbered for easy reference.|
|Story Points|5|
|Risk Level|TODO|
|Rationale|TODO|

|**User Interface Mockups and Storyboard Sequences**||
|--|--|
|Description|Diagram the layout of your main user interface and major dialogs, with comments describing the important elements. Also, diagram storyboard sequences of using your application, with transitions between different states of the user interface, caused by the user manipulating the controls or providing input. Within the diagrams, reference the relevant requirements. Convincingly show all the requirements are covered.Team Members:Anthony&nbsp;LukeKevin|
|Story Points|8|
|Risk Level|TODO|
|Rationale|TODO|

|**UML Diagram**||
|--|--|
|Description|Document your initial object-oriented analysis using a UML class diagram (or diagrams), focusing on the most important anticipated classes, interfaces, and relationships. Add notes if the purpose of a class, interface, or relationship is likely not clear to an outsider. The diagram(s) will likely evolve.Team members: Joshua, Charlie, Tina|
|Story Points|8|
|Risk Level|TODO|
|Rationale|TODO|

|**US 01.01.01**||
|--|--|
|Description|As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN).Risk Level: Low|
|Story Points|2|
|Risk Level|TODO|
|Rationale|TODO|

|**US 01.02.01**||
|--|--|
|Description|As an owner, I want the book description by scanning it off the book (at least the ISBN).Will require Camera X and ML vision library integrations.Risk Level = High|
|Story Points|13|
|Risk Level|TODO|
|Rationale|TODO|

|**US 01.03.01**||
|--|--|
|Description|As an owner or borrower, I want a book to have a status to be one of: available, requested, accepted, or borrowed.Risk Level = Low|
|Story Points|2|
|Risk Level|TODO|
|Rationale|TODO|

|**US 01.04.01**||
|--|--|
|Description|As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers.Risk Level = Medium|
|Story Points|3|
|Risk Level|TODO|
|Rationale|TODO|

|**US 04.01.01**||
|--|--|
|Description|As a borrower, I want to request a book that is not currently accepted or borrowed.Implementation details are up to you.&nbsp;Risk Level = High|
|Story Points|3|
|Risk Level|TODO|
|Rationale|TODO|

|**US 01.05.01**||
|--|--|
|Description|As an owner, I want to view a list of all my books, filtered by status.Risk Level = Low|
|Story Points|3|
|Risk Level|TODO|
|Rationale|TODO|

|**US 04.02.01**||
|--|--|
|Description|As a borrower, I want to view a list of books I have requested, each book with its description, owner username, and status.Separate list, populated by books you have requested.Risk Level = Medium|
|Story Points|3|
|Risk Level|TODO|
|Rationale|TODO|

|**US 07.01.01**||
|--|--|
|Description|As a borrower,
I want to hand over a book I borrowed by scanning the book ISBN code to denote
the book as available.|
|Story Points|0|
|Risk Level|TODO|
|Rationale|TODO|

|**US 01.06.01**||
|--|--|
|Description|As an owner, I want to view and edit a book description in my books.Risk Level = Medium|
|Story Points|2|
|Risk Level|TODO|
|Rationale|TODO|

|**US 04.03.01**||
|--|--|
|Description|As an owner, I want to be notified of a request.Owner gets a notification of a request. Push notification.Risk Level = High|
|Story Points|5|
|Risk Level|TODO|
|Rationale|TODO|

|**US 01.07.01**||
|--|--|
|Description|As an owner, I want to delete a book in my books.Working the team member on US 01.06.01 to add the delete button in the edit Fragment.Risk Level = Medium|
|Story Points|1|
|Risk Level|TODO|
|Rationale|TODO|

|**US 04.04.01**||
|--|--|
|Description|As an owner, I want to view all the requests on one of my books.When viewing the books we want to see the requests on one of the books. Mostly UI changes. Potentially a visual change based on the previous story.Risk Level = High|
|Story Points|5|
|Risk Level|TODO|
|Rationale|TODO|

|**US 02.01.01**||
|--|--|
|Description|As an owner or borrower, I want a profile with a unique username and my contact information.User should see a log in screen upon loading the app. User can log in or sign up.Logging in:Load the app with the stored profile. Gets from databaseSigning up:Create a unique profile. Stores information in database.Loads app up with stored profile.This user story does not including profile editing or viewing.Risk Level = High|
|Story Points|8|
|Risk Level|TODO|
|Rationale|TODO|

|**US 05.01.01**||
|--|--|
|Description|As an owner, I want to accept a request on one of my books. (Any other requests on the book are declined.)Accepted request changes from requested to accepted. All other requests are removed. Adding functionality to the requested views from US 04.04.01.Risk Level = High|
|Story Points|3|
|Risk Level|TODO|
|Rationale|TODO|

|**US 07.02.01**||
|--|--|
|Description|As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.|
|Story Points|0|
|Risk Level|TODO|
|Rationale|TODO|

|**US 02.02.01**||
|--|--|
|Description|As an owner or borrower, I want to edit the contact information in my profile.Risk Level = Low|
|Story Points|2|
|Risk Level|TODO|
|Rationale|TODO|

|**US 05.02.01**||
|--|--|
|Description|As an owner, I want to decline a request on one of my books.Doing exactly what the US 05.01.01 does, but only for one book.Risk Level = Low|
|Story Points|2|
|Risk Level|TODO|
|Rationale|TODO|

|**US 02.03.01**||
|--|--|
|Description|As an owner or borrower, I want to retrieve and show the profile of a presented username.Button to bring up a search bar, search bar presents auto-filled suggestions based on what's being typed. User has to select from that list of available usernames (or type it all in). Profile is presented with that information.Risk Level = Medium|
|Story Points|5|
|Risk Level|TODO|
|Rationale|TODO|

|**US 05.03.01**||
|--|--|
|Description|As a borrower, I want to be notified of an accepted request.Same as 04.03.01 except the other way around. See code for that one. Leads into 05.04.01.Risk Level = High|
|Story Points|5|
|Risk Level|TODO|
|Rationale|TODO|

|**US 03.01.01**||
|--|--|
|Description|As a borrower, I want to specify a keyword, and search for all books that are not currently accepted or borrowed whose description contains the keyword.On a borrowing section of the app, a user can view all books filtered by the keyword that the fill the requirements above.Risk Level = Medium|
|Story Points|3|
|Risk Level|TODO|
|Rationale|TODO|

|**US 05.04.01**||
|--|--|
|Description|As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username.See US 05.03.01 for the event.Risk Level = High|
|Story Points|5|
|Risk Level|TODO|
|Rationale|TODO|

|**US 03.02.01**||
|--|--|
|Description|As a borrower, I want search results to show each book with its description, owner username, and status.Risk Level = High|
|Story Points|3|
|Risk Level|TODO|
|Rationale|TODO|

|**US 08.01.01**||
|--|--|
|Description|As an owner, I
want to optionally attach a photograph to a book of mine.Risk Level = Low|
|Story Points|8|
|Risk Level|TODO|
|Rationale|TODO|

|**US 06.01.01**||
|--|--|
|Description|As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed.Using previously done architecture =&gt; Look in database for ISBN of the owner's book and change status to borrowed.Risk Level = High|
|Story Points|2|
|Risk Level|TODO|
|Rationale|TODO|

|**US 06.02.01**||
|--|--|
|Description|As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it.Essentially using the same code as US 06.01.01.ASK PI what this means. When does it move from accepted to borrowed? This story or 06.01.01.&nbsp;Risk Level =&nbsp;|
|Story Points|0|
|Risk Level|TODO|
|Rationale|TODO|

|**US 06.03.01**||
|--|--|
|Description|As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username.Risk Level = Medium|
|Story Points|3|
|Risk Level|TODO|
|Rationale|TODO|

|**US 08.02.01**||
|--|--|
|Description|As an owner, I
want to delete any attached photograph for a book of mine.Risk Level = Low|
|Story Points|2|
|Risk Level|TODO|
|Rationale|TODO|

|**US 08.03.01**||
|--|--|
|Description|As an owner or
borrower, I want to view any attached photograph for a book.Risk Level = High|
|Story Points|2|
|Risk Level|TODO|
|Rationale|TODO|

|**US 09.01.01**||
|--|--|
|Description|As an owner, I
want to specify a geo location on a map of where to receive a book when I
accept a request on the book.Risk Level = High|
|Story Points|13|
|Risk Level|TODO|
|Rationale|TODO|

|**US 09.02.01**||
|--|--|
|Description|As a borrower,
I want to view the geo location of where to receive a book I will be borrowing.Risk Level = High|
|Story Points|8|
|Risk Level|TODO|
|Rationale|TODO|

