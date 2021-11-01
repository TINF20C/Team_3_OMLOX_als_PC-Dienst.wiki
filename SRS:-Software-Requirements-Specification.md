# Table of contents
> - [1. Introduction](#intro)
>    - [1.1 Goal](#goal)
>    - [1.2 Scope of the softwareproduct](#scope)
>    - [1.3 Explanation of terms and/or abbreviations](#expl)
> - [2. General description of the software product](#generaldes)
>    - [2.1 Use Cases](#uc)
>       - [2.1.1 <UC.001> "Get location of current PC-Device"](#uc1)
>       - [2.1.2 <UC.002> "Get location of other devices"](#uc2)
>       - [2.1.3 <UC.003> "View userdocumentation"](#uc3)
>       - [2.1.4 <UC.004> "Title"](#uc4)
>    - [2.2 User features](#userfeat)
> - [3. Specific requirements](#specificreq)
>    - [3.1 Non-functional Requirements](#nfr)
>       - [3.1.1 /NF10/title](#nfr1)
>       - [3.1.2 /NF20/title](#nfr1)
>       - [3.1.3 /NF30/title](#nfr1)
>       - [3.1.4 /NF40/title](#nfr1)
>     - [3.2 Functional Requirements](#fr)
>       - [3.2.1 /F10/title](#fr1)
>       - [3.2.2 /F20/title](#fr2)
>       - [3.2.3 /F30/title](#fr3)
>       - [3.2.4 /F40/title](#fr4)
>  - [4. Bug Fixes](#bugfixes)
>  - [5. Enhancements](#enhancements)
>  - [6. References](#references)

## Changelog
| Version | Date | Author | Comment |
| ------- | ---- | ------ | ------------- |
| V0.1  | 19.10.2021 | Julia Bai | created |
| V0.2  | 22.10.2021 | Julia Bai | Use-Case-Diagram added |
| V0.3  | 01.11.2021 | Julia Bai | table of contents updated |
| V0.1  | 19.10.2021 | Julia Bai | created |
| V0.1  | 19.10.2021 | Julia Bai | created |

## 1. Introduction <a name="intro"></a>
## 1.1 Goal <a name="goal"></a>
The goal of this project is to develop an Omlox-Service for windows based PC-devices with which you can determine the current geographical as well as the current postal position of the used PC-device or of other devices from the Omlox-Hub. Additionally, the desired result is easy to assist and provides a sufficient amount of (online-)userdocumentation. 

## 1.2 Scope <a name="scope"></a>
The purpose of the Omlox PC-Service is to ease tracking technology on PC-devices and to create a convenient and easy-to-use Omlox extension for the PC. The system is based on the Omlox-Hub. It allows for seamless tracking across different positioning technologies and facilitates all location-aware use cases in smart production and smart logistics.

## 1.3 Explanation of terms and/or abbreviations<a name="expl"></a>
| Term | Meaning |
| :--- | :--- |
| Omlox | Open standard for precise real-time indoor localization system |
| Omlox Hub | Hub that allows an easy interaction across drifferent omlox complementary zones |


## 2. General description of the software product<a name="generaldes"></a>
## 2.1 Use Cases <a name="uc"></a>
<img width="700" alt="Usecasediagram1" src="https://user-images.githubusercontent.com/75852544/138436282-26da952c-6803-401b-af67-05612768101f.png">

_Figure 1 Use Case Diagram_


### 2.1.1 <UC.001> "Get location of current PC-Device" <a name="uc1"></a>
| **Use Case's Objective** | **Getting the data of the location of the current used PC-device by (how?)XXXXX** |
| :--- | :--- |
| **System Boundary** | **Omlox PC-Service** |
| **Precondition** | **User needs to see the current location of their PC-device** |
| **Postcondition on success** | **The relevant data is displayed completely and correctly** |
| **Triggering Event** | **When user has the need to get the location data of their current used PC-device** |

### 2.1.2 <UC.002> "Get location of other devices" <a name="uc2"></a>
| **Use Case's Objective** | **Getting the data of the location of a device from the Omlox Hub by (how?)XXXXX** |
| :--- | :--- |
| **System Boundary** | **Omlox PC-Service** |
| **Precondition** | **User needs to see the current location of other devices registered in the Omlox Hub** |
| **Postcondition on success** | **The relevant data is displayed completely and correctly** |
| **Involved Users** | **Each user of Omlox Hub that uses the PC-Service** |
| **Triggering Event** | **When user has the need to see the location data of another device in the Omlox Hub** |

### 2.1.3 <UC.003> "View userdocumentation" <a name="uc3"></a>
| **Use Case's Objective** | **After getting the Omlox PC-Service, users have access to userdocumentation for the Omlox PC-Service** |
| :--- | :--- |
| **System Boundary** | **Omlox PC-Service** |
| **Precondition** | **User wants to see how a specific function works** |
| **Postcondition on success** | **The choosed userdocumentation is displayed completely and correctly** |
| **Involved Users** | **Each user of Omlox Hub that uses the PC-Service** |
| **Triggering Event** | **When the user has the need to view userdocumentation for specific functions or for all available functions** |

### 2.1.4 <UC.004> "title" <a name="uc4"></a>
| **Use Case's Objective** | **-** |
| :--- | :--- |
| **System Boundary** | **Omlox PC-Service** |
| **Precondition** | **User needs/wants/does...** |
| **Postcondition on success** | **Precodition satisfied** |
| **Involved Users** | **Each user of Omlox Hub that uses the PC-Service** |
| **Triggering Event** | **When user has the need to see data eg** |

## 2.2 User features <a name="userfeat"></a>
The target audience of the project consists of people who need an unified interface for different geographic localization systems. Especially companies are interested in that.
Companies would also benefit from the Omlox Hub PC-Service by the simplicity of networking applications, such as production control systems, asset tracking or navigation across different locating zones.

## 3. Specific Requirements <a name="specificreq"></a>
## 3.1 Non-Functional Requirements <a name="nfr"></a>
!!! FOR User Experience
“Any Requirement That Specifies How The System Performs A Certain Function.”
In other words, a non-functional requirement will describe how a system should behave and what limits there are on its functionality.
They specify criteria that judge the operation of a system, rather than specific behaviours, for example: “Modified data in a database should be updated for all users accessing it within 2 seconds.”
For example: “Modified data in a database should be updated for all users accessing it within 2 seconds.”

### 3.1.1 /NF10/title <a name="nfr1"></a>
This is a sub paragraph, formatted in heading 3 style

### 3.1.2 /NF20/title <a name="nfr2"></a>
This is a sub paragraph, formatted in heading 3 style

### 3.1.3 /NF30/title <a name="nfr3"></a>
This is a sub paragraph, formatted in heading 3 style

### 3.1.4 /NF40/title <a name="nfr4"></a>
This is a sub paragraph, formatted in heading 3 style

## 3.2 Functional Requirements <a name="fr"></a>
“Any Requirement Which Specifies What The System Should Do.”
In other words, a functional requirement will describe a particular behavior of function of the system when certain conditions are met, for example: “Send email when a new customer signs up” or “Open a new account”.

### 3.2.1 /F10/title <a name="fr1"></a>
This is a sub paragraph, formatted in heading 3 style

### 3.2.2 /F20/title <a name="fr2"></a>
This is a sub paragraph, formatted in heading 3 style

### 3.2.3 /F30/title <a name="fr3"></a>
This is a sub paragraph, formatted in heading 3 style

### 3.2.4 /F40/title <a name="fr4"></a>
This is a sub paragraph, formatted in heading 3 style

## 5. Bug Fixes <a name="bugfixes"></a>
Some introduction text, formatted in heading 2 style

## 6. Enhancements <a name="enhancements"></a>
Some introduction text, formatted in heading 2 style

## 7. References <a name="references"></a>
Some introduction text, formatted in heading 2 style
