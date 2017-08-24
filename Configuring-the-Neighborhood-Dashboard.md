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
