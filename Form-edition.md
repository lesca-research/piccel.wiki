# Edit a master form

Select a sheet by clicking on its tab at the bottom then click on the button "Edit Form". 

A form cannot only be opened if:
* the user has role higher than or equal to MANAGER
* there are no pending live forms for the associated sheet and any user
* the form is not being edited by another user

Once opened, a tracking version of the form is automatically saved, whose name is like `<date>_<user>` 

Clicking on the "Save" button will save and overwrite the sheet's master form.

Clicking on the "Open" button will allow to load a previous version of the master form. To actually use a loaded version as the master form, it must be saved by clicking on the "Save button".

Clicking on the "Export" button will save an uncrypted version of the form to a file. Note that any subsequent modification to the currently opened form will not be saved automatically to the exported file (use Export again).

Clicking on the "Preview mode" button will toggle a read-only mode where the form is rendered as shown in data capture. The form can still be navigated by clicking on the tree view. 

Clicking on the "Test" button will open a new tab where the form can be tested as used in data capture. Submitting this form will test data submission to the current sheet but these test data will not be saved.

Clicking on the "Close" button will ask for a confirmation if there any unsaved changed. A confirmation is also requested before closing the application. 
 