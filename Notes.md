Using eventbrite for events (eventbrite.py)
Currently pulls categories (and count) and events in a radius(mi/km) of a city.
    * Stores in a firebase database:


```{```
    ```"name_of_event": {```

                        ```"name": ```
                          ```...```
    ```},```
    ```"name_of_event": {```

                        ```"name": ```
                          ```...```
    ```},```
```}```

Users:

Stored on register and saved in the db under their uid (firebase.auth().currentUser.uid)
saves nothing meaningful except firstName **: TODO :** Save register time, last login, maybe implement interval check to see if user is still in auth base
Save questions right after register **TODO**


