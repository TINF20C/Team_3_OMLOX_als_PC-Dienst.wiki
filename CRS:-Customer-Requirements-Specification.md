Customer Requirements Specification

(Lastenheft)

(TINF20C, SWE I Praxisprojekt 2021/2021)

Project: 		OMLOX als PC-Dienst


Customer: 	Rentschler & Holder 
			Rotebühlplatz 41
			70178 Stuttgart
		

Supplier: 	Team 3 (Juliette Hild, Julia Bai, Samir Ahmetovic, Aaron Kupries, Aaron Weiss, Eric Höfert, Marcel König)
		


Version	Date	Author	Comment
0.1	07.09.2021		Created
0.2	18.10.2021	Marcel König	Goal
0.3	25.10.2021	Marcel König	Goal & Product Environment
0.4	30.10.2021	Marcel König	Use Cases, Other Product Characteristics
0.5	01.11.2021	Marcel König	Product Data, Overall revision
			
			
			



Offene Punkte
-	(The Service shall be tested in a functional OMLOX infrastructure which will be provided after contacting Matthias Jöst the Head of the OMLOX working group.) --- Wo?
CONTENTS
1.	Goal	3
2.	Product Environment	4
3.	Product Usage	5
3.1.	Use Cases	5
3.1.1.	<UC.001> “Get Location of current PC-Device”	5
3.1.2.	<UC.002> “Get Location of other devices”	6
3.1.3.	<UC.003> “View user documentation”	6
4.	Product Data	7
4.1.	/LD10/ “General data of a registered device”	7
4.2.	/LD10/ “Current position of a registered device”	7
4.3.	/LD10/ “Current position of the PC which is using the PC-Service”	7
5.	Other Product Characteristics	8
5.1.	System Environment	8
6.	Figures	9
7.	References	10
 
1.	Goal

The goal of the project is the development of an OMLOX-Service for the transmission of the geographical and possibly postal position of the PC to an OMLOX hub. The service shall communicate using the OMLOX REST API or Websockets and run on Windows. In addition, the service shall provide the functions to query the position of other devices via the OMLOX hub.
The service must be able to be set up on the host system in a user-friendly way.
The target audience of the project is people who need a unified interface for different geographic localization systems.

2.	Product Environment

The project can be used within industrial factories. The application supports them in the management of smart factories and offers itself as a solution for intelligent networking – especially in Industry 4.0. A system-relevant process is the position tracking of other devices via the OMLOX-Hub, as well as the transmission of the own position data to the OMLOX-Hub.

OMLOX is an open standard for precise real-time indoor locating systems. It enables various industries to use a single infrastructure with different applications from different providers. As the same infrastructure is used, it enables easy integration of different applications with the effect of lowering the Total Cost of Ownership (TCO). OMLOX allows the combination of industrial software and hardware solutions in one common ecosystem [1].

Omlox also ensures that networks function smoothly and interoperably. This allows companies to easily network applications, such as production control systems, asset tracking, and navigation.
 
The OMLOX Hub is a central interface that establishes communication between various devices. As different technologies are used in different departments, it enables easy interaction across multiple locating technologies such as RFID, 5G, BLE, WI-FI, and GPS [1].


 
Figure 1 : General concept of Omlox
3.	Product Usage

The OMLOX PC Service offers the possibility to access the geographical and possibly postal position of other Devices for management purposes over a central OMLOX Hub. The position of the managing PC is also transferred to the OMLOX Hub and if needed retrievable for other devices. The following use cases shall be supported by the product.

3.1.	Use Cases

 
Figure 2: Use Case Diagram






3.1.1.	<UC.001> “Get Location of current PC-Device” 

Use Cases Objective:	User needs to access the location of the current used PC-Device
System Boundary:	Omlox PC-Service
Precondition:	User needs to access the current location of their PC-device
Postcondition on success:	The relevant data is displayed completely and correctly
Triggering Event:	When user has the need to get the location data of their current used PC-device

3.1.2.	<UC.002> “Get Location of other devices”

Use Cases Objective:	Access the location of the current PC-Device
System Boundary:	Omlox PC-Service
Precondition:	User needs to see the current location of other devices registered in the Omlox hub
Postcondition on success:	The relevant data is displayed completely and correctly
Involved Users:	Each user of the PC-Client
Triggering Event:	When user has the need to get the location data of their current used PC-device

3.1.3.	<UC.003> “View user documentation”

Use Cases Objective:	After getting the Omlox PC-Service, users have access to user documentation for the Omlox PC-Service
System Boundary:	Omlox PC-Service
Precondition:	User wants to see how a specific function works
Postcondition on success:	The chosen user documentation is displayed completely and correctly
Involved Users:	Each user of the PC-Client
Triggering Event:	When the user has the need to view user documentation for specific functions or for all available functions


4.	Product Data 

4.1.	/LD10/ “General data of a registered device”
The service stores general information about the registered devices:
-	Name
-	ID

4.2.	/LD10/ “Current position of a registered device”
The service is working with the geographical and if given postal position of the various registered devices. The data is transmitted by each device itself to the OMLOX-Hub.

4.3.	/LD10/ “Current position of the PC which is using the PC-Service”
The service is working with the geographical and if given postal position of the PCs using the PC-Service. The data is transmitted by the PC itself to the OMLOX-Hub.
5.	Other Product Characteristics

This section describes the already known non-functional requirements for the product.
The products shall be able to be set up by the user in a user-friendly way to make it also accessible for untrained target groups. There should also be an online user documentation to ensure smooth work with the product. The MIT license that comes with it allows a further development in the future. In addition, an experience report will provide information about the Omlox testbed.

5.1.	System Environment

The Condition for the development of the backend are a MS-Windows development environment and the programming language C++. The PC-Service shall communicate with Websockets and via the OMLOX-REST-API.


6.	Figures

Figure 1 : General concept of Omlox	4
Figure 2: Use Case Diagram	5

7.	References

[1] 	"Omlox," [Online]. Available: https://omlox.com/technology. [Accessed 24 10 2021].



