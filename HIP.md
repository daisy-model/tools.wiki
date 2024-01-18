# Getting data from HIP into daisy

## Download potential and topography
Go to https://hip.dataforsyningen.dk/

<details>
<summary>Images illustrating how to download potential and topography from HIP</summary>


![01-hip-web-page](https://github.com/daisy-model/tools/assets/2413550/a7e57c7f-492a-462a-aaa9-e4d11b40c0d0)
![02-download-data-modus](https://github.com/daisy-model/tools/assets/2413550/bf3465dd-b047-4b72-8a49-df8daee6eca0)
![04-show-grid](https://github.com/daisy-model/tools/assets/2413550/2c3d9c18-1241-4468-9da5-a2e30cf85c03)
![05-grid](https://github.com/daisy-model/tools/assets/2413550/fe449a05-12a5-431d-b39b-ed18439e69e0)
![06-grid-cell](https://github.com/daisy-model/tools/assets/2413550/d3e69c04-c05b-4dce-b1af-ba5ccaf4e900)
![07-grid-cell-selected](https://github.com/daisy-model/tools/assets/2413550/d89aeb1d-3307-4b8e-8881-6f18889cc4a2)
![08-continue](https://github.com/daisy-model/tools/assets/2413550/266b6f3c-98db-4de2-8753-c7b3da5d7247)
![09-potential](https://github.com/daisy-model/tools/assets/2413550/9363ce0e-2fea-4dae-ac39-c19e7a75046b)
![10-dowload-potential](https://github.com/daisy-model/tools/assets/2413550/fb45e290-a9ac-429c-a985-73bfd424ef25)
![11-download-topography](https://github.com/daisy-model/tools/assets/2413550/8abbe489-d2fb-4c57-ac9e-a5ce5a539c55)

</details>

## Finding the correct coordinate
Go to  https://hip.dataforsyningen.dk/

<details>
<summary>Images illustrating how to find ETRS89/UTM32N coordinates</summary>

![01-hip-web-page](https://github.com/daisy-model/tools/assets/2413550/a7e57c7f-492a-462a-aaa9-e4d11b40c0d0)
![03-zoom-highlight](https://github.com/daisy-model/tools/assets/2413550/fd0c7d29-3124-41c8-aff4-8106a2802fc6)
![04-zoom-highlight-coordinates-zoomed](https://github.com/daisy-model/tools/assets/2413550/f4502680-7076-44f1-a63e-fc2b0564d1e1)

</details>

Alternatively use https://koordinattransformation.dk/Denmark to find the coordinate or convert from another coordinate representation. With this approach you need to truncate the coordinates because we need integer values.

## Extracting data from HIP files

Install daisy tools

    git clone git@github.com:daisy-model/tools.git
    cd tools
    pip install .

Use `prepare_hip_data_for_daisy` to extract data. There are various options that can be printed with `--help`

    prepare_hip_data_for_daisy --help

Assume we have downloaded topography data to `topology/DK1_2020_100m_layers.nc` and pressure data to `head-elevation/dk1_2020_100m_head_10km_613_71_potentiale.nc`. We can then extract data from coordinate 714450, 6135250 and display it in centimeters with the following

    prepare_hip_data_for_daisy topology/DK1_2020_100m_layers.nc head-elevation/dk1_2020_100m_head_10km_613_71_potentiale.nc --x 714450 --y 6135250  --unit cm

which should output

    =============================     Soil column      =============================
      dk_model       X        Y  terrain_height         layer  aquifer    elevation    thickness unit
    0      DK1  714450  6135250     2671.237061   CompLayer_1    False  2471.237061   200.000000   cm
    1      DK1  714450  6135250     2671.237061   CompLayer_2    False  2248.258545   222.978516   cm
    2      DK1  714450  6135250     2671.237061  CompLayer_11     True -2751.741455  5000.000000   cm 
    
    =============================    Terrain height    =============================
    2671.237 cm 
    
    =============================     Top aquifer      =============================
    elevation layer name: CompLayer_11
    head_elevation layer name: 0
    dk2019 layer name: kalk
    aquifer layer name: glw6
    
    =============================    Head elevation    =============================
                       time    pressure unit
    0   1989-12-28 06:00:00  143.741943   cm
    1   1990-01-12 06:00:00  143.800049   cm
    2   1990-01-27 06:00:00  132.112305   cm
    3   1990-02-11 06:00:00  125.428711   cm
    4   1990-02-26 06:00:00  124.750732   cm
    ..                  ...         ...  ...
    725 2019-10-07 06:00:00  115.349609   cm
    726 2019-10-22 06:00:00  107.164307   cm
    727 2019-11-06 06:00:00  103.935791   cm
    728 2019-11-21 06:00:00  107.864502   cm
    729 2019-12-06 06:00:00  105.703125   cm
    
    [730 rows x 3 columns]

We can also store the data in csv files by specifying and output directory

    prepare_hip_data_for_daisy topology/DK1_2020_100m_layers.nc head-elevation/dk1_2020_100m_head_10km_613_71_potentiale.nc --x 714450 --y 6135250  --unit cm --outdir data-for-daisy/714450x-6135250y

Which should produce two csv files

    data-for-daisy/714450x-6135250y/pressure.csv
    data-for-daisy/714450x-6135250y/soil_column.csv