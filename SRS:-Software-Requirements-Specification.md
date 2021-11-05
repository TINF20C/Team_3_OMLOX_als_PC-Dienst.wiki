# Table of contents
> - [1. Introduction](#intro)
>    - [1.1 Goal](#goal)
>    - [1.2 Scope of the Software Product](#scope)
>    - [1.3 Explanation of terms and/or abbreviations](#expl)
> - [2. General description of the software product](#generaldes)
>    - [2.1 Use Cases](#uc)
>       - [2.1.1 <UC.001> "Add current PC-device to the OMLOX Hub"](#uc1)
>       - [2.1.2 <UC.002> "Remove current PC-device from the OMLOX Hub"](#uc2)
>       - [2.1.3 <UC.003> "Get location of current PC-Device"](#uc3)
>       - [2.1.4 <UC.004> "Get location of other devices"](#uc4)
>       - [2.1.5 <UC.005> "View userdocumentation"](#uc5)
>    - [2.2 Case Distinction](#casedist)
>    - [2.3 User features](#userfeat)
> - [3. Specific requirements](#specificreq)
>    - [3.1 Non-functional Requirements](#nfr)
>       - [3.1.1 /NF10/Display Location Data](#nfr1)
>       - [3.1.2 /NF20/View Userdocumentation](#nfr2)
>       - [3.1.3 /NF30/Link to the Omlox Hub](#nfr3)
>       - [3.1.4 /NF40/Navigation through buttons](#nfr4)
>       - [3.1.5 /NF50/Back button](#nfr5)
>       - [3.1.6 /NF60/Forward Button](#nfr6)
>     - [3.2 Functional Requirements](#fr)
>       - [3.2.1 /F10/Load Application Home](#fr1)
>       - [3.2.2 /F20/Get Location of current device](#fr2)
>       - [3.2.3 /F30/Get postal location of current deivce](#fr3)
>       - [3.2.4 /F40/Get geographical location of current device](#fr4)
>       - [3.2.5 /F50/Get location of another device](#fr5)
>       - [3.2.6 /F60/Get postal location of another deivce](#fr6)
>       - [3.2.7 /F70/Get geographical location of another device](#fr7)
>       - [3.2.8 /F80/View userdocumenation](#fr8)
>  - [4. Bug Fixes](#bugfixes)
>  - [5. Enhancements](#enhancements)
>  - [6. References](#references)

## Changelog
| Version | Date | Author | Comment |
| ------- | ---- | ------ | ------------- |
| V0.1  | 19.10.2021 | Julia Bai | created |
| V0.2  | 22.10.2021 | Julia Bai | Use-Case-Diagram added |
| V0.3  | 01.11.2021 | Julia Bai | table of contents updated |
| V0.4  | 05.11.2021 | Julia Bai | Update after review |
| V0.1  | 19.10.2021 | Julia Bai | created |

## 1. Introduction <a name="intro"></a>
## 1.1 Goal <a name="goal"></a>
The goal of this project is to develop an Omlox-Service for windows based PC-devices with which you can determine the current geographical as well as the current postal position of the used PC-device or of other devices by using the OMLOX-REST-API.The location data will be sended to the Omlox-Hub. Additionally, the desired result is easy to assist and provides a sufficient amount of onlineuserdocumentation. 

## 1.2 Scope <a name="scope"></a>
The purpose of the Omlox PC-Service is to ease tracking technology on PC-devices and to create a convenient and easy-to-use Omlox extension for the PC. The service communicates with the Omlox Hub by using the REST-API. It allows for tracking the used PC-device as well as tracking other devices registered in the Omlox Hub from the currently used PC-device.

## 1.3 Explanation of terms and/or abbreviations<a name="expl"></a>
| Term | Meaning |
| :--- | :--- |
| Omlox | Open standard for precise real-time indoor localization system |
| Omlox Hub | Hub that allows an easy interaction across drifferent omlox complementary zones |


## 2. General description of the software product<a name="generaldes"></a>
## 2.1 Use Cases <a name="uc"></a>
<img width="900" alt="Usecasediagram1" src="https://user-images.githubusercontent.com/75852544/140485487-53c87539-8b3c-44ce-9463-63f75e0216f8.png">


_Figure 1 Use Case Diagram_

### 2.1.1 <UC.001> "Add current PC-device to the OMLOX Hub" <a name="uc1"></a>
| **Use Case's Objective** | **User creates a new trackable in the OMLOX Hub. The new trackable is their currently used device** |
| :--- | :--- |
| **System Boundary** | **Omlox PC-Service, [Omlox Hub](https://docs.deephub.io/deep_hub/api_reference/restApi/index.html)** |
| **Precondition** | **User wants to add their current PC-device to the OMLOX-Hub** |
| **Postcondition on success** | **A new trackable gets added to the OMLOX Hub. The new trackable is the currently used PC-device** |
| **Involved Users** | **Each user of Omlox Hub that uses the PC-Service** |
| **Triggering Event** | **When user has not added their PC-device to the OMLOX Hub yet** |

### 2.1.2 <UC.002> "Remove current PC-device to the OMLOX Hub" <a name="uc2"></a>
| **Use Case's Objective** | **A trackable gets deleted from the OMLOX Hub. The deleted trackable is the used PC-device** |
| :--- | :--- |
| **System Boundary** | **Omlox PC-Service, [Omlox Hub](https://docs.deephub.io/deep_hub/api_reference/restApi/index.html)** |
| **Precondition** | **User wants to remove their current PC-device from the OMLOX Hub** |
| **Postcondition on success** | **A trackable gets deleted from the OMLOX Hub** |
| **Involved Users** | **Each user of Omlox Hub that uses the PC-Service** |
| **Triggering Event** | **When user has the need to remove their PC-device from the OMLOX Hub** |

### 2.1.3 <UC.003> "Get location of current PC-Device" <a name="uc3"></a>
| **Use Case's Objective** | **Getting the data of the location of the current used PC-device** |
| :--- | :--- |
| **System Boundary** | **Omlox PC-Service, [Omlox Hub](https://docs.deephub.io/deep_hub/api_reference/restApi/index.html), [Google Maps](https://www.google.de/maps)** |
| **Precondition** | **User needs to see the current location of their PC-device** |
| **Postcondition on success** | **The relevant data is displayed completely and correctly** |
| **Triggering Event** | **When user has the need to get the location data of their current used PC-device** |

### 2.1.4 <UC.004> "Get location of other devices" <a name="uc4"></a>
| **Use Case's Objective** | **Getting the data of the location of a device from the Omlox Hub** |
| :--- | :--- |
| **System Boundary** | **Omlox PC-Service, [Omlox Hub](https://docs.deephub.io/deep_hub/api_reference/restApi/index.html), [Google Maps](https://www.google.de/maps)** |
| **Precondition** | **User needs to see the current location of other devices registered in the Omlox Hub** |
| **Postcondition on success** | **The relevant data is displayed completely and correctly** |
| **Involved Users** | **Each user of Omlox Hub that uses the PC-Service** |
| **Triggering Event** | **When user has the need to see the location data of another device in the Omlox Hub** |

### 2.1.5 <UC.005> "View userdocumentation" <a name="uc5"></a>
| **Use Case's Objective** | **After getting the Omlox PC-Service, users have access to userdocumentation for the Omlox PC-Service** |
| :--- | :--- |
| **System Boundary** | **Omlox PC-Service, [Omlox Hub](https://docs.deephub.io/index.html)** |
| **Precondition** | **User wants to see how a specific function works** |
| **Postcondition on success** | **The choosed userdocumentation is displayed completely and correctly** |
| **Involved Users** | **Each user of Omlox Hub that uses the PC-Service** |
| **Triggering Event** | **When the user has the need to view userdocumentation for specific functions or for all available functions** |

## 2.2 Case Distinction <a name="casedist"></a>
| **Cases** | **Create new Trackable** | **Get postal location of current device** | **Get postal location of other deivices** |
| :--- | :--- | :--- | :--- |
| **Case 1: Used Device is a location fixed PC** | **Postal address should be entered manually** | **Displays the input postal adress** | **If postal location of the other device has been entered manually, show manually entered data. Otherwise show the location in google maps.** |
| **Case 2: Used device is a laptop** | **No need to enter postal address** | **Shows the location in google maps** | **If postal location of the other device has been entered manually, show manually entered data. Otherwise show the location in google maps.** |


## 2.3 User features <a name="userfeat"></a>
The target audience of the project consists of people who need an unified interface for different geographic localization systems. Especially companies are interested in that.
Companies would also benefit from the Omlox Hub PC-Service by the simplicity of networking applications, such as production control systems, asset tracking or navigation across different locating zones.

## 3. Specific Requirements <a name="specificreq"></a>
## 3.1 Non-Functional Requirements <a name="nfr"></a>
Non-Functional Requirements are any Requirement thast specifies how the system performs a certain function.

### 3.1.1 /NF10/Display Location Data <a name="nfr1"></a>
When the service gets the location data of the current PC-device or another device, the location data should be displayed in an uneditable textfield on the same page.

### 3.1.2 /NF20/View Userdocumentation <a name="nfr2"></a>
The layout shall allow users to reach the (user-)documantation from any page.

### 3.1.3 /NF30/Link to the Omlox Hub <a name="nfr3"></a>
The layout shall allow users to go to the Omlox-Hub from any page.

### 3.1.4 /NF40/Navigation through buttons <a name="nfr4"></a>
The layout shall allow users to navigate through different pages by clicking buttons.

### 3.1.5 /NF50/Back button <a name="nfr5"></a>
The layout shall allow users to go back in every page except for the home page.

### 3.1.5 /NF60/Forward button <a name="nfr6"></a>
The layout shall allow users to go forward in every page if they've already been there.

## 3.2 Functional Requirements <a name="fr"></a>
A functional requirement will describe a particular behavior of function of the system when certain conditions are met.

### 3.2.1 /F10/Load Application Home <a name="fr1"></a>
When you open the application for the first time 3 different selectable options should be displayed:
1) Get Location of current device
2) Get Location of other devices
3) View (user-)doocumentation

### 3.2.2 /F20/Get Location of current device <a name="fr2"></a>
If user chose to get the location of the current device they can next choose from 3 options:
1) Get geographical location
2) Get postal location
3) View (user-)documentation

### 3.2.3 /F30/Get postal location of current device <a name="fr3"></a>
The user clicks on the button "Get postal location" of current device and the postal location will be shown.

### 3.2.4 /F40/Get geographical location of current device <a name="fr4"></a>
The user clicks on the button "Get geographical location" of current device and the geographical location will be shown.

### 3.2.5 /F50/Get location of another device <a name="fr5"></a>
If user chose to get the location of another device they can next choose from 3 options:
1) Get geographical location
2) Get postal location
3) View (user-)documentation

### 3.2.6 /F60/Get postal location of another device <a name="fr6"></a>
The user clicks on the button "Get postal location" of another device and a list of trackable devices will be displayed,
from which the user can choose to get the postal location from.
 
### 3.2.7 /F70/Get geographical location of another device <a name="fr7"></a>
The user clicks on the button "Get geographical location "of currentt device" and a list of trackable devices will be displayed,
from which the user can choose to get the geographical location from.

### 3.2.8 /F80/View userdocumentation <a name="fr8"></a>
If the user clicks "View (user-)documentation" a new window will be opened that displays the userdocumentation.
 

## 5. Bug Fixes <a name="bugfixes"></a>
Some introduction text, formatted in heading 2 style

## 6. Enhancements <a name="enhancements"></a>
Some introduction text, formatted in heading 2 style

## 7. References <a name="references"></a>
Some introduction text, formatted in heading 2 style
