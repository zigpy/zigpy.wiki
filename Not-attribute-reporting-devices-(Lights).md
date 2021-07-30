By Zigbee standard shall light reporting attribute changes to the coordinator and controllers (remotes) is only sending commands to its bonded group and the coordinator can catching the commands from the controllers and the status changes from the lights in the group = full control of wot is happening in the system.

Some vendors is doing it oposit then have using one old SDK from ATMEL that was doing it in Zigbee version 1.X.

Philips HUE have moving away from ATMEL but have implanting the same "bug" in there new devices with Silabs EFR32MG chips.

And worse is that GLEDOPTO_CO_LTD and MUELLER_LICHT_INT have implanting the same future (how did they getting there products Zigbee certificated ???).

ZHA is pulling the status from this devices but is not so fast as "native" attribute reporting in Zigbee.