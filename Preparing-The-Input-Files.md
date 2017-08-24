The NBD requires input to start processing. At its most basic form, a list of geographical coordinates with identifiers is needed. Additionally, it is possible to add SSO variables and urbanicity variables. All files must be provided in CSV format, either comma or semi-colon delimited, and must contain a header on the first line.

**Location**

The locations file must contain 3 columns, named identifier, latitude and longitude. The identifier column contains IDs used to refer to specific records in other data. It must be a valid numeric value. The latitude and longitude columns must contain valid latitudinal and longitudinal information. 

**Example:**

| identifier |  latitude | longitude |
|------------|:---------:|----------:|
| 999999     | 51.517472 | -0.136673 |
| 888888     | 51.164831 |  0.877673 |
| 777777     | 55.682208 | -2.563972 |

**SSO Variables**

The SSO variables file contains SSO variables linked to an identifier in the locations file.

**Example:**

| identifier |  STRTPTRN_first | STRTCOND_first | STRTLGHT_first | SDWKLITE_first |
|------------|:---------------:|:--------------:| :-------------:| --------------:|
| 999999     |        1        | 1              |       1        |         1      |
| 888888     |        3        | 1              |       1        |                |
| 777777     |        1        | 1              |       1        |                |

**Urbanicity Variables**

The urbanicity file contains urbanicity information linked to an identifier in the locations file. 

**Example:**

| identifier |  density | perGreen | numGreen | SCIIurban3  | PopDensity |
|------------|:--------:|:--------:| :-------:| :----------:| ----------:|
| 999999     |     4    |    70    |    2     |      3      | 0.00000004 |  
| 888888     |     1    |    10    |    5     |      1      | 0.00000085 |
| 777777     |     1    |    20    |    5     |      2      | 0.00000048 |