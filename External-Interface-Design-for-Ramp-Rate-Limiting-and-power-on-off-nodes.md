Forum discussion link :http://community.pbspro.org/t/external-design-document-for-pp-824-cray-ramp-rate-limiting/693

**Interface design:**

**Interface 1**: Changes to Power hook.
Change control: Stable
Synopsis: Power hook PBS_power
Details: Enabling/disabling pbshook PBS_power will enable/disable power management feature.
Through qmgr changing hook attribute "enabled" would enable or disable the hook and power management feature.
This hook will use server periodic event to ramp up/down and power on/off nodes.

***

Example:

__qmgr -c "s pbshook PBS_power enabled=true"__
__qmgr -c "s pbshook PBS_power enabled=false"__
This change overrides existing way to enable power feature i.e. setting server attribute power_provisioning.
Server attribute power_provisioning is now read-only and gets enabled or disabled when power hook is enabled or disabled.

| Parameter Name      | Default Value |                          Description                                   |
| ------------------- | ------------- |------------------------------------------------------------------------|
| max_concurrent_nodes|	      5	      | Defines how many nodes can be power on/off or ramped up/down at a time.
|                     |               | For ramp rate, while stepping up or down sleep states, hook will sleep X 
|                     |               | seconds (where 1<=X<=10) between each level of sleep state.
|                     |               | If a node supports 5 levels of sleep states, in worst case scenario hook
|                     |               | can wait for 50 seconds for single node. So while increasing the value of
|                     |               | this attribute one should also consider increasing the PBS_Power hook
|                     |               | frequency and alarm time so that hook instances do not overlap or timeout.
------------------------------------------------------------------------------------------------------------------

 