# YouBot Setup


# FAQ

* **Whenever I attempt to start an application that requires the YouBot's motors, I get an error message saying "EtherCAT Slave/Master already running.**

> This means that a previous application did not terminate correctly, and thus is stopping you from starting any application that uses the EtherCAT channel.
Solution is found, will be typed up later.

* **When I start up the JoyPad application from the YouBot, the YouBot starts moving weirdly and I cannot control with the GamePad.**

> The JoyPad gamepad was set to XControl rather than DirectControl (Slider button at the back of the controller). Set it to D and kill/restart the application.