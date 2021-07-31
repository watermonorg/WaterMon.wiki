Portable Water Test Kits based on waterborne hydrogen sulfide (H2S) indicator bacteria for carrying out the bacteriological examination of drinking water for the presence of faecal coliform are available at an economical price. The results from these kits are inferred based on visual indicators such as colour change over long periods [24-48 hours]. The results vary based on environmental factors such as temperature.

Portable Water Test Kits although functional, economical are cumbersome to use. Also, there is no standard co-relation of the data from various tests to generate actionable insights. E.g.Water Quality tests for a specific region.

## Challenges

Water bacteria detection test is expected to be carried out in "sterile and aseptic" conditions. Failure to meet these may result in a false-positive result. The ready to use H2S Water Test Kits consist of glass ampoule filled in a nitrogen atmosphere which is sealed and sterilised. The requirement is for a sterile environment with the required media for detecting bacteria in water economically is satisfied by the ampoule. Hence used it as it is.

The automation of the interpretation of results and creating a favourable environment for
effective detection is the focus of the Project.

Major variables are-
* Lighting Conditions
* Temperature
* Sensor Skews

## Project WaterMon: 
Fix challenges for effective utilisation of Water Test Kits. The method is designed using easily available components and an analytics framework to be crowd-sourced. It can be handled by groups such as school students, communities enabling them to be stakeholders in environmental management.

## Solution Overview:
* IoT Model: Automated Water Testing device is built with a microcontroller, sensor components to function with the readily available manual Water Testing Kits. The device is connected to the cloud for reports and data correlation.
* ML-based Analytical method: To estimate drinking-water quality, co-relate data from different sources to generate insights for actions.

# Our Solution
## Enclosure Design

![](https://static.wixstatic.com/media/c1b87b_379d1d9663394862b9631efba3bf673a~mv2.jpeg/v1/fill/w_460,h_614,al_c,lg_1,q_80/Image%2012-01-20%20at%2011_12%20AM.webp)

The ampoule glass bottle has a paper label covering the side. Positioning the colour sensor on the side will obstruct the reading unless the user positions it to an area with no label. I experimented with various options for enclosure design with the following requirements.
1. Minimize the ambient light variations: Prevent the ambient light impact on the colour sensor reading.
2. Position for accurate reading: Designing the sensor position to face the bottom of the glass bottle.
3. Incubation: Experimenting with options to maintain the thermal environment

Option 1: Thermoelectric Peltier cooler or generator TEC1-12706: Create a temperature differential on each side. One side gets hot and the other side gets cool. Designed for cooling and heating up to 90 degree Celsius applications

Option 2: Heating pads constructed using a mesh of Polyester filament and Micro Metal Conductive Fibre folded into a protective Polyamide Film. These are 
low power, flexible operation at 5V.

## Solution Features:

![](https://static.wixstatic.com/media/c1b87b_45ab43437bef4ec9aae2f2c508dfb264~mv2.jpeg/v1/fill/w_444,h_375,al_c,lg_1,q_80/Image%2012-01-20%20at%2011_01%20AM.webp)

1. Automate reading the results from Water Testing kits using multiple sensors. E.g. Colour, Turbidity.
2. Enclosure for the sensors to minimize variations due to environmental factors, a user interface to enable results monitoring, calibration for each test.
3. Function without the internet to provide results locally and store data for future upload to the cloud.
4. Cloud platform for Reports, further analysis, research. Learning from data, correlating the results of the test with the global standards of pure drinking water.
5. A framework to learn, to test water community water bodies, contribute to improving community water sources.

## Device design:  
·    Built with easily available low cost components.
·    Create enclosure for colour sensor to minimise environmental factors.
·    Work without internet to provide results locally and store data for future upload to cloud.
·    Interface to enable results monitoring, calibration for each test.

Device Features:
·    Microcontroller
·    Colour Sensor to detect colour change in the ampoule.
·    Heating pad to maintain temperature.
·    Enclosure with, Borosil beaker.
·    UI to configure, calibrate

