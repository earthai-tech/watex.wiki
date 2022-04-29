
## Synopsis and Goals  

The mission of the toolbox is to bring a piece of solution in a wide program of   **_WATER4ALL_** especially in Africa and participate in [Sustanaible Development Goals N6](https://www.un.org/sustainabledevelopment/development-agenda/) achievement. 

    **WATex-AI** has four (04) objectives:
    -  Contribute to selecting the best anomaly presumed to give a  suitable flow rate(FR) according
         to the type of hydraulic required for the targeted population.
    -  Intend to supply drinking water for regions faced with water scarcity by predicting FR before drilling  
         to limit the failures of drillings and dry boreholes.
    -  Minimize the risk of dry boreholes and failure drillings which lead to affordable project budget elaboration during the water campaigns. 
         Less expensive projects are economically profitable in terms of funding-raise from partners and organizations' aid.  
    -  Involve water sanitation for population welfare by bringing a piece solution to their daily problems.
        The latter goal should not be developed for the first release. 
   
Currently, the supervised part works properly and the development of unsupervised learning and deep 
learning part will be added as things progress. 

## Data preparation steps

Before taking advantage of WATex algorithms, especially when dealing with Electrical Resistivity Profile(ERP)
as well as the Vertical Electrical Sounding (VES) data, we need a few steps of data preparation. 
ERP and VES data straightforwardly collected from the field MUST be referenced. An example to how to
prepare ERP and VES data can be found in the `data/geof_data` directory. If ERP and VES are in the same Excel workbook in separate sheets,
use the tool in  `read_from_excelsheets` and `write_excel` from `watex.utils.ml_utils` to separate each ERP and VES 
by keeping the same location coordinate where the VES is done. 
A new directory `_anEX_` should be created with newly built data. Once the `build` is successfully done, the geoelectrical 
 features should be computed automatically. To have full control of your selected anomaly, the
 `lower`, `upper` (anomaly boundaries), and `se` or`ves|*|0` of selected anomaly should be specified on each 
 ERP survey line in Excel sheet (see `data/geof_data/XXXXXXX.csv`) then a new ExcelWorkbook `main.<name of survey area>.csv` should 
 be created. Once the features file is generated, now enjoy your End-to-End Machine Learning(ML) project with implemented algorithms.

## Code Snippet of fetching raw data 

```
>>> from watex.datasets import fetch_data 
>>> data = fetch_data('Bagoue original')[data]
>>> attributes_infos = fetch_data('Bagoue original')['attrs-infos']
```

