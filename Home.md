Welcome to the askoheat wiki!

# Heat mode
The device supports several different heat mode, list in the priority applied:
1. Manual thermostat, not via electronic evaluation, independently regulates (and limits) the set temperature.
2. Analog input: 0-10 volt signal (switches power corresponding to input signal) Up to eight threshold values can be assigned to heating level and temperature.
3. Digital input: Heat pump request (switches to full power)
4. ASKOHEAT+ Push button: toggles emergency mode on / off (on switches to full power)
5. (Modbus) Heater Step 0-7 (switches power in 7 steps)
6. (Modbus) Load Setpoint Value: poitive 0-max. watt (ASKOHEAT switches the power automatically)
7. (Modbus) Feedin Value: Regulation use case "Power to Heat": Grid feed-in of produced (e.g. solar) energy (represented by negative values as feed-in values to the EVU) is reduced by thermal storage with the ASKOHEAT+ through automatic selection of the optimum power level. If the value is positive, the ASKOHEAT+ switches off automatically.
8. (HTTP-JSON) Control the ASKOHEAT+ via the Modbus registers using the JSON format
9. Electronic thermostat with individual setting possibility for each control input
10. Heating during low tariff period
11. Supports SMA Sunny Home Manager 2.0 via SEMP: If enabled the ASKOHEAT+ will connected automatically with the Sunny Home Manager and will be listed with its three heaters.

## Entity descriptions

## 5. Heater step entities
| Entity id | Description |
|----------|----------|
| askoheat_XXX_set_heater_step_value_enabled| enable/disable manually controlling the the heater steps of the askoheat device through `askoheat_XXX_set_heater_step` | 
| askoheat_XXX_set_heater_step| Manually define heater step level which should be used (1-7) |


## 6. Setpoint entities
| Entity id | Description |
|----------|----------|
| askoheat_XXX_load_setpoint_value_enabled| enable/disable manually controlling the askoheat device watt usage through (`askoheat_XXX_load_setpoint`). The device will calculate automatically the heater step level based on the provided watt. |
| askoheat_XXX_load_setpoint| Manually define the number of watt which should be consumed by the askoheat device (250-30000 watt) |


## 7. Feed-in entities
Entities used to control feed-in mode (7)
| Entity id | Description |
|----------|----------|
| askoheat_XXX_load_feedin_value_enabled| enable/disable the usage of energy fed back to the grid through `askoheat_XXX_load_feedin`| 
| askoheat_XXX_load_feedin_basic_energy_level | default energy level used when feed in mode is enabled (0-10'000 watt)|
| askoheat_XXX_load_feedin_or_setpoint_temp_limit | | 
| askoheat_XXX_auto_feedin| send continuously the power values to the askoheat device if turned on |
| askoheat_XXX_load_feedin | The actual value used to control heat up water. The device will automatically calculate the best heater step based on available energy. Negative values represent feed to grid which will be used for heating | 
| askoheat_XXX_auto_feedin_buffer | Number of watts used as "buffer" of the feed-in energy. Will be subtracted from the available feed-in to keep as buffer for other devices |
| askoheat_XXX_legio_settings_prefer_feedin_energy | Prefer feed-in energy to use for legionelly protection (only, if askoheat_XXX_load_feedin_value_enabled is not configured) |
| load_feedin_delay_seconds | Number of seconds the usage of feed-in energy should be delay (0-120) | 