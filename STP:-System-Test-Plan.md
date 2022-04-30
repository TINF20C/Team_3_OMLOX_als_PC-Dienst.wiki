# Table of contents
> - [1. Introduction](#intro)
> - [2. Test Objects](#testobj)
> - [3. Features](#features)
> - [4. Test Preparation Strategy](#prepstr)
> - [5. Test Execution Strategy](#exestr)
> - [6. Test Equipment](#equip)
> - [7. Test Planning](#planning)
> - [8. Test Cases](#cases)

## Change log
| Version | Date | Author | Comment |
| -- | -- | -- | -- |
| V0.1  | 27.04.2022 | Aaron Kupries | created |
| V0.2  | 29.04.2022 | Aaron Kupries | first draft|

## 1. Introduction <a name="intro"></a>
In the System Test Plan is the analytical and strategic way of the system testing described.


## 2. Test Objects <a name="testobj"></a>
| Ref.ID. | Product Number | Product Name | Product Description |
| -- | -- | -- | -- |
| 1 | Version | Omlox-service | Communicate with Omlox-Hub and show location of devices |

## 3. Features <a name="features"></a>
| ID | Functionality | Priority | Testsuite ID|
| -- | -- | -- | -- |
| LF10 | Adding/Removal of a device | A | TS.001 |
| LF20 | Update location manually | A | TS.002 |
| LF30 | Update location automatically | A | TS.003 |
| LF40 | Show location and accuracy of location | A | TS.004 |
| LF50 | show user-documentation | A | TS.005 |

## 4. Test Preparation Strategy <a name="prepstr"></a>
The four required functionalities of the Omlox-service are separately tested.
1. Handling of devices: adding and removing of a device
2. Getting a location of a device and updating it to the device location list
3. Show location of device in Google Maps
4. View user-documentation

The two different cases of getting a location of a device are separated between of manually or automatically getting of the location.


## 5. Test Execution Strategy <a name="exestr"></a>
The required functionalities stated in the SRS of the application. Every implementation of those different functionalities and their different cases were tested.
After the bug fixes of all failed Test Cases those Test Cases were tested again.


## 6. Test Equipment <a name="equip"></a>
For the testing required is:

* A Laptop with GPS
* Installed Omlox PC-service
* Internet Connection

## 7. Test Planning <a name="planning"></a>
| Testsuite | Test Objective | Testplan Creator | Testplan Reviewer | Tester |
| -- | -- | -- | -- | -- |
| TS.001 | Handling of devices | Aaron Kupries | -- | Aaron Kupries |
| TS.002 | Add location  | Aaron Kupries | -- | Aaron Kupries |
| TS.003 | Add location | Aaron Kupries | -- | Aaron Kupries |
| TS.004 | Location accuracy | Aaron Kupries | -- | Aaron Kupries |
| TS.005 | user-documentation | Aaron Kupries | -- | Aaron Kupries |

## 8. Test Cases <a name="cases"></a>
Test suit: TS.FEATURE.001
| Test case ||
| -- | -- |
| ID: | TC.001.001 |
| Name: | Add/Remove device |
| Req.-ID: | 1 |
| Description: | The test case verifies the correct functionality of the adding and removing of a device in the Omlox-service. It verifies that no device can be added when list of devices reaches its defined maximum. |

| Test steps |||
| -- | -- | -- |
| Step | Action | Expected Result |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device |
| 2 | Click on the text field behind the label name, fill in dataset from TD.001 and click on "Get Coordinates" | Data in text field latitude and longitude are automatically filed in. |
| 3 | Click on button "Add Device" | With the valid parameters a new device is added to the device list. If device list reaches maximum no device can be added. |
| 4 | Click on the check box of the used Name from the Testdata TD.001 | Device is selected. |
| 5 | Click on the button "Remove Device" | Device is removed from the device list. |

Testdata TD.001
| Data set | Name | Expected Result |
| -- | -- | -- |
| 1 |  | FAIL |
| 2 | my test device | PASS |
| 3 | "a!{"j# | PASS |


Test suit: TS.FEATURE.002
| Test case ||
| -- | -- |
| ID: | TC.002.001 |
| Name: | Update location manually |
| Req.-ID: | 2 |
| Description: | The test case verifies the correct functionality of the adding or updating of a location to a device when data is added manually. |

| Test steps |||
| -- | -- | -- |
| Step | Action | Expected Result |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device |
| 2 | Click on the text fields behind the labels named in the dataset and fill in dataset from TD.002. Click on the button "Get Long/Lat" | Longtidude and Latitude are filled in. |
| 3 | Click on button "Add Device" | In the case of valid coordinates the location is added to the device |
| 4 | Click on the check box of the used Name from the Testdata TD.002 |  |
| 5 | Click on button "Show Location |

Testdata TD.002 
| Data set | Name | Street | Nr | City | Postal Code | State | Country | Expected Result |
| -- | -- | -- | -- | -- | -- | -- | -- | -- |
| 1 | test1 | rotebühlstraße | 41 | Stuttgart | 70178 |  | Deutschland | PASS |
| 2 | test2 | rotebühlstraße  | 41 |  |  |  |  | FAIL |
| 3 | test3 |  |  |  |  |  |  | FAIL |


Test suit: TS.FEATURE.003
| Test case ||
| -- | -- |
| ID: | TC.003.001 |
| Name: | Update location automatically |
| Req.-ID: | 3 |
| Description: | The test case verifies the correct functionality of the adding or updating of a location to a device when data is received automatically. |

| Test steps |||
| -- | -- | -- |
| Step | Action | Expected Result |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device |
| 2 | Click on the text fields behind the labels named in the dataset and fill in dataset from TD.002. Click on the button "Get Long/Lat" | Longtidude and Latitude are filled in. |
| 3 | Click on button "Add Device" | With the valid parameters a new device is added to the device list. If device list reaches maximum no device can be added. |

Testdata TD.002 
| Data set | Street | Nr | City | Postal Code | State | Country | Expected Result |
| -- | -- | -- | -- | -- | -- | -- | -- |
| 1 | rotebühlstraße | 41 | Stuttgart | 70178 |  | Deutschland | PASS |
| 2 | rotebühlstraße  | 41 |  |  |  |  | FAIL |
| 3 |  |  |  |  |  |  | FAIL |

