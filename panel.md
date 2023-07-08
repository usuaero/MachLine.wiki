The panel module (```panel_mod```) is contained in ```panel.f95```. It contains the ```panel``` type and all its bound procedures, along with the ```integrals``` and ```dod``` container types.

## ```panel``` Type
```panel``` contains all information about a given panel and procedures for calculating the panel's geometry and influence.

## ```integrals``` Type
```integrals``` stores the F(M,N,K) and H(M,N,K) integrals necessary for calculating the source and doublet influences of a panel on a point.

## ```dod``` Type
```dod``` stores information telling if/how a given panel falls in the domain of dependence of a given point. This is used only for supersonic calculations.