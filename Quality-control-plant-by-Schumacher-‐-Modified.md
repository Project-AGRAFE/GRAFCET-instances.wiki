[Original specification of the control part](https://github.com/Project-AGRAFE/GRAFCET-instances/wiki/Quality-control-plant-by-Schumacher) was modified, to test the verification approaches of static analysis and model checking. 
The referenced GRAFCET model instances as .grafcet files can be found [here](https://github.com/Project-AGRAFE/GRAFCET-instances/tree/main/qualityControlPlantSchumacherFaulty).

## plant_faultyCondition1  
- Modification: Description: t307 changed to ... K3 == 0  
- Violated requirements:  
	- 301 cannot be reached because t307 never fires  
	- Station cannot finished  
	- Component does not leave the system  
	- Station(s) cannot be executed again and again  
	- Deadlock  
- Result static analysis:  
	- Unreachable steps  
	- Transition that cannot fire  
## plant_faultyAction2  
- Modification: Action on s306 in K3 := K3 + 0  
- Violated requirements:  
	- 301 is not reachable because t307 never fires  
	- Station cannot finished  
	- Component does not leave the system  
	- Station(s) cannot be executed again and again  
	- Deadlock  
	- Test is only carried out once  
- Result static analysis:  
	- Unreachable steps  
	- Transition that cannot fire  
## plant_faultyAction3  
- Modification: Action on s306 in K3 := K3 + 3  
- Violated requirements:  
	- 301 is not reachable because t307 never fires  
	- Station cannot finished   
	- Component does not leave the system  
	- Station(s) cannot be executed again and again  
	- Deadlock  
	- Test is only carried out once  
- Results static analysis:  
	- Value range K3 different than expected ([3, 7] at t307)  
	- Violation of liveliness requirements is not detected by over-approximation  
## plant_faultyAction4  
- Modification: Action on s306 in K2 := K3 + 1  
- Violated requirements:  
	- Possible conflict when writing to K2 (in action at s203 and s306)  
	- If the component is not pressed into the slide in G2 as intended (left branch in G2), it is possible that less than three checks are performed.  
	- 301 cannot be reached because t307 never fires  
	- Station cannot finished  
	- Component does not leave the system  
	- Station(s) cannot be executed repeatedly  
	- Deadlock  
	- Test is only carried out once  
- Results static analysis:  
	- Unreachable steps  
	- Transition t307 never fires  
	- Write conflict detected  
	- Requirement that loop in G2 is may run through 3 times in the case of an error cannot be detected  
## plant_faultyAction5  
- Modification: Action to s306 in K3 := k3 - 1  
- Violated requirements:  
	- 301 cannot be reached because t307 never fires  
	- Station cannot finished  
	- Component does not leave the system  
	- Station(s) cannot be executed again and again  
	- Deadlock  
	- Test is only carried out once 
- Results static analysis:
	- Transition t307 never fires  
	- Unreachable steps  
	- Interval K3 at several steps [-Inf, ...]  
## plant_faultyMissingArc6  
- Modification: Arc s513 - t515 removed  
- Violated requirements:  
	- (depending on the interpretation of ambiguity) syntactic error, as resulting source transition can activate enclosed partial Grafcet.  
	- Table can rotate while station 5 is working  
	- (Source transition can always generate marks; not here, as transition condition is _true_)  
- Results static analysis:  
	- The resulting source transition results in an interval of K5 of [... , +Inf]  
	- G5 appears twice in the hierarchy graph because another dependency is generated via the source transition.  
## plant_faultyMissingArc7  
- Modification: Arc t513 - s513 removed  
- Violated requirements:  
	- In the event of a broken part: 513 is not reachable as there is no incoming active connection  
	- Station cannot finished  
	- Component does not leave the system  
	- Station(s) cannot be executed again and again  
	- Deadlock  
	- Broken part is not sorted out  
- Result:  
	- Unreachable step 513  
## plant_faultyParallel8  
- Modification: Remove t202--s203, s202--t206, t206, t206--s201 and add parallel sequence (PS), t202-PS, PS--203, PS--201  
- Violated requirements:  
	- Conflict when writing k2 via actions at s201 and s203  
	- If pressing the component into the carriage is successful, t202 will never switch; Deadlock  
	- If the component is not pressed into the carriage, the station is terminated immediately  
	- Failure is not detected as intended, resulting in damage to the system
- Results static analysis:  
	- Write conflict on action at s201 and s203  
	- (The fact that the fault is not acknowledged is not detected by over-approximation)  
## plant_faultyArc9  
- Modification: Deletion of active connection s704--t709 and addition of active connection s703-t709  
- Violated requirements:  
	- resulting alternative branch is not exclusive  
	- Handling7 and Lieareinheit7 are activated simultaneously (requirement implicitly contained in the specification of the step chain)  
- Results static analysis:  
	- Alternative branch is not exclusive  
	- Handling7 is [0, 1] if linear unitPre7 := 1  
## pant_faultyAction10  
- Modification: Move continuous action “StartTeller” (G0) to s17  
- Violated requirements:  
	- Table rotates while stations 2, 3, 5, 6, 7 are active  
- Results static analysis:  
	- s17 concurrent to s12, s13, s14, s15, s16
	- (which means that the table turns while G1-G7 are active)  
## plant_faultyAction11  
- Modification: Set action at s105 to := 0 and action at s109 to := 1  
- Violated requirements:  
	- Sequence to move the pick and place unit is not adhered to  
- Results static analysis:  
	- Not verifiable