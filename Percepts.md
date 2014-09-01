Agents can perceive the following (depending in their type):

### Available to all units
* **base(X, Y, Start, Region)**: *(X,Y)* indicates a good position for building a base. *Start* is true if this location is a starting position for a team. *Region* indicates the area this base is spanning.
* **enemy(Type, Id, X, Y)**: An enemy of *Type* and *Id* is perceived at *(X,Y)*.
* **friendly(Name, Type, Id, X, Y)**: A friendly unit called *Name* is perceived at *(X,Y)*.
* **gameStart**: Present once the games is started.
* **id(Name)**: The units own *Name*.
* **idle**: Is present if the unit is not doing anything.
* **map(Width, Height)**: The dimensions of the map.
* **position(X, Y)**: The units current position.

### Buildings

* **constructing**: Is present if the unit is constructing something.
* **gas(Quantity)**: *Quantity* is the amount of gas available (i.e. gathered but not used).
* **minerals(Quantity)**: *Quantity* is the amount of minerals available (i.e. gathered but not used).
* **queue(Size)**: Present on buildings that can construct units. *Size* indicates the number of units currently in queue for production.
* **supply(Current, Max)**: The *Current* and *Maximum* supplies.
* **totalRes(Minerals, TotalMinerals, Gas, TotalGas, SuppliesUsed, MaxSupplies)**: Contains both the current amount of minerals and gas, and the total cummulated amount, together with the amount of supplies available.

### Units

* **attacking(AttackerId, TargetId)**: *AttackerId* is attacking *TargetId*.

### Workers

* **gas(Quantity)**: *Quantity* is the amount of gas available (i.e. gathered but not used).
* **gathering(Type)**: Is present if the unit is gathering minerals or gas. *Type* indicates which.
* **minerals(Quantity)**: *Quantity* is the amount of minerals available (i.e. gathered but not used).

### Specific units

#### Command Center

* **idleWorker(Id)**: Is perceived by the command center. Indicates the *Id* of idle workers.

#### Marine

* **stimmed**: Marines can perceive this, if they have used their *stim* ability.
