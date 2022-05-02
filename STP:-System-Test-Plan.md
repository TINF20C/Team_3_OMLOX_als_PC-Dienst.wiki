# Table of contents
> - [1. Introduction](#intro)
> - [2. Definitions](#def)
> - [3. Test Objects](#testobj)
> - [4. Features](#features)
> - [5. Test Preparation Strategy](#prepstr)
> - [6. Test Execution Strategy](#exestr)
> - [7. Test Equipment](#equip)
> - [8. Test Planning](#planning)
> - [9. Test Cases](#cases)
>    - [9.1 TS.001](#TS.001)
>    - [9.2 TS.002](#TS.002)
>      - [9.2.1 TC.002.001](#TC.002.001)
>      - [9.2.2 TC.002.002](#TC.002.002)
>    - [9.3 TS.003](#TS.003)
>    - [9.4 TS.004](#TS.004)
>    - [9.5 TS.005](#TS.005)
> - [10. References](#ref)
## Change log
| Version | Date | Author | Comment |
| -- | -- | -- | -- |
| V0.1  | 27.04.2022 | Aaron Kupries | created |
| V0.2  | 29.04.2022 | Aaron Kupries | first draft|
| V0.2  | 30.04.2022 | Aaron Kupries | final draft|

## 1. Introduction <a name="intro"></a>
In the System Test Plan (STP) is the analytical and strategic testing of the system described.
The tests are planned to verify the correct implementation of the functionalities named in the System Requirements Specification (SRS) or to show the deficiency of the tested system compared to the expected results.
The results of the tests are summarized in the System Test Report (STR).

## 2. Definitions <a name="def"></a>
| expression | definition |
| -- | -- |
| TS | Test Suite |
| TC | Test Case |
| TD | Testdata |
| Req | Requirement |

## 3. Test Objects <a name="testobj"></a>
| Ref.ID. | Product Number | Product Name | Product Description |
| -- | -- | -- | -- |
| 1 | Version | Omlox-service | Communicate with Omlox-Hub and show location of devices |

## 4. Features <a name="features"></a>
| ID | Functionality | Priority | Test Suite ID|
| -- | -- | -- | -- |
| LF10 | Adding/Removal of a device | A | TS.001 |
| LF20 | Adding location | A | TS.002 |
| LF30 | Updating new location to existing device | A | TS.003 |
| LF40 | Show location on map | A | TS.004 |
| LF50 | Show user-documentation | A | TS.005 |

## 5. Test Preparation Strategy <a name="prepstr"></a>
The required functionalities of the Omlox-service written the SRS are splited into 5 Test Suites. That way they can easily be tested separately.
1. Handling of devices: adding and removing of a device
2. Getting a location of a device and updating the device to the list of devices 
3. Updating a location of an existing device to its list of locations
4. Show location of device in Google Maps
5. View user-documentation

In order to add a device (1.) a location needs to be added. However the in full testing of getting a location will only be done in (2.).

Because of the two different cases of getting a location of a device they are separated into two Test Cases between manually or automatically getting of the location.

In updating of a location (3.) can the location also be received automatically and manually. But because it is almost the same process as in (2.) except there is one input less (device name) it is only once separated into two Test Cases. The more complex variation (2.) covers every possibility of inputs. In (3.) the location is received automatically.


## 6. Test Execution Strategy <a name="exestr"></a>
The required functionalities stated in the SRS of the application. Every implementation of those different functionalities and their different cases were tested.


## 7. Test Equipment <a name="equip"></a>
For the testing required is:

* A Laptop with GPS
* Installed Omlox PC-service
* Internet Connection

## 8. Test Planning <a name="planning"></a>
| Test Suite | Test Objective | Testplan Creator | Testplan Reviewer | Tester |
| -- | -- | -- | -- | -- |
| TS.001 | Handling of devices | Aaron Kupries | Samir Ahmetovic | Aaron Kupries |
| TS.002 | Adding location  | Aaron Kupries | Samir Ahmetovic | Aaron Kupries |
| TS.003 | Updating location | Aaron Kupries | Samir Ahmetovic | Aaron Kupries |
| TS.004 | Show Map | Aaron Kupries | Samir Ahmetovic | Aaron Kupries |
| TS.005 | User-documentation | Aaron Kupries | Samir Ahmetovic | Aaron Kupries |

## 9. Test Cases <a name="cases"></a>
## 9.1 Test Suite: TS.001 <a name="TS.001"></a>
| Test Case ||
| -- | -- |
| ID: | TC.001.001 |
| Name: | Add/Remove device |
| Req.-ID: | LF10 |
| Description: | The Test Case verifies the correct functionality of the adding and removing of a device in the Omlox-service. |

**Test steps**
| Step | Action | Expected Result |
| -- | -- | -- |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device |
||| If this device already added error message pops up. |
| 2 | Fill in the dataset from TD.001. Click on button "Add Device" | A new device is added to the device list. |
||| If device list reaches maximum no device can be added. |
||| If no device name filled in button not clickable. |
| 3 | Click on the check box of the used Name from the Test Data TD.001 | Device is selected. |
| 4 | Click on the button "Remove Device" | Device is removed from the device list. |

**Testdata TD.001**
| Data set | Name | Latitude | Longitude | Validation |
| -- | -- | -- | -- | -- |
| 1 |  | 0 | 0 | invalid |
| 2 | test10 | 0 | 0 | valid |
| 3 | "a!{"j# | 0 | 0 | valid |


## 9.2 Test Suite: TS.002 <a name="TS.002"></a>
## 9.2.1 Test Case: TC.002.001 <a name="TC.002.001"></a>
| Test Case ||
| -- | -- |
| ID: | TC.002.001 |
| Name: | Update location manually |
| Req.-ID: | LF20  |
| Description: | The Test Case verifies the correct functionality of the adding or updating of a location to a device when data is added manually. |

**Test steps**
| Step | Action | Expected Result |
| -- | -- | -- |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device. |
||| If this device already added error message pops up. |
| 2 | Click on the text fields behind the labels named in the dataset and fill in dataset from TD.002.001. Click on the button "Get Long/Lat" | Longitude and Latitude are filled in. |
||| If no data filled in button is not clickable. |
| 3 | Click on button "Add Device" | A new device is added to the device list. |
||| If device list reaches maximum no device can be added. |
||| If no device name filled in button not clickable. |
| 4 | Click on the check box of the used Name from the Test Data TD.002.001 | Device is selected. |
| 5 | Click on button "Show Location" | List of locations of the selected device is shown. New location appears in the list. |

**Testdata TD.002.001**
| Data set | Name | Street | Nr | City | Postal Code | State | Country | Validation |
| -- | -- | -- | -- | -- | -- | -- | -- | -- |
| 1 | test20 | rotebühlstraße | 41 | Stuttgart | 70178 |  | Deutschland | valid |
| 2 | test21 | rotebühlstraße  | 41 |  |  |  |  | invalid |
| 3 | test22 |  |  |  |  |  |  | invalid |


## 9.2.2 Test Case: TC.002.002 <a name="TC.002.002"></a>
| Test Case ||
| -- | -- |
| ID: | TC.002.002 |
| Name: | Update location automatically |
| Req.-ID: | LF20 |
| Description: | The Test Case verifies the correct functionality of the adding or updating of a location to a device when data is received automatically. |

**Test steps**
| Step | Action | Expected Result |
| -- | -- | -- |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device |
||| If this device already added error message pops up. |
| 2 | Click on the text field behind the label name, fill in dataset from TD.003 and click on "Get Coordinates" | Data in text fields latitude and longitude are automatically filled in. |
| 3 | Click on button "Add Device" | A new device is added to the device list. |
||| If device list reaches maximum no device can be added. |
||| If no device name filled in button not clickable. |
| 4 | Click on the check box of the used Name from the Testdata TD.002.002 | Device is selected. |
| 5 | Click on button "Show Location" | List of locations of the selected device is shown. New location appears in the list. |

**Testdata TD.002.002**
| Data set | Name | Validation |
| -- | -- | -- |
| 1 | test25 | valid |


## 9.3 Test Suite: TS.003 <a name="TS.003"></a>
| Test Case ||
| -- | -- |
| ID: | TC.003.001 |
| Name: | Show location on map |
| Req.-ID: | LF30 |
| Description: | The Test Case verifies the correct functionality of the viewing of the position of a device-location from the list of locations in Google Maps. |

**Test steps**
| Step | Action | Expected Result |
| -- | -- | -- |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device |
||| If this device already added error message pops up. |
| 2 | Click on the text field behind the label name, fill in dataset from TD.003 and click on "Get Coordinates" | Data in text field latitude and longitude are automatically filled in. |
| 3 | Click on button "Add Device" | A new device is added to the device list. |
||| If device list reaches maximum no device can be added. |
||| If no device name filled in button not clickable. |
| 4 | Click on the check box of the used Name from the Testdata TD.003 | Device is selected. |
| 5 | Click on button "Update Location" | Window opens with Text fields for data needed to Update a new location. |
| 6 | Click on "Get Coordinates" | Data in text fields latitude and longitude are automatically filled in. |
| 7 | Click on button "Update Device" | Window closes and location is added to device. |
| 8 | Click on the check box of the used Name from the Testdata TD.003 | Device is selected. |
| 9 | Click on button "Show Location" | List of locations of the selected device is shown. New location appears in the list.|
||| If list of locations reaches maximum no location can be added. |

**Testdata TD.003**
| Data set | Name | Validation |
| -- | -- | -- |
| 1 | test40 | valid |

## 9.4 Test Suite: TS.004 <a name="TS.004"></a>
| Test Case ||
| -- | -- |
| ID: | TC.004.001 |
| Name: | Show location on map |
| Req.-ID: | LF40 |
| Description: | The Test Case verifies the correct functionality of the viewing of the position of a device-location from the list of locations in Google Maps. |

**Test steps**
| Step | Action | Expected Result |
| -- | -- | -- |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device |
||| If this device already added error message pops up. |
| 2 | Click on the text field behind the label name, fill in dataset from TD.004 and click on "Get Coordinates" | Data in text fields latitude and longitude are automatically filled in. |
| 3 | Click on button "Add Device" | A new device is added to the device list. |
||| If device list reaches maximum no device can be added. |
||| If no device name filled in button not clickable. |
| 4 | Click on the check box of the used Name from the Testdata TD.004 | Device is selected. |
| 5 | Click on button "Show Location" | List of locations of the selected device is shown. New location appears in the list. |
| 6 | Click on the checkbox in front of the latitude and longitude from the updated location. | Location is selected. |
| 7 | Click on the button "show on Map" | Google Maps with a location marker of the selected location opens. |

**Testdata TD.004**
| Data set | Name | Validation |
| -- | -- | -- |
| 1 | test40 | valid  |

## 9.5 Test Suite: TS.005 <a name="TS.005"></a>
| Test Case ||
| -- | -- |
| ID: | TC.005.001 |
| Name: | Show location on map |
| Req.-ID: | LF50 |
| Description: | The Test Case verifies the correct functionality of showing the user-documentation|

**Test steps**
| Step | Action | Expected Result | Actual Result |
| -- | -- | -- | -- |
| 1 | Click on button "Show User Doc" | Browser opens with user-documentation. |

## 10. References <a name="ref"></a>
| Number | link |
| -- | -- |
| 1 | https://github.com/TINF20C/Team_3_OMLOX_als_PC-Dienst/wiki/SRS:-Software-Requirements-Specification |
| 2 | https://github.com/TINF20C/Team_3_OMLOX_als_PC-Dienst/wiki/STR:-System-Test-Report |
