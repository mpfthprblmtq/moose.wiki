In this section, we'll go through each screen in Moose (there's really only one, with a bunch of modals), and describe what they do and what you can do with them.

Click on the image to expand it.  (It helps to open in a new tab, but markdown doesn't support that yet)

<br/>

__Table of Contents:__
* [Main Interface](https://github.com/mpfthprblmtq/moose/wiki/The-User-Interface#main-interface)

<br/>

<br/>

## Main Interface

[![main-frame](https://prblmtq.com/projects/moose/images/main-frame.png)](https://prblmtq.com/projects/moose/images/main-frame.png)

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
A basic editor used to edit multiple track's information.  Check out The Basics to learn more about this.

MOVE THIS TO A SEPARATE ARTICLE
If you have multiple tracks selected in the table, these fields will populate with the editable fields.  These fields will automatically be populated based on the values in the table.  For instance, let's say you have one whole album selected, so all the of tracks in that album are selected.  The Album field in this editor will show as that album title, since all the tracks have that field in common.  On the flipside, if any of the tracks that are selected have different values, such as the Track Titles, which are usually different, the value in this editor will show as "-" meaning there are multiple values in that field.  
These fields are editable, so you can edit the values in this editor.  Either press the "Update Fields" button or press Enter when you are in a field to propagate these changes to the table.