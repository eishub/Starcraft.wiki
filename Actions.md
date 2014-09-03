Agents have the following actions available (depending on their type). Note that any agent can attempt to execute the actions below. The BWEIS interface however only forwards actions to BWAPI if they can be executed.

### All units
* **use(TechId)**: Uses ability *TechId*.
* **use(TechId, TargetId)**: Uses ability *TechId* on *TargetId*.
* **use(TechId, X, Y)**: Uses ability *TechId* on location *(X,Y)*.

### Buildings
* **train(Type)**: Trains a unit of *Type*.

### Units (including flying buildings)
* **move(X, Y)**: Moves to *(X,Y)*.

### Offensive units 
* **attack(TargetId)**: Attacks the target identified by *TargetId*.
* **attack(X,Y)**: Moves to *(X,Y)* and attacks enemies detected while moving.  

### Workers
* **build(Type, X, Y)**: Builds building of *Type* at *(X,Y)*.
* **gather(Id)**: Gathers resources identified by *Id*. 