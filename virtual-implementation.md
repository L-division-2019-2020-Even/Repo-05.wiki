## Bill of materials

|Sl.no|Part name|Material from which the part is made up of|Specifications of part|Quantity required|Fabrication process(if needed)|
|---|---|---|---|---|---|
|1|Micro controller|Arduino Mega|AT2560|1|-
|2|LED Display|-|TM-1637(42 X 24 X 12)mm|1|-
|3|PIR Sensor|-|HC-SR501|10|-
|4|DC geared motor|-|12 V,8 RPM|1|-
|5|Temperature Sensor|-|LM35|1|-
|6|Sound Sensor|-| -  |1|-
|7|Speaker|-|5 Watt   |1|-
|8|LDR sensor|-| - |1|-
|9|LED's|-| 5 V |30|-
|10|Foam sheet(for the design that is mounted at the top end of cylinder)|-|30 x 30 sq cm|1|Laser cutting
|11|Acrylic sheet(for the middle part of cylinder)|Thickness(2 mm),30 x 30 sq cm|1|Bending and Laser cutting
|12|Battery(Rechargeable)|-|9 V|1|-
|13|Nylon Rod|-|20 mm|1|-
|14|Motor clamp|-| - |1|-


## Electronic Circuit Diagram
![image](https://user-images.githubusercontent.com/59824171/74873644-9859d000-5385-11ea-8a0c-d3fc2743cf13.png)

## Flowchart
![Untitled Diagram (2) (1) (1)](https://user-images.githubusercontent.com/59824171/75664148-006ab900-5c98-11ea-9b93-d66eb61bf676.jpg)


# Integration
## Sub system 1:Play music(music player)
|Interactions|Sub system:Flickering of light|Sub system:Display temperature|
|---|---|---|
|Data interaction|    0  |  0   |
|Material interaction|  0   |  0 |
|Spatial interaction|   1  |  0  |

## Sub system 2:Flickering of light
|Interactions|Sub system:Play music(music player)|Sub system:Display temperature|
|---|---|---|
|Data interaction| 0    |  0   |
|Material interaction|  0   | 0  |
|Spatial interaction|   1  |   1 |

## Sub system 3:Display temperature
|Interactions|Sub system:Play music(music player)|Sub system:Flickering of light|
|---|---|---|
|Data interaction|   0   | 0     |
|Material interaction|  0   | 0  |
|Spatial interaction|  0   |   1 |

## 3-D Model

![](![3d 1](https://user-images.githubusercontent.com/60101941/79462806-9faff980-8015-11ea-8f98-e10833f4d8fe.png))

![](![3d 2](https://user-images.githubusercontent.com/60101941/79462857-b5bdba00-8015-11ea-9f97-3f96c47cc678.png))








                 