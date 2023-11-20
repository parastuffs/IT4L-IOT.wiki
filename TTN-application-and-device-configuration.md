### Create an application
This application will serve as your project dashboard.

1. In the `Applications` tab of the general dashboard, click the `+ Create application` button.
2. The `Application ID` can be whatever you want (no spaces), as long as it's unique within the account. 
3. Give your application a name that is more human readable in the `Application name` field.
4. Give it a short description for easy reference.

### Register an end device
Now register an end device, i.e. your micro-controller, to the application you just created.

1. Select `Enter end device specifics manually` as `Input method`.
2. `Frequency plan`: `Europe 863-870 MHz (SF9 for RX2 - recommanded)`
3. `LoRaWAN version`: `LoRaWAN specification 1.0.2`
4. `Regional Parameters version`: `RP001 Regional Parameters 1.0.2`
5. `JoinEUI`: `00 00 00 00 00 00 00 00`
6. `DevEUI`: Click on `Generate` to create an ID.
7. `AppKey`: Click on `Generate` to create a key.
8. You can modify the `End device ID` or leave it as-is.
