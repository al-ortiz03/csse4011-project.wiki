# Description
Defective goods are an inevitable part of manufacturing products, especially when it comes to large scale automated production lines. It is important to monitor the quality of goods being produced, both for customer satisfaction and to detect faulty manufacturing equipment. Automating this process is very common today, making use of various sensors, computer vision models, and automated test rigs. This project will explore the use of sensors to ensure a given product’s attributes are within tolerance and monitor production trends to predict faulty equipment.

## Design Task 1: Product Categorisation
Sensors will be used to categorise objects into one of three categories: product one, product two, and defective product. Product attributes such as dimensions, mass and colour will be used to categorise each sample. If the sample is not within tolerances, it will be deemed defective. Defective products must trigger an audio or visual cue to alert floor technicians.

**Product Specifications**

|     | **Product one** | **Product two** |
| --- | --- | --- |
| **Length** | 10cm +/- 1cm | 15cm |
| **Width** | 20cm | 30cm |
| **Mass** | 3kg +/- 0.25kg | 5kg |
| **Colour** | White | Black |


## Design Task 2: Production Line Data Analytics

Defects are to be expected during mass production. However, frequent defects can be a sign of faulty manufacturing equipment. A log of each sample’s attributes will need to be kept so defect details and rates and can be monitored. This will need to be displayed on a dashboard which highlights what is going wrong with the products and the current suspected status of production equipment. Graphs should be used for data visualisation (continuous monitoring of average of each attribute) and warning messages should be displayed for user assistance.

Sample warning messages:

**_Alert:_** _In the past 3 days of production, 15% of samples are 2cm too wide on average._  **_Suggested fix:_** _Recalibrate laser cutter._

**_Alert:_** _Samples dropping below acceptable mass._  **_Suggested fix:_** _Refill resin dispenser tank._

|     | **Production Equipment** | **Fix** |
| --- | --- | --- |
| **L/W** | Laser Cutter | Recalibrate |
| **Mass** | Resin dispenser | Refill / Top up |
| **Colour** | Spray painter | Replace canister |


## Requirements & Deliverables

**Design Task 1**

1. Detect the sample length and width reliably within a 1cm tolerance.
2. Detect the sample mass reliably within a 0.25kg tolerance.
3. Detect the sample colour reliably.
4. Categorise the product as product 1, 2 or defective reliably.

**Design Task 2**

1. Keep a log of each measured sample’s attributes in a secure manner.
2. Monitor production line data and display in a readable, user-friendly manner.
3. Process data to recognise recurring product defects and use an algorithm to predict faulty production equipment.