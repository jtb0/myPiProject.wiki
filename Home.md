Welcome to the myPiProject wiki!
demo.sitemap:
## Getting the Danfoss LC 13 working with OpenHAB2 
`        Frame label="Z-Wave Thermostat" {
			Text item=zwave_device_6ca2d574_node2_battery_level icon="battery"
			Setpoint item=zwave_device_6ca2d574_node2_thermostat_setpoint_heating
			Setpoint item=Soll_Thermostat_Wohnzimmer minValue=4 maxValue=30 step=1 icon="temperature"
		}
`
danfoss.items:

`
Number	batt_Thermostat "Thermostat Room [%d %%]"	<sewerage>	{ zwave="2:0:command=battery,refresh_interval=3600" }
Number 	Soll_Thermostat_Wohnzimmer "Solltemperatur Wohnzimmer [%.1f °C]" {channel="zwave:device:6ca2d574:node2:thermostat_setpoint_heating" }
Number zwave_device_6ca2d574_node2_thermostat_setpoint_heating "Solltemperatur Wohnzimmer [%.1f °C]"
`