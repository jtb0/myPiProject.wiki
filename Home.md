Welcome to the myPiProject wiki!

## Getting the Danfoss LC 13 working with OpenHAB2 
`        Frame label="Z-Wave Thermostat" {
			Text item=zwave_device_6ca2d574_node2_battery_level icon="battery"
			Setpoint item=zwave_device_6ca2d574_node2_thermostat_setpoint_heating
			Setpoint item=Soll_Thermostat_Wohnzimmer minValue=4 maxValue=30 step=1 icon="temperature"
		}
`