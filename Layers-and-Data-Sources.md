# General

## Adding a layer
Adding a layer to the application is done by adding the layer to the database tables.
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

# Static data (Lea + Martin)
**Category**: Preparedness

## Data 

Format: Shapefiles

Source:

## Processing
## Visualising
## Adding to app
See instructions above. The layer type should be 'wms' in the dmis_layers database table and the layer source should be set to the GeoServer layer name.

# Pacific Disaster Center (Linda)
**Category**: Incidents and Warnings

## Data
Format: ArcGIS WMS 

Source: http://arcgis.pdc.org/arcgis/rest/services/global_public/pdc_integrated_active_hazards/MapServer

## Processing
No processing is required.  
## Visualising
## Adding to app
See instructions above. The layer type should be 'arcgisrest' in the dmis_layers database table and the layer source should be set to the REST endpoint. 

# Weather (Earth Networks Lightning) (Iain and Linda)
**Category**: Incidents and Warnings

## Data 
Format: CSV

Source:

## Processing
## Visualising
## Adding to app

# NCDM (Linda)
**Category**: Incidents and Warnings and Assessment and Response

## Data 
Format: ESRI JSON

Source: 

## Processing 
## Visualising
## Adding to app
