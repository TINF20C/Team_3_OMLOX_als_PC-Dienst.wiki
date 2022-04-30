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
| LF10 | Add/Remove device and show user-documentation | A | TS.FEATURE.001 |
| LF20 | Update location manually | A | TS.FEATURE.002 |
| LF30 | Update location automatically | A | TS.FEATURE.003 |
| LF40 | Shown location and its accuracy | A | TS.FEATURE.004 |
| LF50 | Default settings and limitations | A | TS.FEATURE.005 |

## 4. Test Preparation Strategy <a name="prepstr"></a>
The four basic functionalities of the Omlox-service are separately tested. Only the "view user-documentation" is tested together with the device because of the simplicity of its testing (one button click).
1. Adding and Removing of a device and view documentation
2. Getting a location of a device and updating it to this device location list
3. Show location of device in Google Maps

The two different cases of getting a location of a device are separated between of manually or automatically getting.

Additionally is the default handling and limitation of the inputs tested.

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
| TS.FEATURE.001 | Device and user-doc | Aaron Kupries | -- | Aaron Kupries |
| TS.FEATURE.002 | Add location  | Aaron Kupries | -- | Aaron Kupries |
| TS.FEATURE.003 | Add location | Aaron Kupries | -- | Aaron Kupries |
| TS.FEATURE.004 | Location accuracy | Aaron Kupries | -- | Aaron Kupries |
| TS.FEATURE.005 | Edge cases | Aaron Kupries | -- | Aaron Kupries |

## 8. Test Cases <a name="cases"></a>
| Test case ||
| -- | -- |
| ID: | TS.FEATURE.001 |
| Name: | Add/Remove device and show user-documentation |
| Req.-ID: | 1 |
| Description: | The test case verifies the correct functionality of the adding and removing of a device in the Omlox-service. <br/> It verifies that after the adding of a device when the list of devices reaches its maximum no action is happening |
| Teststeps |
| Step | Action | Expected Result |
| 1 | ... | ... |

| Testdata | TD.001 |
| -- | -- |
| Dataset | ... | ... | ... |
