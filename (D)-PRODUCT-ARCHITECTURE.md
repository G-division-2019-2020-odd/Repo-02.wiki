# Clustering of subsystem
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

|Heating and Temperature controlling unit|Transfer|Storage and Holding unit|Wrapping unit|Notification and Dispensing unit|
|----------------------------------------|--------|------------------------|-------------|------------------------------------|
||MATERIAL|0|1|1|
||DATA|1|1|1|
||ENERGY|1|1|1|
||SPATIAL ARRANGEMENT|0|1|1|

|Wrapping unit|Transfer|Heating and Temperature controlling unit|Storage and Holding unit|Notification and Dispensing unit|
|-------------|--------|----------------------------------------|-------------|-----------------------------------------------|
||MATERIAL|1|0|1|
||DATA|1|0|1|
||ENERGY|1|1|1|
||SPATIAL ARRANGEMENT|1|0|1|

|Notification and Dispensing unit|Transfer|Heating and Temperature controlling unit|Wrapping unit|Storage and Holding unit|
|--------------------------------|--------|----------------------------------------|-------------|----------------------------|
||MATERIAL|0|1|0|
||DATA|1|1|0|
||ENERGY|1|1|1|
||SPATIAL ARRANGEMENT|0|1|1|

