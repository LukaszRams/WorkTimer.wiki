# WorkTimer - instructions for creating a plug-in
### In this manual you will find:

1. General information about plug-ins
2. Information on how to add a plug-in
3. Plug-in skeleton
4. Additional information on plug-ins
5. Questions and answers
6. Problems and solutions

### 1. General information about plug-ins
*The WorkTimer application is based on plug-ins. Some of them are built in the application (it is not recommended to modify them), others can be optionally added, changed, deleted or created. The main feature of plug-ins is that they are user distinguishable. This means that if you add a plug-in for a user, it will also be available for the administrator, but if you add a new plug-in for the administrator, the user will not see it.  Therefore, when modifying a set of plug-ins, remember that the administrator has the access attribute of both the administrator and the user, and the user has the access attribute of only the user*

### 2. Information on how to add a plug-in
The following shows the paths of the plugin deployment
```
applications
│
└─── plugins
    │
    └─── builtin
    │   │
    │   └─── admin
    │   │
    │   └─── user
    │
    └─── installed
        │
        └─── admin
        │   │ test_plugin.py
        │   │ ui_plugin_test.py
        │
        └─── user
```

There are two folders in the **plugins** folder:

- *builtin*- for developers only

- *installed* - for users

Each of these folders has sub-folders:

- *admin* - for plug-ins that are to be accessed by the administrator user

- *user* - for plug-ins that should be accessible to any user

If you want to add a new plug-in its code should be placed in the path **installed/user_or_admin**, depending on for whom it should be available.

Each plugin should consist of:

- *test_plugin.py* (where test is the name of the plugin) - a unique file, required, contains the logic of how the plugin works

- *ui_plugin_test.py* (where test is the name of the plug-in) - a file containing a dialog of the plug-in (the dialog can also be in test_plugin.py), it can be used by many plug-ins

**In creating plugin files, one of the basic rules is that all files marked as xxxx_plugin.py are plugin main files and must contain plugin template, otherwise the application will not work properly.**


### 3. Plug-in skeleton
```
from PyQt5.QtWidgets import QDialog
import logging
from PyQt5.QtGui import QCloseEvent

from path_to_ui import ui_name  # import plugin window


class Plugin(QDialog):
    DISPLAY_NAME = "This text is displayed as the name of the setting"
    DESCRIPTION = "This text is displayed as a label when hovering over a setting name in the menu"
    INSTRUCTION = "Text to be displayed after using the dialog's help button"

    def __init__(self, parent):
        """
        In this function, initialise the dialog and connect the necessary slots
        """
        super().__init__()
        self.parent = parent
        self.ui = ui_name()  # use plugin window name
        self.ui.setupUi(self)


    def slot_back(self):  # You should have button back connected to this slot
        """
        Classic operation of the back button
        :return:
        """
        logging.debug("Back button clicked")
        self.parent.show()
        self.hide()

    def closeEvent(self, a0: QCloseEvent) -> None:  # If you try to close the dialog, you goes to parent window
        """
        Close dialog and show parent
        :param a0:
        :return:
        """
        logging.info("Close event")
        self.parent.show()
        self.hide()
    
    # Here should be the logic behind the plug-in

```
### 4. Additional information on plug-ins

- All plug-in windows should be of type **QDialog**.
### 5. Questions and answers
### 6. Problems and solutions