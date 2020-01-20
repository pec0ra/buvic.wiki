
The recommended way to run BUVIC is to use docker but it is also possible to run BUVIC directly as a python app. Note that you will probably need docker anyway to execute LibRadtran.

## Requirements

BUVIC requires python >= 3.7 and the libraries listed in [requirements.txt](requirements.txt).
These libraries can be installed with the pip command:
```
pip install -r requirements.txt
```

In addition, you will need docker to execute LibRadtran. It might be possible to edit the file [`libradtran_command.py`](https://github.com/pec0ra/buvic/blob/master/buvic/libradtran_command.py) to use a direct installation of LibRadtran but this has not been tested.

### Directory structure

The directory structure required is the same as for docker.
By default, the `instr` and `uvdata` folders are in [`data`](https://github.com/pec0ra/buvic/tree/master/data) and the `output_dir` folder is at `out`.


### Environment Variables

The following environment variables are supported:
* `DARKSKY_TOKEN`: your [darksky.net](https://darksky.net/dev) token

## Usage

Start the application with the command:
```shell script
python run.py
```


## Command Line Usage

It is possible to run BUVIC in the terminal without a GUI.
The command line offers 3 different possibilities to perform irradiance calculations.

1. Calculate for dates and brewer id
2. Calculate for given files
3. Calculate for all files of a given directory


**Instructions:**

Help about the command line can be shown with:
```
python run_cmd.py -h
```
or
```
python run_cmd.py --help
```
which yields the result:
```
  usage: run_cmd.py [-h]
                    (--dates-and-brewer-id DATE_START DATE_END BREWER_ID | --paths UV_FILE B_FILE UVR_FILE ARF_FILE | --all)
                    [--input-dir INPUT_DIR] [--output-dir OUTPUT_DIR]
                    [--config CONFIG]
  
  Brewer UV Irradiance Calculator
  
  optional arguments:
    -h, --help            show this help message and exit
    --dates-and-brewer-id DATE_START DATE_END BREWER_ID, -d DATE_START DATE_END BREWER_ID
                          The dates, in iso format (e.g. 2019-03-24, and the id
                          of the brewer to get the data from
    --paths UV_FILE B_FILE UVR_FILE ARF_FILE, -p UV_FILE B_FILE UVR_FILE ARF_FILE
                          The paths to the files. UV_FILE: The file containing
                          the raw uv measurements. B_FILE: The file containing
                          the ozone measurements. UVR_FILE: The UVR file
                          containing calibration data. ARF_FILE: The file
                          containing the arf data
    --all                 Finds and converts all UV files in the input directory
    --input-dir INPUT_DIR, -i INPUT_DIR
                          The directory to get the files from
    --output-dir OUTPUT_DIR, -o OUTPUT_DIR
                          The directory to save the results in
    --config CONFIG, -c CONFIG
                          The path to the config file to use
```

The options `--days-and-brewer-id`, `--paths` and `--all` correspond to the 3 different ways to run the tool and only one can be used at a time.

The options `--input-dir`, `--output-dir` and [`--config`](#changing-the-settings) are optional parameters and can be used with any of the 3 options cited above.
If not specified, default values will be used.

### 1. Calculate dates and brewer id

This command search for measurements between two dates for a brewer id from a preset of files.
The dates are given in iso format `yyyy-mm-dd`

**Examples:**

Run the calculation for brewer `070` on June 24th, 25th and 26th and write the output in the `output_files` directory:
```
python run_cmd.py --days-and-brewer-id 2019-06-24 2019-06-26 070 --output-dir output_files/ --config settings.json
```
Note that if `--input-dir` (or `-i`) is not specified, the measurement files will be taken from `data/`.

### 2. Calculate for given files

This command executes the calculation for four given measurement files:
1. UV File: Raw uv measurements
2. B File: For ozone measurements
3. UVR File: The instrument calibration data
4. ARF File: The angular response of the instrument

**Examples:**

Run the calculation for the four files in the directory `my_measurement_files`:
```
python run_cmd.py --input-dir my_measurement_files/ --paths UV17519.070 B17519.070 UVR17319.070 arf_070.dat
```
Note that if `--input-dir` (or `-i`) is not specified, the file paths are relative to the working directory.


### 3. Calculate for all files of a given directory

Find all pair of UV and B files in a directory and run calculations for each them.
Calculations will be skipped if UVR and ARF files are not available.

**Examples:**

Run the calculations for all the files found in the `data` directory and write the output to the `output` directory:
```
python run_cmd.py --all -i data/ -o output/
```
Note that if `--input-dir` (or `-i`) is not specified, the file paths are relative to the working directory.


### Changing the Settings

Settings can be loaded by a config file by using the parameter `--config` (or `-c`) followed by the path to a json config file.

The config file content must have the following structure:
```json
{
   "arf_column":3,
   "weighted_irradiance_type":"Erythemal",
   "no_coscor":false,
   "temperature_correction_factor":0.0,
   "temperature_correction_ref":0.0,
   "default_albedo":0.04,
   "default_aerosol":{
      "alpha":1.3,
      "beta":0.1
   
   },
   "default_ozone":300.0,
   "default_straylight_correction":"Applied",
   "uv_data_source":"Files",
   "ozone_data_source":"Files",
   "uvr_data_source":"Files",
   "activate_woudc":false,
   "woudc_info":{
      "agency":"",
      "version":"1.0",
      "scientific_authority":"",
      "platform_id":"",
      "platform_name":"",
      "country_iso3":"",
      "gaw_id":"",
      "altitude":0
   }
}
```

Each one of the field is optional and you can without problem create a config file with just the parameters that you want. Example:
```json
{
   "arf_column":2,
   "temperature_correction_factor":0.1,
   "temperature_correction_ref":20.0,
   "ozone_data_source":"EUBREWNET",
   "activate_woudc":true,
   "woudc_info":{
      "altitude":1590
   }
}
```

Here is an explanation for each parameter:

| Field                           	| Value                                                                    	| Default                              	| Description                                                                                                                                                                                                                                                	|
|---------------------------------	|--------------------------------------------------------------------------	|--------------------------------------	|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| `arf_column`                    	| Integer (`1`, `2`, `3` or `4`)                                           	| `3`                                  	| Column of the ARF file to use for the cos correction (column 0 is sza)                                                                                                                                                                                     	|
| `weighted_irradiance_type`      	| `Erythemal`, `Vitamin D3`, `UV`, `UV A` or `UV B`                        	| `Erythemal`                          	| Type of weight function to use for the weighted irradiance in the daily UVER file                                                                                                                                                                          	|
| `no_coscor`                     	| Boolean (`true` or `false`)                                              	| `false`                              	| Cosine correction will not be applied if set to `true`                                                                                                                                                                                                     	|
| `temperature_correction_factor` 	| Float (e.g. `0.01`)                                                      	| `0.0`                                	| The temperature correction factor `C` for temperature correction.  Each value of the spectrum F for a temperature T (°C) will be corrected  with a correction factor C and a reference temperature Tref (°C) with  the formula: `F * [1 + C * (T - Tref)]` 	|
| `temperature_correction_ref`    	| Float (e.g. `0.01`)                                                      	| `0.0`                                	| The reference temperature `Tref` (see `temperature_correction_factor`)                                                                                                                                                                                     	|
| `default_albedo`                	| Float between 0.0 and 1.0 (e.g. `0.1`)                                   	| `0.04`                               	| The albedo to use if no value is found in the parameter file                                                                                                                                                                                               	|
| `default_aerosol`               	|  Json object with two fields: <br>1. `alpha`: Float <br>2. `beta`: Float 	| {<br>"alpha":1.3,<br>"beta":0.1<br>} 	| The aerosol angstrom alpha and beta values to use if no value is found in the parameter file                                                                                                                                                               	|
| `default_ozone`                 	| Float (e.g. `296.21`)                                                    	| `300.0`                              	| The Ozone (in DU) to use if no value is found in the B files                                                                                                                                                                                               	|
| `default_straylight_correction` 	| `Applied` or `Not applied`                                               	| `Applied`                            	| Whether to apply straylight correction. This value is used if the brewer model could not be retrieved from the B Files                                                                                                                                     	|
| `uv_data_source`                	| `Files` or `EUBREWNET`                                                   	| `Files`                              	| The data source for UV measurement                                                                                                                                                                                                                         	|
| `ozone_data_source`             	| `Files` or `EUBREWNET`                                                   	| `Files`                              	| The data source for ozone                                                                                                                                                                                                                                  	|
| `uvr_data_source`               	| `Files` or `EUBREWNET`                                                   	| `Files`                              	| The data source for the calibration data                                                                                                                                                                                                                   	|
| `activate_woudc`                	| Boolean (`true` or `false`)                                              	| `false`                              	| Whether to output a file in the WOUDC format                                                                                                                                                                                                               	|
| `woudc_info`                    	| A WoudcInfo json object (see table below)                                	|                                      	| The custom info for the WOUDC output file                                                                                                                                                                                                                  	|

WoudcInfo fields:

| Field                  	| Value                 	| Default 	| Description                                                                                                                                                                                                                                                                                                                                                                                        	|
|------------------------	|-----------------------	|---------	|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| `agency`               	| String                	| `""`    	| The acronym of the submitting Agency                                                                                                                                                                                                                                                                                                                                                               	|
| `version`              	| String                	| `"1.0"` 	| Data version specified by the submitting Agency. These versions have the  form “major.minor” (e.g., 3.2) where major values are incremented with  a./ changes to data file metadata or b./ the processing algorithm.   Minor values are incremented when the characterisation or calibration  values have changed. Note: minor values are reset to zero with changes  to the processing algorithm. 	|
| `scientific_authority` 	| String                	| `""`    	| The person(s) responsible for the data quality at the submitting Agency.                                                                                                                                                                                                                                                                                                                           	|
| `platform_id`          	| String                	| `""`    	| Unique station or flight ID assigned by the WOUDC to each registered platform.                                                                                                                                                                                                                                                                                                                     	|
| `platform_name`        	| String                	| `""`    	| Platform Name (requested that an ASCII character name be used)                                                                                                                                                                                                                                                                                                                                     	|
| `country_iso3`         	| String                	| `""`    	| The country where the platform is located using the three-letter ISO-3166 code (e.g., Finland is FIN, Switzerland is CHE, etc.).                                                                                                                                                                                                                                                                   	|
| `gaw_id`               	| String                	| `""`    	| three-letter GAW ID as issued by GAWSIS, if available (recommended).                                                                                                                                                                                                                                                                                                                               	|
| `altitude`             	| Integer (e.g. `1590`) 	| `0`     	| The altitude, elevation, or height of the defined  platform + instrument above sea level. Typically an instrument is  located at a fixed location and shares the platform elevation. The  format is metres above sea level (m.a.s.l.).                                                                                                                                                             	|
