# General
## Supported types
The DMIS app supports different types of data. The application can display ArcGIS REST, GeoJSON and WMS layers.

### ArcGIS REST 
Layers can be setup to point to an external ArcGIS REST service. At the moment only one ArcGIS REST layer is setup and can be identified (Pacific Disaster Center). Legend images are created using the ArcGIS REST service as well. Because only one icon needed to be displayed for the Pacific Disaster Center, any future additional ArcGIS REST layers will also only have one icon. 

### GeoJSON
GeoJSON layers are styled using a style definition documented [here](https://github.com/thinkWhere/DMIS/wiki/GeoJSON-Styles). The data is stored in the database table dmis_data. The data_source column in dmis_data links to the column layer_source in the table dmis_layers. Layer legends are generated in the app using the style definition.

### WMS
These layers are setup and styled on GeoServer. Layer legends come from GeoServer as well.

## Adding a layer
Adding a layer to the application is done by adding the layer to the database tables. For adding the data source and styling it, see the sections below.
1. Add a row to dmis_layers. This is where layers are stored that are available to the app.
* **layer_id** is automatically generated
* **layer_name** should match the GeoServer name if the layer is stored in GeoServer 
* **map_category** (UNKNOWN = 1, PREPAREDNESS = 2, INCIDENTS_WARNINGS = 3, ASSESSMENT_RESPONSE = 4)
* **layer_source** is the source of the data
* **layer_type** - layer types supported by the app are 'wms', 'geojson', 'arcgisrest'
* **layer_style** is only populated with a style when it is styled on the client at the moment (so geojson layers)

2. Add layer info to dmis_layer_info  
This is where layer information such as layer title and groups is stored in both English and Khmer. Add one row for each locale. 
* **layer_id** - this should match with the ID of the row that you have just added
* **locale** - 'en' or 'km'
* **layer_title** - this is the title that will be shown to the user
* **layer_group** - the app orders the layers by group on exact match so make sure there are no spelling mistakes
* **layer_copyright** 

# Static data 
**Category**: Preparedness

## Data 

Format: Shapefiles

Source:

## Processing
## Visualising
## Adding to app
See instructions for [adding a layer](https://github.com/thinkWhere/DMIS/wiki/Layers-and-Data-Sources#adding-a-layer). The layer type should be 'wms' in the dmis_layers database table and the layer source should be set to the GeoServer layer name.

# Pacific Disaster Center 
**Category**: Incidents and Warnings

## Data
Format: ArcGIS WMS 

Source: http://arcgis.pdc.org/arcgis/rest/services/global_public/pdc_integrated_active_hazards/MapServer

## Processing
No processing is required.  
## Visualising
Because this is an external service, no styling is required.
## Adding to app
See instructions for [adding a layer](https://github.com/thinkWhere/DMIS/wiki/Layers-and-Data-Sources#adding-a-layer).  The layer type should be 'arcgisrest' in the dmis_layers database table and the layer source should be set to the REST endpoint. 

# Weather (Earth Networks Lightning) 
**Category**: Incidents and Warnings

## Data 
Format: CSV

Source:

## Processing

## Visualising
The vector data is styled using a [style definition](https://github.com/thinkWhere/DMIS/wiki/GeoJSON-Styles) which supports basic styles. This style is stored in the database in the dmis_layers table and is sent to the app. The app then converts this style into an OpenLayers style.

## Adding to app
See instructions for [adding a layer](https://github.com/thinkWhere/DMIS/wiki/Layers-and-Data-Sources#adding-a-layer).  The layer type should be 'geojson' in the dmis_layers database table and the layer source should be set to the name of the data source that is stored in the DB. 

# NCDM 
**Category**: Incidents and Warnings and Assessment and Response

## Data 
Format: ESRI JSON

Source: ESRI JSON files supplied by PIN 

## Processing 
PIN uses an API to push ESRI JSON data to the database - POST /api/v1/data/{data_source}. The data can be updated by pushing a new version of the data to the API. A new row will be created in the DB (table dmis_data) to store the data and another API will return the most recent version of the data to the app. Only certain data_sources are accepted for NCDM layers at the moment. The POST /api/v1/data/{data_source} API will have to get updated if a new data source needs to get added.

Supported data sources:
* ktm_pcdm_affected_healthcenter
* ktm_pcdm_affected_road
* ktm_pcdm_affected_school
* ktm_pcdm_affected_wells
* ktm_pcdm_at_risk_commune
* ktm_pcdm_at_risk_village
* ktm_pcdm_data_daily_actual (this is the data source for multiple layers)

In the API the ESRI JSON is converted to GeoJSON which is sent to the app.

## Visualising
The vector data is styled using a [style definition](https://github.com/thinkWhere/DMIS/wiki/GeoJSON-Styles) which supports basic styles. This style is stored in the database in the dmis_layers table and is sent to the app. The app then converts this style into an OpenLayers style.

## Adding to app
See instructions for [adding a layer](https://github.com/thinkWhere/DMIS/wiki/Layers-and-Data-Sources#adding-a-layer).  The layer type should be 'geojson' in the dmis_layers database table and the layer source should be set to the name of the data source that is stored in the DB. 