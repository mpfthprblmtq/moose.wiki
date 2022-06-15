In this section, we'll go through each screen in Moose (there's really only one, with a bunch of modals), and describe what they do and what you can do with them.

Click on the image to expand it.  (It helps to open in a new tab, but markdown doesn't support that yet)

<br/>

__Table of Contents:__
* [Main Interface](https://github.com/mpfthprblmtq/moose/wiki/The-User-Interface#main-interface)
* [Settings Menu](https://github.com/mpfthprblmtq/moose/wiki/The-User-Interface#settings-menu)
  * [Genre List](https://github.com/mpfthprblmtq/moose/wiki/The-User-Interface#genre-list)
  * [Logging](https://github.com/mpfthprblmtq/moose/wiki/The-User-Interface#logging)
  * [Files](https://github.com/mpfthprblmtq/moose/wiki/The-User-Interface#files)
  * [API Config](https://github.com/mpfthprblmtq/moose/wiki/The-User-Interface#api-config)

<br/>

<br/>

## Main Interface

[![main-frame](https://github.com/mpfthprblmtq/moose/blob/audit-cleanup-cleanup/src/resources/wiki/main-frame.png)](https://github.com/mpfthprblmtq/moose/blob/audit-cleanup-cleanup/src/resources/wiki/main-frame.png)

1.  __File Menu:__  
This menu is a standard File menu, it gives you the options to quit (__⌘Q__), save (__⌘S__ or __⇧⌘S__), and open (__⌘O__).  Check out The Basics to see how to save and open files.

2.  __View Menu:__  
This menu doesn't have much right now, but it gives you the ability to refresh the UI, which wipes everything out to start over.  I might add a couple themes/color changes in this menu, so stay tuned for that.

3.  __Actions Menu:__  
This menu allows you to perform actions on highlighted tracks in the table.  These actions include (but are not limited to) adding cover art, adding track/disk numbers, and the main Autotagging feature.  For more information on Autotagging, click here for the wiki on that feature.  
This menu also include the Audit and Format Filenames actions.  Check out the Audit article here and the Filename Formatting Service option here.

4.  __Help Menu:__  
This menu gives you some helpful information about Moose, including the About option, which will give you the version and copyright information.  It also has a command prompt feature (*not fully fleshed out yet...*) for quick automated processes, also accessible by pressing __⇧⌘C__.  Lastly, you can access the Settings menu from this menu, or by pressing __⌘,__.

5.  __Clear All Button:__  
This button clears all the tracks you currently have in the table.  This currently __does not__ ask for confirmation before clearing all the tracks, an upcoming release will have a dialog before removing everything.

6.  __Save All Button:__  
A button to save all tracks currently in the table.  On successful saves, the icon to the far right will turn from the blue edit symbol to the green saved symbol.

7.  __Open All Button:__  
Open all the files currently in the table using whatever default music program you have selected.  In my case, it's Apple Music (FKA iTunes).

8.  __Track Table:__  
The main table where your tracks will be.  (*Note:  This will only show __mp3__ files!*)  On loading the tracks into the table, the table will be populated with whatever information the mp3 files already have.  Check out The Basics to see how to interact with the tracks in the table, including editing, navigation through the table, and more.

9.  __Status Log:__  
This is a logging window that shows you the actions you have performed on the tracks in the table, as well as other interactions with the app.  
(*Note:  Logging isn't at the stage I'd like it to be, a future release will have better event logging in this window*)

10.  __Multiple Track Editor:__  
A basic editor used to edit multiple track's information.  Check out the [Multiple Track Editor section](https://github.com/mpfthprblmtq/moose/wiki/Using-Moose#multiple-track-editor) to learn more about this.

<br/>

---

<br/>

## Settings Menu

Accessed by going to Help -> Settings or by using the __⌘, (comma)__ shortcut.

<br>

### Genre List

<img alt="settings-genres" align="left" src="https://github.com/mpfthprblmtq/moose/blob/audit-cleanup-cleanup/src/resources/wiki/settings-genres.png" width="400">

   1.  __Genre Textfield:__  
       The input for adding a new genre to the list.  

   2.  __Add/Submit Button:__  
       A button to add a new genre.  When you click in the list to  
       select an item, the text on the button will change from "Add"  
       to "Submit" so you can submit the change to that specific  
       genre.

   3.  __Delete Button:__  
       Button that allows you to delete a genre.  Click on a genre in  
       the list to enable the button and allow you to delete it.

   4.  __Cancel Button:__  
       Cancels what you're doing to that current genre.

   5.  __Genre List:__  
       The list of all of your genres.  
       *Note:  New genres that you've added and not saved yet will  
       show up as bold and italicized, as shown here.*

<br/>

   6.  __Restore Defaults Button:__  
       A button that allows you to restore __ALL__ of your settings to the default values.  
       *Note:  This will default everything, including your API key and CSE ids in the album art finder.*

   7.  __Save Settings Button:__  
       A button that allows you to save the settings you have edited.  Any settings you've changed will show as green.

<br/>

<br/>

### Logging

<img alt="settings-logging" align="left" src="https://github.com/mpfthprblmtq/moose/blob/audit-cleanup-cleanup/src/resources/wiki/settings-logging.png" width="400">

   1.  __Enhanced Debugging Checkbox:__  
       An option to enable enhanced debugging.  
       *Note:  Not implemented fully yet.*

   2.  __Developer Mode:__  
       An option to enable dev mode.  
       *Note:  Not implemented fully yet.*

   3.  __Open Event Log Button:__  
       Opens the event log.

   4.  __Clear Event Log Button:__  
       Clears the event log after asking for confirmation.

   5.  __Open Error Log Button:__  
       Opens the error log.

   6.  __Clear Error Log Button:__  
       Clears the error log after asking for confirmation.

<br/>

<br/>

<br/>

### Files

<img alt="settings-files" align="left" src="https://github.com/mpfthprblmtq/moose/blob/audit-cleanup-cleanup/src/resources/wiki/settings-files.png" width="400">

<br/>

<br/>

   1.  __Browse Button:__  
       Click this button to open a file choose to set your library  
       location.

   2.  __Library Location:__  
       The current location of your music library.  Will not show  
       if it's not set.

<br/>

<br/>

<br/>

<br/>

<br/>

<br/>

<br/>

<br/>

<br/>

<br/>

<br/>

<br/>

### API Config

<img alt="settings-api" align="left" src="https://github.com/mpfthprblmtq/moose/blob/audit-cleanup-cleanup/src/resources/wiki/settings-api.png" width="400">

<br/>

<br/>

   1.  __Custom Search Engine ID:__  
       The id of your CSE.

   2.  __API Key:__  
       Your unique API key for your CSE.

   3.  __Date last used:__  
       The date that your CSE was last used.

   4.  __Times used today:__  
       Times that your CSE was used today out of the maximum 100.

   5.  __Preferred Cover Art Size:__  
       The size you'd like your cover art to be.

<br/>

<br/>

<br/>

<br/>