Before running the NBD, you need to change the configuration in the ‘config.cfg’ file (rename the config_example.cfg file to config.cfg or create a new one). This file should be located in the user-interface directory. This document lists the structure of the configuration file and will explain how to change its values.

The configuration file divides settings into several sections. The beginning of a section is indicated by the name of that section between square brackets. Every line indicating a setting starts with the name of that setting, followed by a space, an equals sign (=), another space and the value for that setting. _Please pay attention that every setting has the correct name, each line has the correct format and each value for a setting is a valid one._

**Example _‘config.cfg’_:**
```
[files]
location = ../input/locations.csv
sso = ../input/sso.csv
urbanicity = ../input/urbanicity.csv

[settings]
year = 2014
output-directory = ../output/html/data
fake-requests = 1
fake-requests-count = 9
streetview-detection = 1

[api-keys]
gsv = xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
walkability = yyyyyyyyyyyyyyyyyyyyyyyyyyyy

[debug]
generate-kml = 1
```
**SECTION [FILES]**
<pre>
<b>Setting:</b>
location
<b>Value:</b>
File path to the ‘locations’ file containing the locations to be processed by NBD. This is relative to the location of the executable (or script file).
<b>Example:</b>
location = ../input/locations.csv
<b>Meaning:</b>
The locations file is named locations.csv and can be found by going one folder up and into the folder called ‘input’.
</pre>
<pre>
<b>Setting:</b>
sso
<b>Value:</b>
File path to the ‘sso’ file containing the SSO variables to be processed by NBD. This is relative to the location of the executable (or script file).
<b>Example:</b>
sso = ../input/sso.csv
<b>Meaning:</b>
The SSO variables file is named sso.csv and can be found by going one folder up and into the folder called ‘input’.
</pre>
<pre>
<b>Setting:</b>
urbanicity
<b>Value:</b>
File path to the ‘urbanicity’ file containing the Urbanicity variables to be processed by NBD. This is relative to the location of the executable (or script file).
<b>Example:</b>
Urbanicity = ../input/urbanicity.csv
<b>Meaning:</b>
The Urbanicity variables file is named urbanicity.csv and can be found by going one folder up and into the folder called ‘input’.
</pre>
**SECTION [SETTINGS]**
<pre>
<b>Setting:</b>
year
<b>Value:</b>
Four-digit number indicating a year in the YYYY format. When collecting crime information for a location, NBD will use this setting to retrieve crime data of the year indicated.
<b>Example:</b>
year = 2014
<b>Meaning:</b>
NBD will collect all crime data for the year 2014.
</pre>
<pre>
<b>Setting:</b>
output-directory
<b>Value:</b>
Directory path where to save all output. This is relative to the location of the executable (or script file). Will be created if it does not exist.
<b>Example:</b>
output-directory = ../output/html/data
<b>Meaning:</b>
NBD will write all output to the directory found by going one directory up and then into the output folder, html folder and data folder.
</pre>
<pre>
<b>Setting:</b>
fake-requests
<b>Value:</b>
Either a 1 or a 0, indicating if ND will perform fake requests to mask location information.
<b>Example:</b>
fake-requests = 1
<b>Meaning:</b>
NBD will perform the number of fake requests indicated by the fake-request-count variable.
</pre>
<pre>
<b>Setting:</b>
fake-requests-count
<b>Value:</b>
Number indicating the amount of fake requests NBD will have to perform for each real location.
<b>Example:</b>
fake-requests-count = 9
<b>Meaning:</b>
NBD will perform 9 fake requests for each real request (only if the setting fake-requests is 1).
</pre>
<pre>
<b>Setting:</b>
streetview-detection
<b>Value:</b>
Either a 1 or a 0, indicating if NBD will download street view information for each location and process street sign detection.
<b>Example:</b>
streetview-detection = 1
<b>Meaning:</b>
NBD will download street view information for each location and perform street sign detection on the images. This only works when running NBD from the python scripts.
</pre>
**SECTION [API-KEYS]**
<pre>
<b>Setting:</b>
gsv
<b>Value:</b>
Alfa-numeric value indicating a valid Google Street View API key. If no API key is available or needed, value is None
<b>Example:</b>
gsv = None
<b>Meaning:</b>
There is no API key and street view detection will not be performed.
</pre>
<pre>
<b>Setting:</b>
walkability
<b>Value:</b>
Alfa-numeric value indicating a valid Walk Score API key. If no API key is available or needed, value is None
<b>Example:</b>
walkability = None
<b>Meaning:</b>
There is no API key and walk score download will not be performed.
</pre>
**SECTION [DEBUG]**
<pre>
<b>Setting:</b>
generate-kml
<b>Value:</b>
Either a 1 or a 0, indicating if NBD will write debug KML output to verify location and street determinations.
<b>Example:</b>
generate-kml = 1
<b>Meaning:</b>
NBD will write the location and the generated street to a KML file for each location in the ‘kml’ folder.
</pre>