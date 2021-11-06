(TINF20C, SWE I Praxisprojekt 2021/2021)

Project: 		OMLOX als PC-Dienst


Customer: 	Rentschler & Holder 
			Rotebühlplatz 41
			70178 Stuttgart
		

Supplier: 	Team 3 (Juliette Hild, Julia Bai, Samir Ahmetovic, Aaron Kupries, Aaron Weiss, Eric Höfert, Marcel König)
		


Version	Date	Author	Comment
0.1	07.09.2021		Created
0.1	18.10.2021	Marcel König	Goal
0.1	25.10.2021	Marcel König	Goal & Product Environment
0.1	30.10.2021	Marcel König	Use Cases, Other Product Characteristics
0.2	01.11.2021	Marcel König	Product Data, Overall revision
0.3	05.11.2021	Marcel König	Realize feedback
0.4	06.11.2021	Marcel König	Realize last feedback
			




## CONTENTS
> - 1.	Goal
> - 2.	Product Environment
> - 3.	Product Usage
> - 3.1.	Use Cases
> - 3.1.1.	<UC.001> “Add current PC-device to the OMLOX Hub”
> - 3.1.2.	<UC.002> “Remove current PC-Device of the OMLOX Hub”
> - 3.1.3.	<UC.003> “Get location of current PC-Device”
> - 3.1.4.	<UC.004> “Get location of other devices”
> - 3.1.5.	<UC.005> “View user documentation”
> - 4.	Product Data
> - 4.1.	/LD10/ “General data of a registered device”
> - 4.2.	/LD10/ “Current position of a registered device”
> - 4.3.	/LD10/ “Current position of the PC which is using the PC-Service”
> - 5.	Other Product Characteristics
> - 5.1.	System Environment
> - 6.	Figures
> - 7.	References	
 
# 1.	Goal

The goal of the project is the development of an OMLOX-Service for the transmission of the geographical and possibly postal position of the PC to an OMLOX hub. The service shall communicate using the OMLOX REST API or Websockets and run on Windows. In addition, the service shall provide the function to query the position of other devices via the OMLOX hub.
Setting up the service must be able in a user-friendly way.
The target audience of the project is everyone who need a unified interface for diverse geographic localization systems.

# 2.	Product Environment

The project can be used within industrial factories. Different devices communicate using different technologies. Therefore, collaboration between devices must be enabled via a uniform interface. The application supports them in the management of smart factories and offers itself as a solution for intelligent networking – especially in Industry 4.0. A system-relevant process is the position tracking of other devices via the OMLOX-Hub, as well as the transmission of the own position data to the OMLOX-Hub.

OMLOX is an open standard for precise real-time indoor locating systems. It enables various industries to use a single infrastructure with different applications from different providers. As the same infrastructure is used, it enables easy integration of different applications with the effect of lowering the Total Cost of Ownership (TCO). So OMLOX allows the combination of industrial software and hardware solutions in one common ecosystem [1].

Omlox also ensures that networks function smoothly and interoperably. This allows companies to easily network applications, such as production control systems, asset tracking, and navigation.
 
The OMLOX Hub is a central interface that establishes communication between various devices. As different technologies are used in different departments, it also enables easy interaction across multiple locating technologies such as RFID, 5G, BLE, WI-FI, and GPS [1].
Product Usage

The OMLOX PC Service offers the possibility to access the geographical and possibly postal position of other Devices for management purposes over a central OMLOX Hub. The position of the managing PC is also transferred to the OMLOX Hub and if needed retrievable for other devices. The following use cases shall be supported by the product.

## 2.1.	Use Cases

 
Figure 2: Use Case Diagram



### 2.1.1.	<UC.001> “Add current PC-device to the OMLOX Hub” 

Use Cases Objective:	User creates a new trackable in the OMLOX Hub. The new trackable is their currently used device
System Boundary:	Omlox PC-Service, Omlox Hub

