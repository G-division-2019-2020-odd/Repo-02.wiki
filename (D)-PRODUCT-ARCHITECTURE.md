# Clustering of subsystem
![subsystem](https://github.com/G-division-2019-2020-odd/Repo-02/blob/master/subsystems.png)
# Subsystems list
1. Storage and Holding unit
2. Heating and Temperature controlling unit
3. Wrapping unit
4. Notification and Dispensing unit

# INTERACTIONS BETWEEN THE SUBSYSTEMS
|Storage and Holding unit|Transfer|Heating and Temperature controlling unit|Wrapping unit|Notification and Dispensing unit|
|------------------------|--------|----------------------------------------|-------------|------------------------------------|
||MATERIAL|1|1|0|
||DATA|1|1|0|
||ENERGY|1|1|1|
||SPATIAL ARRANGEMENT|1|0|1|

Justification:
From storage plastic wrap is passed to heating and wrapping. It will share its space with Heating and Dispensing units.

|Heating and Temperature controlling unit|Transfer|Storage and Holding unit|Wrapping unit|Notification and Dispensing unit|
|----------------------------------------|--------|------------------------|-------------|------------------------------------|
||MATERIAL|0|1|1|
||DATA|1|1|1|
||ENERGY|1|1|1|
||SPATIAL ARRANGEMENT|0|1|1|

Justification:
After heating and wrapping item will move towards dispensing unit. It shares space with dispenser and wrapping unit. 

|Wrapping unit|Transfer|Heating and Temperature controlling unit|Storage and Holding unit|Notification and Dispensing unit|
|-------------|--------|----------------------------------------|-------------|-----------------------------------------------|
||MATERIAL|1|0|1|
||DATA|1|0|1|
||ENERGY|1|1|1|
||SPATIAL ARRANGEMENT|1|0|1|

Justification:
After shrink wrapping is done item will directly moves to dispensing unit. Space is shared with temperature controller and notifiers.

|Notification and Dispensing unit|Transfer|Heating and Temperature controlling unit|Wrapping unit|Storage and Holding unit|
|--------------------------------|--------|----------------------------------------|-------------|----------------------------|
||MATERIAL|0|1|0|
||DATA|1|1|0|
||ENERGY|1|1|1|
||SPATIAL ARRANGEMENT|0|1|1|

Justification:
After completing the process the machine will notify and will dispense the wrapped item. Space of notifying unit is shared with wrapping and storage sub-systems.

