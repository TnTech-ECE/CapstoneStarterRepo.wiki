## Signoff Tips

### 3rd Party Buildable

Every signoff must be include a schematic which is detailed to the point that it could be given to a 3rd party which was otherwise unfamiliar with the project for assembly. 

For detail design to be considered complete, the set of schematics must fully allow the project to be implemented. If any piece of the system is not yet 3rd party buildable, then the detail design is not yet complete.

### Power Systems

1. The current on the load side of a voltage regulator or switching power supply is not equal to the current on the supply side.

2. Summing the current draw of components does not give the current requirement for a power supply.

3. Worst case current consumption should be used to analyze the power consumption of devices. 
   - Exceptions can be made if a mitigation plan is in place for ensuring that max consumption does not occur. (ie. guaranteeing that a device is in standby mode for a given percent of on time.)

4. Power systems must be analyzed to verify that they can supply the necessary currents and voltages while maintaining a ripple current that is acceptable for all connected subsystems (otherwise, you will have power brown out!) 

5. Power systems often require filters to reduce ripple. 

6. Typically, it is best to use spice simulations to analyze power circuits to show that the current draw, voltage supply, and ripple are all within spec.
