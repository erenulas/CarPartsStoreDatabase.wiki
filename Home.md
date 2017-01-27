## Introduction
It's the database of a car parts store. This store is like an intermediary between the suppliers and the buyers. In this system, customers must be registered in the system in order to submit their orders or to look at the products that are exists on the system.  This database stores data about car parts, brands and models of the cars that these parts are compatible with. It also have data about the suppliers of the parts, and their addresses. Data regarding to customers and their address will also be kept in the system.

## Data and Requirements Analysis
In this system, customers must have a membership in order to submit their orders through the system, and each customer must be registered in the system with their unique e-mail address, and they should have a password to access their accounts in a secure way. A unique identifier is assigned to each user. 

Each customer has a first name and a last name. They have their phone number, birth date, and gender registered in the system. Age of each customer can be calculated from their birth dates. Address of each customer must also be recorded in the system, and each customer must have exactly one address. Address for each customer consists of region, city, country, post code. It also includes an address line to store some additional information (such as street name etc.). Country can be set to Turkey by default. Each address belongs to only one user with a specific address id. It is not compulsory to have a phone number for the customers.

In this store, information regarding to suppliers is also kept. Each supplier has a firm name, e-mail address, phone number. Address of each supplier must also be recorded, and each supplier must have exactly one address.  Each supplier address consists of the same elements as the customer address, and those are region, city, country, post code, and an address line. Each address belongs to only one supplier with a specific address id. 
	
Each supplier can have multiple car parts. However, a car part is manufactured by only one supplier.

In this store each car part has a specific ID. It also has a name, a price which is paid when the store buys the part from the supplier. It also has another price which is paid when a customer buys it from the store. Each part has a supplier, and a car model that the part is compatible with. 
	
A car model can be compatible with many parts. However, each car part works only for one car model.
	
Each car model has an identifier. The year that the car is manufactured, and its model are also kept. Store does not have any parts for the cars that are manufactured before 1991. 
	
Each car model has exactly one car brand, and each car brand might have many car models. Each car brand has a name and an identifier.
	
Each order which is submitted by a customer has a unique identifier, a date of the order, and a total amount. A default value of zero can be assigned to total amount. Each order must have at least one car part in it, and a quantity value must be kept for each part as well, and quantity can be 1 by default. Each order is given by exactly one customer, and each customer might have multiple orders. 
	
Total amount of the order can be calculated by using price and quantity values of the parts that are in the order.

## ER Diagram

![ER Diagram](https://cloud.githubusercontent.com/assets/9090535/22356852/0965a4ec-e43d-11e6-87cc-09eb17a0dafd.jpg)

