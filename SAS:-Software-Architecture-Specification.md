# Table of contents
> - [1. Introduction](#intro)
>    - [1.1 Goal](#goal)
>    - [1.2 Scope of the Software Product](#scope)
>    - [1.3 Glossar](#glossar)
> - [2. System Overview](#sysOver)
>    - [2.1 System Environment](#sysEnv)
>    - [2.2 Software Environment](#softEnv)
>    - [2.3 Quality Goal](#qualGoal)
>       - [2.3.1 Usability](#usability)
>       - [2.3.2 Bug fixing](#bugfixing)
> - [3. Quality concept](#qualityConcept)
>    - [3.1 Usability Concept](#usabilityConcept)
>    - [3.2 Code Quality](#codeQuality)
> - [4. Architectural Concept](#archConc)
>    - [4.1 Architectural Model](#archModel)
>    - [4.2 OMLOX HUB](#OMLOXHub)
>    - [4.3 Map Service](#MapService)
> - [5. System Design](#sysDesign)
> - [6. Subsystem sepcification](#subSysSpec)
> - [7. Technical Concepts](#techConc)
>    - [7.1 User Interface](#ui)
>    - [7.2 Ergonomics](#er)
>    - [7.3 Deployment](#de)
>    - [7.4 Data Validation](#dv)
>    - [7.5 Exception Handling](#eh)
>    - [7.6 Internationalization](#int)
>    - [7.7 Availability](#av)
> - [8. References](#ref)



## Changelog
| Version | Date | Author | Comment |
| -- | -- | -- | -- |
| V0.1  | 05.11.2021 | Eric Höfert | created |
| v0.2 | 05.11.2021 | Eric Höfert | first final draft |
| v0.3 | 08.11.2021 | Eric Höfert | add System Design |
| v0.4 | 23.11.2021 | Eric Höfert | architecture and API describtions |
| v1.0 | 02.05.2022 | Eric Höfert | add Location of Modules |

## 1. Introduction <a name="intro"></a>
## 1.1 Goal <a name="goal"></a>
The goal of this project is to develop an OMLOX-Service for windows based PC-devices with which you can determine the current geographical as well as the current postal position of the used PC-device or of other devices by using the OMLOX-REST-API and sending it to the OMLOX-Hub. Additionally, the desired result is easy to assist with and provides a sufficient amount of (online-)userdocumentation. 

## 1.2 Scope <a name="scope"></a>
The purpose of the OMLOX PC-Service is to ease tracking technology on PC-devices and to create a convenient and easy-to-use OMLOX extension for the PC. The system is based on the OMLOX-Hub. It allows for seamless tracking across different positioning technologies and facilitates all location-aware use cases in smart production and smart logistics.

## 1.3 Glossar<a name="glossar"></a>
<b> .NET</b> The .NET Framwork is a software development and runtime environment for Microfsoft Windows

<b> C#</b> High level programming language

<b>GUI</b> Graphical User  Interface


## 2. System Overview<a name="sysOver"></a>
## 2.1 System Environment <a name="sysEnv"></a>
The application comes as an  standalone application and you can use it with the executable from git. For a good user experience the service uses a graphical interface.

## 2.2 Software Environment <a name="softEnv"></a>
The application uses the .NET Framework. Caused of this Windows Vista and later is required to run the OMLOX-Service.

## 2.3 Quality Golas <a name="qualGoal"></a>
An application and it is codebase needs a good quality. To achieve that the code of the service considers to following the different criteria you see in the next sections.

### 2.3.1 Usability <a name="usability"></a>
For the user the usability is very important. Because of this the service needs a simple and intuitive GUI. A good simple design and easy control inside of the service is the key for a good usability. And the usability is important to integrate the service into a work process and simplify it.

### 2.3.2 Bug fixing <a name="bugfixing"></a>
Functions that are implemented are working fine and have been tested. Every bug should be fixed, so that no errors appears. This is really important for a high quality code. To keep this it is important to fix bugs that cause errors in the behavior of the service. Also it is important to handle bugs or errors that are not caused by the service.

## 3. Quality Concept <a name="qualityConcept"></a>
This part should save the quality of the system architecture. 
## 3.1 Non-Functional Requirements <a name="usabilityConcept"></a>
The criteria for good usability are:

Color scheme: A good coloration can be created by an attractive choice of colors and their coordinated contrasts.

Design: When designing the plugin, an appealing arrangement is important. It should be clear recognizable which function is behind which visual elements and how the user can navigate through the plugin.

Intuitiveness: Intuitiveness is a key component of good usability which means that the user understands the plugin without a long training period.

Recognition value: This means that similar functions should be realized using the same sequences. This makes it easier for the user to find their way around the functions and increases user friendliness.

Implementation guidelines:

After carrying out the usability test, guidelines were developed, based on which the GUI improvements are to be made. Therefore, the GUI must meet the following guidelines:

- A consistent colour palette should be used where elements with the same events have the same colours for recognition.

- Contrasts and frames should be used to emphasize input or fields of interaction and empty areas should be avoided to create an attractive and tidy design. The layout of the GUI should also match the style of the AML editor.

- The design and layout should be self-explanatory and reinforce the previous point in order to allow an intuitive use.

- The controls should be as close as possible to those of the AML editor, so that the user of the AML editor can find his way around faster.

Based on the criteria just defined and the developed guidelines the graphical interface is adapted and optimized. Functionality is very important but should not negatively influence the usability. Nevertheless, compromises must be made in terms of viability.

## 3.2 Code Concept <a name="codeQuality"></a>
Code quality is one of the most important aspects when it comes to software that is being developed further and possibly by different developers. For this reason, we have made it our mission to address the problem of code quality and improve it. In order to adhere to a certain standard, we have followed some of the methodologies and criteria in the book Clean Code by Robert Martin [1].
This includes, for example, commenting on sections of code that are not clearly understandable in order to explain to others the idea that was implemented. But also the implementation of programming paradigms and programming principles that make code easy to understand is part of code quality and therefore a point that must be considered.

Therefore, in order to achieve a certain code quality, an attempt will be made to simplify and modularize existing functions so that they can be reused and do not have to be written twice, if it is possible. However, the main focus is on the documentation, which explains how the thought processes were implemented, so that the already existing functions for future developments are ladder understandable.

## 4. Architectural Concept <a name="archConc"></a>
## 4.1 Architectural Model <a name="archModel"></a>
A standalone application is created which is divided into two parts. On the one hand the Graphical User Interface (GUI) for displaying and navigating the data. And on the other hand the communication to the server that takes place with REST. These parts should be developed as separately as possible. 

<img width="950" alt="Usecasediagram1" src="https://user-images.githubusercontent.com/75840437/143032892-7d0be8b9-df6c-4e4c-81da-18e1173b7abb.png">

The GUI is responsible for displaying all the data correctly and providing navigation. It fetches the data from the underlying controller. The controller is a big part of the application and may be split. In the controller, data is requested, processed and stored. In the first way the controller get it data from the OMLOX HUB via the OMLOX API, this is part of the Interface for OMLOX. In some cases it is absolutely necessary to have a postal code or a location displayed on the map. For this purpose, the interface for maps is used. This receives the data either from Google-Maps or from Open-Street-Maps.

## 4.2 OMLOX HUB <a name="OMLOXHub"></a>
OMLOX is an open standard for accurate real-time indoor location systems. The focus of OMLOX is to define open interfaces for an interoperable location system. It facilitates integration into software solutions, this unifying software and hardware. In summary, omlox manages devices and their locations in the hub. The OMLOX-API provides an interface to access the OMLOX-Hub. This means that the OMLOX-Service, which displays devices and their locations, uses the OMLOX-API as an interface to the OMLOX-Hub, which manages the corresponding data.

## 4.3 Map Service <a name="MapService"></a>
In some cases, it is necessary to display the corresponding postal code or the direct location of a device. For this purpose, one of the well known map services is used. Since Google Maps is not free of charge, a public alternative is used. With Open-Street-Map (OSM), all actions can be performed free of charge. 

## 5. System Design <a name="sysDesign"></a>
The service uses multiple classes. This helps to keep the code structured and allow us to apply functions and solve bugs faster.

The visible part of the application consists of three classes. One class is responsible for the creation of the GUI. Behind this class is another class that forms the interface between the GUI and the data. This class fetches data and brings it into the GUI. Before they can be displayed in the GUI, the data must first be converted into the correct format. For this the third class is used.

The data for the application is processed in the background in the second software part. For this purpose, a class is used that fetches all data from the OMLOX API via REST. 

## 6. Subsystem specification <a name="subSysSpec"></a>
| MOD.01 | Graphical User Interface |
| -- | -- |
| System requirements covered: | /NF10/,  /NF40/,  /NF50/, /NF60/ |
| Services: | The graphical user interface, is designed to recognize input from the user and send it to the service by calling event functions. |
| Storage location: | [SOURCECODE/Mainscreen.Designer.cs](https://github.com/TINF20C/Team_3_OMLOX_als_PC-Dienst/blob/dev/SOURCECODE/OmloxBackend/OmloxBackend/Mainscreen.Designer.cs) |

| MOD.02 | Background procceses |
| -- | -- |
| System requirements covered: | /F10/, /F20/, /F30/, /F40/, /F50/, /F60/, /F70/ |
| Services: | Is the locig part behind the GUI. It  react to events triggered by the GUI and create output from the input. |
| Storage location: | [SOURCECODE/Controller.cs](https://github.com/TINF20C/Team_3_OMLOX_als_PC-Dienst/blob/dev/SOURCECODE/OmloxBackend/OmloxBackend/Controller.cs)|

## 7. Technical Concepts <a name="techConc"></a>
## 7.1. User Interface <a name="ui"></a>
The graphical user interface is the interface between the user and the logical part of the system. The GUI allows to show all devices that are connected through OMLOX and show where they are.

## 7.2. Ergonomics <a name="er"></a>
For an ergonomic GUI it is important to be intuitive. To make the interface so good and simple, it is enough to follow one rule. The user should understand what to do without much effort.

## 7.3. Deployment <a name="de"></a>
The service is used as a standalone application. And can be started simply as an executable file in Windows.

## 7.4. Data Validation <a name="dv"></a>
The data validation runs in the background of the service. Every communication with the OMLOX-API gets checked for example for missing ID's or locations.

## 7.5. Exception Handling <a name="eh"></a>
The exception handling must be done to prevent errors caused by the user through the GUI. 

## 7.6. Internationalization <a name="int"></a>
Since the language of the service is english, the tool can be used internationally. But the language is also a requirement. There is no way to change it, but the GUI makes it easy to understand it anyway.

## 7.7. Availability <a name="av"></a>
The application is distributed on GitHub.

## 8. References <a name="ref"></a>
| Source |
| -- |
| <a href="https://books.google.de/books?id=7pVbAgAAQBAJ&lpg=PA1&ots=3l-6o0BDrw&dq=clean%20code%20robert%20martin&lr&hl=de&pg=PA1#v=onepage&q&f=false">Clean Code by Robert C. Martin</a>; 05.11.2021 |
| SAS TINF19C, Jahr 2020 |
