# Managing Rules

The rules scripts will help you manage all the synchronization rules you wish to have.

# Add

### syntax: ###

    $ syncd-add "plugin:///dir1" "plugin:///dir2" [--monodirectional]

This will add a rule to synchronize changes from `plugin:///dir1` into `plugin:///dir2`. Unless the `--monodirectional` flag is used, it will add the reverse rule as well, so for example:

    $ syncd-add "file:///home/user/Documents" "dropbox:///user-documents"

Will synchronize **user's** documents to dropbox, and will synchronize changes from dropbox into **user's** documents folder.


    $ syncd-add "file:///home/user/Documents" "dropbox:///user-documents" --monodirectional

will only synchronize from **user's** documents to Dropbox without pulling updates down from Dropbox.


#Remove

### syntax: ###

    $ syncd-remove "plugin:///dir"

This will remove all references to `plugin:///dir" from the rules file. (Please note that this is currently only half-implemented; it currently removes sources but not destinations)
