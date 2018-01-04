# MatrixPilot / UAV Dev Board
![https://dlnmh9ip6v2uc.cloudfront.net//images/products/1/1/7/0/3/11703-01a.jpg](https://dlnmh9ip6v2uc.cloudfront.net//images/products/1/1/7/0/3/11703-01a.jpg)

The UAV Dev Board, originally designed and open sourced by Bill Premerlani, is an IMU-based development platform for building controllers for Unmanned Aerial Vehicles.  This site hosts the development of the MatrixPIlot UAV code that runs on this board, allowing it to stabilize an airplane, maintain altitude, and navigate to specific locations, or back to the launch site.

The [UAV Dev Board from Spark Fun](https://www.sparkfun.com/products/11703) has been retired. The UDB5 is an open source hardware design, and some members of the group are fabricating new boards using [MacroFab](https://macrofab.com/).

* You can now buy a UDB5mini board (a UDB5-compatible board with a smaller footprint than the original, designed by Ben Levitt) from [Octopilot Electronics](https://octopilot.com/).

* You can still buy an AUAV3 Dev Board from Nick Arsov: 
[International Site](http://arsovtech.com/?p=1257).
[USA Site](http://www.auav.co/product-p/auav3.htm)

If you buy a UAV Dev Board, and are interested in hearing about upcoming changes, or want to participate in or influence future development, we strongly urge you to join the [UAV Dev Board Discussion List](http://groups.google.com/group/uavdevboard).

There is a large amount of historical information about this project on the original community platform on the [DIY Drones site](http://diydrones.com/page/uav-devboard).


## News
**MatrixPilot 5.0.2 Released - Fri 3, March, 2017**
This was primarily a bug fix release. The on board barometer and magnetometer of the AUAV3 now work correctly when operating on the same I2C bus. Static Magnetometer offsets allow the HMC5883L to work correctly. More details on the [status page](ProjectStatus). The code is available from [here.](https://github.com/MatrixPilot/MatrixPilot/tree/MatrixPilot_5_0_2)

**MatrixPilot 5.0 Released - Thu 27, October, 2016**

The Helical Turns flight control is now used in Fly By Wire and Autonomous flight. We have migrated our code from Sourceforge to Github. Microchip's MPLAB-X IDE is now the standard IDE for developing the firmware. The legacy MPLAB IDE is no longer supported. More details are available the [status page](ProjectStatus). A demonstration video is available at [this location](https://vimeo.com/185340178#t=0m9s). The code is [here .](https://github.com/MatrixPilot/MatrixPilot/tree/MatrixPilot_5_0)

**[More News...](News)**


## Hardware Specifications
The UDB5 (UAV Development Board version 5) comes populated with a dsPIC33FJ256 CPU, and the MPU-6000, a MEMS 3-axis gyroscope and 3-axis accelerometer. 

It is intended for the do-it-yourselfer. By itself, it can be used to develop a three axis IMU controller. With the addition of a GPS receiver, it can be used to develop a UAV controller for an RC car, plane, or boat.  All firmware versions are compatible with the [EM506](https://www.sparkfun.com/products/12751), [EM406 GPS](http://www.sparkfun.com/commerce/product_info.php?products_id=465).  The new MatrixPilot firmware can also use the [uBlox 5H GPS](http://store.diydrones.com/ProductDetails.asp?ProductCode=SPK-GPS-GS407), and the [MediaTek GPS](http://store.diydrones.com/MediaTek_MT3329_GPS_10Hz_Adapter_Basic_p/mt3329-02.htm), but the developers currently recommend using the [EM506](http://www.sparkfun.com/commerce/product_info.php?products_id=465).

## Already Have a UAV Dev Board?
  * [Join the uavdevboard google group to follow the latest development](http://groups.google.com/group/uavdevboard)
  * [Get set up to program your UAV Dev Board with the latest firmware (PDF)](http://gentlenav.googlecode.com/files/PICProgrammingGettingStarted.pdf)
  * [How to get your UAV Dev Board set up, installed, and connected to the rest of your hardware](HowToInstall)
  * [How to configure the firmware for your plane](HowToConfigure)
  * [Troubleshooting problems with your UAV Dev Board](Troubleshooting)
  * [Contribute to the project](HowToContribute)


## Related Projects and Sites

  * [Buy a UAV Dev Board from SparkFun](https://www.sparkfun.com/)
  * [DIY Drones Community](http://diydrones.com/)