Precondition:	User wants to add their current PC-device to the OMLOX-Hub
Postcondition on success:	A new trackable gets added to the OMLOX Hub. The new trackable is the currently used PC-device
Involved Users	Each user of Omlox Hub that uses the PC-Service
Triggering Event:	When user has not added their PC-device to the OMLOX Hub yet

### 2.1.2.	<UC.002> “Remove current PC-Device of the OMLOX Hub”

Use Case's Objective	A trackable gets deleted from the OMLOX Hub. The deleted trackable is the used PC-device
System Boundary	Omlox PC-Service, Omlox Hub

Precondition	User wants to remove their current PC-device from the OMLOX Hub
Postcondition on success	A trackable gets deleted from the OMLOX Hub
Involved Users	Each user of Omlox Hub that uses the PC-Service
Triggering Event	When user has the need to remove their PC-device from the OMLOX Hub

### 2.1.3.	<UC.003> “Get location of current PC-Device”

Use Case's Objective	Getting the data of the location of the current used PC-device
System Boundary	Omlox PC-Service, Omlox Hub, Google Maps

Precondition	User needs to see the current location of their PC-device
Postcondition on success	The relevant data is displayed completely and correctly
Triggering Event	When user has the need to get the location data of their current used PC-device
Use Case's Objective	Getting the data of the location of the current used PC-device

### 2.1.4.	<UC.004> “Get location of other devices”

Use Case's Objective	Getting the data of the location of a device from the Omlox Hub
System Boundary	Omlox PC-Service, Omlox Hub, Google Maps
Precondition	User needs to see the current location of other devices registered in the Omlox Hub
Postcondition on success	The relevant data is displayed completely and correctly
Involved Users	Each user of Omlox Hub that uses the PC-Service
Triggering Event	When user has the need to see the location data of another device in the Omlox Hub

### 2.1.5.	<UC.005> “View user documentation”

Use Case's Objective	After getting the Omlox PC-Service, users have access to user documentation for the Omlox PC-Service
System Boundary	Omlox PC-Service, Omlox Hub
Precondition	User wants to see how a specific function works
Postcondition on success	The chosen user documentation is displayed completely and correctly
Involved Users	Each user of Omlox Hub that uses the PC-Service
Triggering Event	When the user has the need to view the user documentation for specific functions or for all available functions

# 3.	Product Data 

## 3.1.	/LD10/ “General data of a registered device”
The service stores general information about the registered devices:
-	Name
-	ID

## 3.2.	/LD10/ “Current position of a registered device”
The service is working with the geographical and if given postal position of the various registered devices. The data is transmitted by each device itself to the OMLOX-Hub.
The data will be collected in form of coordinates, so in form of latitude and longitude.

## 3.3.	/LD10/ “Current position of the PC which is using the PC-Service”
The service is working with the geographical and if given postal position of the PCs using the PC-Service. The data is transmitted by the PC itself to the OMLOX-Hub.
The data will be collected in form of coordinates, so in form of latitude and longitude.

# 4.	Other Product Characteristics

This section describes the already known non-functional requirements for the product.
The products shall be able to be set up by the user in a user-friendly way to make it also accessible for untrained target groups. There should also be an online user documentation to ensure smooth work with the product. The MIT license that comes with it allows a further development in the future. In addition, an experience report will provide information about the Omlox testbed.

## 4.1.	System Environment

The Condition for the development of the backend are a MS-Windows development environment and the programming language C#. The PC-Service shall communicate with Websockets and via the OMLOX-REST-API. The coding environment is MS Visual Studio. The used framework will be the MS .NET-Framework 4.7.2. The GUI (Graphic user interface) will be created with Windows Forms.



# 5.	Figures

Figure 2: Use Case Diagram 	5

# 6.	References

[1] 	"Omlox," [Online]. Available: https://omlox.com/technology. [Accessed 24 10 2021].



