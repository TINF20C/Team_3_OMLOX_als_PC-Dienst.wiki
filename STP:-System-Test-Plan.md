# Table of contents
> - [1. Introduction](#intro)
> - [2. Test Objects](#testobj)
> - [3. Features](#features)
> - [4. Test Preparation Strategy](#prepstr)
> - [5. Test Execution Strategy](#exestr)
> - [6. Test Equipment](#equip)
> - [7. Test Planning](#planning)
> - [8. Test Cases](#cases)
>    - [8.1 TS.001](#TS.001)
>    - [8.2 TS.002](#TS.002)
>      - [8.2.1 TC.002.001](#TC.002.001)
>      - [8.2.2 TC.002.002](#TC.002.002)
>    - [8.3 TS.003](#TS.003)
>    - [8.4 TS.004](#TS.004)
>    - [8.5 TS.005](#TS.005)
> - [9. References](#ref)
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


## 2. Test Objects <a name="testobj"></a>
| Ref.ID. | Product Number | Product Name | Product Description |
| -- | -- | -- | -- |
| 1 | Version | Omlox-service | Communicate with Omlox-Hub and show location of devices |

## 3. Features <a name="features"></a>
| ID | Functionality | Priority | Testsuite ID|
| -- | -- | -- | -- |
| LF10 | Adding/Removal of a device | A | TS.001 |
| LF20 | Adding location | A | TS.002 |
| LF30 | Updating new location to existing device | A | TS.003 |
| LF40 | Show location on map | A | TS.004 |
| LF50 | Show user-documentation | A | TS.005 |

## 4. Test Preparation Strategy <a name="prepstr"></a>
The required functionalities of the Omlox-service written the SRS are splited into 5 Testsuites. That way they can easily be tested separately.
1. Handling of devices: adding and removing of a device
2. Getting a location of a device and updating it to the device location list
3. Updating a location of an existing device
4. Show location of device in Google Maps
5. View user-documentation

Because of the two different cases of getting a location of a device they are separated into two Testcases between manually or automatically getting of the location.
The Updatingof a location can also be done automatically and manually. But because it is almost the same process as in "adding a device" except there is one input less the two variations are only separated in two Testcases in the more complex Testsuite of adding a device.


## 5. Test Execution Strategy <a name="exestr"></a>
The required functionalities stated in the SRS of the application. Every implementation of those different functionalities and their different cases were tested.


## 6. Test Equipment <a name="equip"></a>
For the testing required is:

* A Laptop with GPS
* Installed Omlox PC-service
* Internet Connection

## 7. Test Planning <a name="planning"></a>
| Testsuite | Test Objective | Testplan Creator | Testplan Reviewer | Tester |
| -- | -- | -- | -- | -- |
| TS.001 | Handling of devices | Aaron Kupries | Samir Ahmetovic | Aaron Kupries |
| TS.002 | Adding location  | Aaron Kupries | Samir Ahmetovic | Aaron Kupries |
| TS.003 | Updating location | Aaron Kupries | Samir Ahmetovic | Aaron Kupries |
| TS.004 | Show Map | Aaron Kupries | Samir Ahmetovic | Aaron Kupries |
| TS.005 | User-documentation | Aaron Kupries | Samir Ahmetovic | Aaron Kupries |

## 8. Test Cases <a name="cases"></a>
## 8.1 Test suit: TS.001 <a name="TS.001"></a>
| Test case ||
| -- | -- |
| ID: | TC.001.001 |
| Name: | Add/Remove device |
| Req.-ID: | LF10 |
| Description: | The test case verifies the correct functionality of the adding and removing of a device in the Omlox-service. It verifies that no device can be added when list of devices reaches its defined maximum. |

**Test steps**
| Step | Action | Expected Result |
| -- | -- | -- |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device |
| 2 | Fill in the dataset from TD.001. Click on button "Add Device" | With the valid parameters a new device is added to the device list. If device list reaches maximum no device can be added. |
| 3 | Click on the check box of the used Name from the Testdata TD.001 | Device is selected. |
| 4 | Click on the button "Remove Device" | Device is removed from the device list. |

**Testdata TD.001**
| Data set | Name | Latitude | Longitude | Validation |
| -- | -- | -- | -- | -- |
| 1 |  | 0 | 0 | invalid |
| 2 | test10 | 0 | 0 | valid |
| 3 | "a!{"j# | 0 | 0 | valid |


## 8.2 Test suit: TS.002 <a name="TS.002"></a>
## 8.2.1 Test case: TC.002.001 <a name="TC.002.001"></a>
| Test case ||
| -- | -- |
| ID: | TC.002.001 |
| Name: | Update location manually |
| Req.-ID: | LF20  |
| Description: | The test case verifies the correct functionality of the adding or updating of a location to a device when data is added manually. |

**Test steps**
| Step | Action | Expected Result|
| -- | -- | -- |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device |
| 2 | Click on the text fields behind the labels named in the dataset and fill in dataset from TD.002. Click on the button "Get Long/Lat" | Longtidude and Latitude are filled in. |
| 3 | Click on button "Add Device" | In the case of valid coordinates the location is added to the device |
| 4 | Click on the check box of the used Name from the Testdata TD.002.001 | Device is selected. |
| 5 | Click on button "Show Location" | List of locations of the selected device is shown. New location appears in the list. |

**Testdata TD.002.001**
| Data set | Name | Street | Nr | City | Postal Code | State | Country | Validation |
| -- | -- | -- | -- | -- | -- | -- | -- | -- |
| 1 | test20 | rotebühlstraße | 41 | Stuttgart | 70178 |  | Deutschland | valid |
| 2 | test21 | rotebühlstraße  | 41 |  |  |  |  | invalid |
| 3 | test22 |  |  |  |  |  |  | invalid |


## 8.2.2 Test case: TC.002.002 <a name="TC.002.002"></a>
| Test case ||
| -- | -- |
| ID: | TC.002.002 |
| Name: | Update location automatically |
| Req.-ID: | LF20 |
| Description: | The test case verifies the correct functionality of the adding or updating of a location to a device when data is received automatically. |

**Test steps**
| Step | Action | Expected Result |
| -- | -- | -- |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device |
| 2 | Click on the text field behind the label name, fill in dataset from TD.003 and click on "Get Coordinates" | Data in text field latitude and longitude are automatically filled in. |
| 3 | Click on button "Add Device" | With the valid parameters a new device is added to the device list. If device list reaches maximum no device can be added. |
| 4 | Click on the check box of the used Name from the Testdata TD.002.002 | Device is selected. |
| 5 | Click on button "Show Location" | List of locations of the selected device is shown. New location appears in the list. |

**Testdata TD.002.002**
| Data set | Name | Validation |
| -- | -- | -- |
| 1 | test25 | valid |


## 8.3 Test suit: TS.003 <a name="TS.003"></a>
| Test case ||
| -- | -- |
| ID: | TC.003.001 |
| Name: | Show location on map |
| Req.-ID: | LF30 |
| Description: | The test case verifies the correct functionality of the viewing of the position of a device-location from the list of locations in Google Maps. |

**Test steps**
| Step | Action | Expected Result|
| -- | -- | -- |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device |
| 2 | Click on the text field behind the label name, fill in dataset from TD.003 and click on "Get Coordinates" | Data in text field latitude and longitude are automatically filled in. |
| 3 | Click on button "Add Device" | With the valid parameters a new device is added to the device list. If device list reaches maximum no device can be added. |
| 4 | Click on the check box of the used Name from the Testdata TD.003 | Device is selected. |
| 5 | Click on button "Update Location" | Window opens with Text fields for data needed to Update a new location. |
| 6 | Click on "Get Coordinates" | Data in text field latitude and longitude are automatically filled in. |
| 7 | Click on button "Update Device" | Window closes and location is added to device. |
| 8 | Click on the check box of the used Name from the Testdata TD.003 | Device is selected. |
| 9 | Click on button "Show Location" | List of locations of the selected device is shown. New location appears in the list. If list of locations reaches maximum no location can be added. |

**Testdata TD.003**
| Data set | Name | Validation |
| -- | -- | -- |
| 1 | test40 | valid |

## 8.4 Test suit: TS.004 <a name="TS.004"></a>
| Test case ||
| -- | -- |
| ID: | TC.004.001 |
| Name: | Show location on map |
| Req.-ID: | LF40 |
| Description: | The test case verifies the correct functionality of the viewing of the position of a device-location from the list of locations in Google Maps. |

**Test steps**
| Step | Action | Expected Result |
| -- | -- | -- |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device |
| 2 | Click on the text field behind the label name, fill in dataset from TD.004 and click on "Get Coordinates" | Data in text field latitude and longitude are automatically filled in. |
| 3 | Click on button "Add Device" | With the valid parameters a new device is added to the device list. If device list reaches maximum no device can be added. |
| 4 | Click on the check box of the used Name from the Testdata TD.004 | Device is selected. |
| 5 | Click on button "Show Location" | List of locations of the selected device is shown. New location appears in the list. |
| 6 | Click on the checkbox in front of the latitude and longitude from the updated location. | Location is selected. |
| 7 | Click on the button "show on Map" | Google Maps with a location marker of the selected location opens. |

**Testdata TD.004**
| Data set | Name | Validation |
| -- | -- | -- |
| 1 | test40 | valid  |

## 8.5 Test suit: TS.005 <a name="TS.005"></a>
| Test case ||
| -- | -- |
| ID: | TC.005.001 |
| Name: | Show location on map |
| Req.-ID: | LF50 |
| Description: | The test case verifies the correct functionality of showing the user-documentation|

**Test steps**
| Step | Action | Expected Result |
| -- | -- | -- |
| 1 | Click on button "Show User Doc" | Browser opens with user-documentation. |

## 9. References <a name="ref"></a>
| Number | link |
| -- | -- |
| 1 | https://github.com/TINF20C/Team_3_OMLOX_als_PC-Dienst/wiki/SRS:-Software-Requirements-Specification |
| 2 | https://github.com/TINF20C/Team_3_OMLOX_als_PC-Dienst/wiki/STR:-System-Test-Report |
