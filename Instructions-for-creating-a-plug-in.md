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

To be continued

### 3. Plug-in skeleton
### 4. Additional information on plug-ins
### 5. Questions and answers
### 6. Problems and solutions