Items  
====================================   
name          | char  
price         | int  
weight        | dec  
description   | text  
condition     | char  
sold          | boolean  | default: false  


Tags  
===================================  
person     | char  
item       |  

Idol  
===================================
name       | char  
group      | char  

Sales  
===================================  
Email address     | nvarchar  
Shipping address  | varchar  
Total cost        | dec  
Shipped           | boolean  
Tracking code     | nvarchar


fks  
================================================================  
reserved      | uuid      | many to one items --> orders  
tags          | uuid      | many to one tags  --> items  

