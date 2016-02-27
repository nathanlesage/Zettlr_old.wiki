This page contains the logic of our code.

## Controllers

### NoteController

All notes will be controlled by one Laravel controller. This is basically just the same as a simple blog controller, as it covers the same functions:

* View
* Create
* Edit
* Delete

### TagsController

Also rather simple:

* View
* Create (also with possibility for the API controller to create tags "silently")
* Edit
* Delete

### ReferencesController

Ditto:

* View
* Create (also with possibility for the API controller to create references "silently")
* Edit
* Delete

### OutlineController

This is a more complex controller as it will also have to dynamically create outliners. Functions:

* View
* Create (manually)
* Create (dynamically, based on trails)
* Create (dynamically, based on references)
* Edit
* Delete

### APIController

This thing is more of a helper function for some autocompletion layers. For instance, if you enter tags, you wouldn't want different ways to type them mess up Notework's ability to find trails. So as you type the text field would get a list of already existing tags to aid you. The same (but more rigid) applies to references. Because different bib-keys or other unique identifiers would completely mess up the dynamical excerpt-creation. So there should be two different types of functions inside this: Creating and returning existing stuff:

* Return list of tags based on already typed characters (JSON)
* Return list of references based on already typed characters (JSON)
* Create new tag if [Enter] is pressed without a matching entry selected automatically
* Create new reference entry from inside the notes view (but with more security measurements to not accidently adding a "ghost" reference)

## Tables (database logic)

### Notes

Custom fields:

* title
* content

### Tags

Custom fields:

* tagname

### References

Custom fields:

* reference citation
* reference bibkey
* (search for other possible IDs, maybe doi?)

### Outliners

Custom fields:

* title

## Join tables

ToDo