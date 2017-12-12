API请求方法与功能定义

请求方法

URI/URL

功能

用户接口

 	 
POST

/api/login

用户登录，用户认证

GET

/api/user/<user_id>

获取用户的详细信息

PUT

/api/user/<user_id>

更改用户的详细信息

设备接口

 	 
GET

/api/devices

获取所有设备列表

POST

/api/devices

添加一个新的设备

GET

/api/device/<device_id>

获取设备的详细信息

PUT

/api/device/<device_id>

更改设备的详细信息

DELETE

/api/device/<device_id>

删除设备

传感器接口

 	 
GET

/api/sensors/<device_id>

获取指定设备下的所有传感器

POST

/api/sensors/<device_id>

在指定设备下添加一个新的传感器

GET

/api/sensor/<sensor_id>

获取传感器的详细信息

PUT

/api/sensor/<sensor_id>

更改传感器的详细信息

DELETE

/api/sensor/<sensor_id>

删除传感器

数据点接口

 	 
GET

/api/datapoints/<sensor_id>

获取指定传感器的数据点（多个）

POST

/api/ datapoints/<sensor_id>

为指定传感器创建数据点（多个）

GET

/api/datapoint/<sensor_id>

获取指定传感器的最新数据

POST

/api/datapoint/<sensor_id>

为指定传感器创建单个数据点

DELETE

/api/datapoint/<dp_id>

删除数据点（保留，暂不用）