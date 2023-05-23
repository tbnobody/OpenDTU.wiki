### Q: After a firmwware update some new features do not appear in the web interface

A: Make sure you reloaded the webinterface after the firmware update. This can be achieved, depending on your browser, by pressing either F5, CTRL+F5 or just by clicking on the reload button.

***

### Q: A set up inverter does not appear in the live view

A: Double check whether the inverter type in **Settings** --> **Inverter** reflects your type or if it's unknown. If it's unknown it will not appear in the live view and you most likely inserted a invalid serial number.

***

### Q: Is it possible to reset the yield total value?

A: The yield total value comes directly out of the inverter. (Currently) there is no way to reset or change this value. Please consider it as the total kilometer counter in a car. On the other hand it's possible to add a yield offset to each inverter. This can be set up in the inverter properties (**Settings** --> **Inverters** --> **Click on the pen icon**)

***

### Q: OpenDTU shows wrong/unrealistic or just missing values

A: This is most likely the case because two DTUs are querying the same inverter. This is a not supported behavior and can lead to unexpected effects. Only one DTU is allowed to query a specific inverter.

Please also see [#831](/tbnobody/OpenDTU/issues/831), [#727](/tbnobody/OpenDTU/issues/727)

***

### Q: With HMS-2000 the reactive power shows unrealistic value 6.553,5

A: This seems to be a issue with inverter Firmware 1.0.14. It contains a calculation mistake. 

Reactive power seems to scale incorrectly / be calculated incorrectly and runs up with increasing power at sunrise from 0 to 0xFFFF and remains there, which can be observed at slow sunrise and sunset again (only in the very low watt range). Since the PF is calculated from P and Q and Q is insanely high, this results in a PF of almost 0.

Please also see [#926](/tbnobody/OpenDTU/issues/926)

***

### Q: OpenDTU does not build: "error: 'bad_alloc' was not declared in this scope"

A: The exact reason is not known. But it helps to delete the `~/.platformio/` folder.

Please also see [#719](/tbnobody/OpenDTU/issues/719)