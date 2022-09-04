# PCBs

The PCBs for Version 1.0 of the Conejo were fabricated at JLCPCB, making use of their 4-layer JLC3313 stackup, an ENIG-RoHS surface finish, with black solder mask and white silkscreen. While more expensive, this specific stackup is justified by the board's reversible design, where the USB-C port can be soldered on the top side of either the left or right half of the keyboard. Compared to their JLC7628 stackup, JLC3313 allows for a smaller trace width on the USB data lines while maintaining their required 90-ohm differential impedance with 6mil spacing.

![image](https://user-images.githubusercontent.com/27038994/188300323-b66d307d-e015-4518-b6ce-9b82b0923447.png)

Although the included USB 2.0 full-speed on the nRF52840 doesn't have as strict impedance requirements as higher-speed USB interfaces, the smaller trace width is also a nice-to-have when maintaining 2-3 line widths of spacing between neighbouring traces.

It has also been brought to my attention that it may have been significantly less expensive if I were to have designed different 2-layer designs for each half of the Conejo (in addition to _not_ opting for the extra-fancy gold finish or the FR4-TG155). While this may be true (still have yet to test this hypothesis), one observation that I have for most 2-layer designs is the prevalence of discontinuities in their return current planes. Generally speaking, most keyboard designs work fine in spite of their ultra-tight routing (~6/6mil width/spacing).

# Cases

![image](https://user-images.githubusercontent.com/27038994/188331303-5956d665-2766-4c35-901b-09dfe94f78e1.png)

The Conejo's cases were designed in Onshape and have been exported as `.3mf`s for FDM 3D printing. The following settings were used in Creality (Cura) Slicer when printing on the Creality CR6-SE with Overture Black PLA:
- 0.12mm Layer Height
- 15% Gyroid Infill
- 7 top/bottom layers, Wall Line Count of 3
- 200°C Printing Temperature, 60°C Build Plate Temperature

The 3.5mm diameter holes were filled with [M2.5x3.5x3.0 heat-set inserts](https://www.aliexpress.com/item/1005002072644387.html?spm=a2g0o.order_list.0.0.6e2e1802h53uoV), which were paired with [5mm-long M2.5 screws](https://www.aliexpress.com/item/32581771052.html?spm=a2g0o.order_list.0.0.6e2e1802h53uoV) to mount the PCBs inside of the cases.