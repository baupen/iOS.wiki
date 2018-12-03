Shows the details of an issue and provides a way to edit them or review the issue. Displayed when creating, editing, or reviewing an issue, with slight variations between those use cases.

## Components

### Overview

Displays some basic details of the issue: the status, number, mark status, and whether or not it was recorded in client mode.

### Picture

If the issue doesn't have a picture set, displays the camera feed and allows you to take a picture or choose one from your library. If there's already a picture, allows you to remove it or mark it up, opening the markup view.

### Craftsman

Displays and—if applicable–allows you to select the craftsman responsible for the issue, optionally filtering down by function before choosing a specific entity.

### Description

Displays and—if applicable—allows you to edit the description of the issue. If editable, also displays a short list of relevant suggestions for descriptions the user might want, in order to minimize typing effort.

### Status

Displays the current status of the issue in detail, i.e. what happened and who caused the change.

### Actions

If the issue hasn't been registered yet, shows a button to delete the issue. Otherwise, displays a description of actions the user can take to change the status, as well as buttons to enact those changes.

## Further Development Ideas

- Synchronize the description suggestions with the server. (They're currently only stored locally.)