# General
## Adding a layer
Adding a layer to the application is done by adding the layer to the database tables.
1. Add a row to dmis_layers 
* **layer_id** is automatically generated
* **layer_name** should match the GeoServer name if the layer is stored in GeoServer 
* **map_category** (UNKNOWN = 1, PREPAREDNESS = 2, INCIDENTS_WARNINGS = 3, ASSESSMENT_RESPONSE = 4)
* **layer_source** is the source of the data
* **layer_type** - layer types supported by the app are 'wms', 'geojson', 'arcgisrest'
* **layer_style** is only populated with a style when it is styled on the client at the moment (so geojson layers)

2. Add layer info to dmis_layer_info  


# Static data (Lea + Martin)
**Category**: Preparedness

## Data 

Format: Shapefiles

Source:

## Processing
## Visualising

# Pacific Disaster Center (Linda)
**Category**: Incidents and Warnings

## Data
Format: ArcGIS WMS 

Source: 

## Processing
No processing is required.  
## Visualising 

# Weather (Earth Networks Lightning) (Iain and Linda)
**Category**: Incidents and Warnings

## Data 
Format: CSV

Source:

## Processing
## Visualising

# NCDM (Linda)
**Category**: Incidents and Warnings and Assessment and Response

## Data 
Format: ESRI JSON

Source: 

## Processing 
## Visualising
