STR: System Test Report

# Table of contents
> - [1. Introduction](#intro)
> - [2. Definitions](#def)
> - [3. Test Objects](#testobj)
> - [4. Test Equipment](#equip)
> - [5. Test Cases](#cases)
>    - [5.1 TS.001](#TS.001)
>    - [5.2 TS.002](#TS.002)
>      - [5.2.1 TC.002.001](#TC.002.001)
>      - [5.2.2 TC.002.002](#TC.002.002)
>    - [5.3 TS.003](#TS.003)
>    - [5.4 TS.004](#TS.004)
>    - [5.5 TS.005](#TS.005)
> - [6. References](#ref)
## Change log
| Version | Date | Author | Comment |
| -- | -- | -- | -- |
| V0.1  | 29.04.2022 | Aaron Kupries | created |
| V0.2  | 30.04.2022 | Aaron Kupries | final draft |

## 1. Introduction <a name="intro"></a>
In the System Test Report (STR) are the results of the system testing documented.
The planning of those tests and its considerations are included in the System Test Plan (STP).

## Definitions <a name="def"></a>

## 3. Test Objects <a name="testobj"></a>
| Ref.ID. | Product Number | Product Name | Product Description |
| -- | -- | -- | -- |
| 1 | Version | Omlox-service | Communicate with Omlox-Hub and show location of devices |

## 4. Test Equipment <a name="equip"></a>
For the testing required is:

* A Laptop with GPS
* Installed Omlox PC-service
* Internet Connection

## 5. Test Cases <a name="cases"></a>
## 5.1 Test Suite: TS.001 <a name="TS.001"></a>
| Test Case ||
| -- | -- |
| ID: | TC.001.001 |
| Name: | Add/Remove device |
| Req.-ID: | LF10 |
| Description: | The Test Case verifies the correct functionality of the adding and removing of a device in the Omlox-service. |
| Tester: | Aaron Kupries |
| Date: | 02.05.2022 |
| Testdata 1: | Pass |
| Testdata 2: | Pass |
| Testdata 3: | Pass |


**Test steps**
| Step | Action | Expected Result | Actual Result |
| -- | -- | -- | -- |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device | Window opens with Text fields for data needed to Add a new device |
||| If this device already added error message pops up. | If this device already added error message pops up. |
| 2 | Fill in the dataset from TD.001. Click on button "Add Device" | A new device is added to the device list. | A new device is added to the device list. |
||| If device list reaches maximum no device can be added. | If device list reaches maximum no device can be added. |
||| If no device name filled in button not clickable. | If no device name filled in button not clickable. |
| 3 | Click on the check box of the used Name from the Test Data TD.001 | Device is selected. | Click on the check box of the used Name from the Test Data TD.001 | Device is selected. |
| 4 | Click on the button "Remove Device" | Device is removed from the device list. | Click on the button "Remove Device" | Device is removed from the device list. |

## 5.2 Test Suite: TS.002 <a name="TS.002"></a>
## 5.2.1 Test Case: TC.002.001 <a name="TC.002.001"></a>
| Test Case ||
| -- | -- |
| ID: | TC.002.001 |
| Name: | Update location manually |
| Req.-ID: | LF20  |
| Description: | The Test Case verifies the correct functionality of the adding or updating of a location to a device when data is added manually. |
| Tester: | Aaron Kupries |
| Date: | 02.05.2022 |
| Testdata 1: | Pass |
| Testdata 2: | Pass |
| Testdata 3: | Pass |

**Test steps**
| Step | Action | Expected Result | Actual Result |
| -- | -- | -- | -- |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device. | Window opens with Text fields for data needed to Add a new device. |
||| If this device already added error message pops up. | If this device already added error message pops up. |
| 2 | Click on the text fields behind the labels named in the dataset and fill in dataset from TD.002. Click on the button "Get Long/Lat" | Longitude and Latitude are filled in. | Longitude and Latitude are filled in. |
||| If no data filled in button is not clickable. | If no data filled in button is not clickable. |
| 3 | Click on button "Add Device" | A new device is added to the device list. | A new device is added to the device list. |
||| If device list reaches maximum no device can be added. | If device list reaches maximum no device can be added. |
||| If no device name filled in button not clickable. | If no device name filled in button not clickable. |
| 4 | Click on the check box of the used Name from the Test Data TD.002.001 | Device is selected. | Device is selected. |
| 5 | Click on button "Show Location" | List of locations of the selected device is shown. New location appears in the list. | List of locations of the selected device is shown. New location appears in the list. |

## 5.2.2 Test Case: TC.002.002 <a name="TC.002.002"></a>
| Test Case ||
| -- | -- |
| ID: | TC.002.002 |
| Name: | Update location automatically |
| Req.-ID: | LF20 |
| Description: | The Test Case verifies the correct functionality of the adding or updating of a location to a device when data is received automatically. |
| Tester: | Aaron Kupries |
| Date: | 02.05.2022 |
| Testdata 1: | Pass |

**Test steps**
| Step | Action | Expected Result | Actual Result |
| -- | -- | -- | -- |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device | Window opens with Text fields for data needed to Add a new device |
||| If this device already added error message pops up. | If this device already added error message pops up. |
| 2 | Click on the text field behind the label name, fill in dataset from TD.003 and click on "Get Coordinates" | Data in text fields latitude and longitude are automatically filled in. | Data in text field latitude and longitude are automatically filled in. |
| 3 | Click on button "Add Device" | A new device is added to the device list. | A new device is added to the device list. |
||| If device list reaches maximum no device can be added. | If device list reaches maximum no device can be added. |
||| If no device name filled in button not clickable. | If no device name filled in button not clickable. |
| 4 | Click on the check box of the used Name from the Testdata TD.002.002 | Device is selected. | Device is selected. |
| 5 | Click on button "Show Location" | List of locations of the selected device is shown. New location appears in the list. | List of locations of the selected device is shown. New location appears in the list. |

## 5.3 Test Suite: TS.003 <a name="TS.003"></a>
| Test Case ||
| -- | -- |
| ID: | TC.003.001 |
| Name: | Show location on map |
| Req.-ID: | LF30 |
| Description: | The Test Case verifies the correct functionality of the viewing of the position of a device-location from the list of locations in Google Maps. |
| Tester: | Aaron Kupries |
| Date: | 02.05.2022 |
| Testdata 1: | Pass |

**Test steps**
| Step | Action | Expected Result | Actual Result |
| -- | -- | -- | -- |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device | Window opens with Text fields for data needed to Add a new device |
||| If this device already added error message pops up. | If this device already added error message pops up. |
| 2 | Click on the text field behind the label name, fill in dataset from TD.003 and click on "Get Coordinates" | Data in text field latitude and longitude are automatically filled in. | Data in text fields latitude and longitude are automatically filled in. |
| 3 | Click on button "Add Device" | A new device is added to the device list. | A new device is added to the device list. |
||| If device list reaches maximum no device can be added. | If device list reaches maximum no device can be added. |
||| If no device name filled in button not clickable. | If no device name filled in button not clickable. |
| 4 | Click on the check box of the used Name from the Testdata TD.003 | Device is selected. | Device is selected. |
| 5 | Click on button "Update Location" | Window opens with Text fields for data needed to Update a new location. | Window opens with Text fields for data needed to Update a new location. |
| 6 | Click on "Get Coordinates" | Data in text fields latitude and longitude are automatically filled in. | Data in text fields latitude and longitude are automatically filled in. |
| 7 | Click on button "Update Device" | Window closes and location is added to device. | Window closes and location is added to device. |
| 8 | Click on the check box of the used Name from the Testdata TD.003 | Device is selected. | Device is selected. |
| 9 | Click on button "Show Location" | List of locations of the selected device is shown. New location appears in the list.| List of locations of the selected device is shown. New location appears in the list. |
||| If list of locations reaches maximum no location can be added. | If list of locations reaches maximum no location can be added. |

## 5.4 Test Suite: TS.004 <a name="TS.004"></a>
| Test Case ||
| -- | -- |
| ID: | TC.004.001 |
| Name: | Show location on map |
| Req.-ID: | LF40 |
| Description: | The Test Case verifies the correct functionality of the viewing of the position of a device-location from the list of locations in Google Maps. |
| Tester: | Aaron Kupries |
| Date: | 02.05.2022 |
| Testdata 1: | Pass |

**Test steps**
| Step | Action | Expected Result | Actual Result |
| -- | -- | -- | -- |
| 1 | Click on button "Add Device" | Window opens with Text fields for data needed to Add a new device | Window opens with Text fields for data needed to Add a new device |
||| If this device already added error message pops up. | If this device already added error message pops up. |
| 2 | Click on the text field behind the label name, fill in dataset from TD.004 and click on "Get Coordinates" | Data in text fields latitude and longitude are automatically filled in. | Data in text fields latitude and longitude are automatically filled in. |
| 3 | Click on button "Add Device" | A new device is added to the device list. | A new device is added to the device list. |
||| If device list reaches maximum no device can be added. | If device list reaches maximum no device can be added. |
||| If no device name filled in button not clickable. | If no device name filled in button not clickable. |
| 4 | Click on the check box of the used Name from the Testdata TD.004 | Device is selected. | Device is selected. |
| 5 | Click on button "Show Location" | List of locations of the selected device is shown. New location appears in the list. | List of locations of the selected device is shown. New location appears in the list. |
| 6 | Click on the checkbox in front of the latitude and longitude from the updated location. | Location is selected. | Location is selected. |
| 7 | Click on the button "show on Map" | Google Maps with a location marker of the selected location opens. | Google Maps with a location marker of the selected location opens. |

## 5.5 Test Suite: TS.005 <a name="TS.005"></a>
| Test Case ||
| -- | -- |
| ID: | TC.005.001 |
| Name: | Show location on map |
| Req.-ID: | LF50 |
| Description: | The Test Case verifies the correct functionality of showing the user-documentation |
| Tester: | Aaron Kupries |
| Date: | 02.05.2022 |
| Test: | Pass |

**Test steps**
| Step | Action | Expected Result | Actual Result |
| -- | -- | -- | -- |
| 1 | Click on button "Show User Doc" | Browser opens with user-documentation. | Browser opens with user-documentation. |

## 6. References <a name="ref"></a>
| Number | link |
| -- | -- |
| 1 | https://github.com/TINF20C/Team_3_OMLOX_als_PC-Dienst/wiki/STP:-System-Test-Plan |