# Outreach, Product Research, Links

1. NYCCAS (NYC Community Air Survey)
    * Main about page - https://www1.nyc.gov/site/doh/data/data-publications/air-quality-nyc-community-air-survey.page
    * Good links - report with health impact summaries - claim about 3,000 deaths per year - https://www1.nyc.gov/assets/doh/downloads/pdf/eode/eode-air-quality-impact.pdf
    * Secondary about page - contains blurb and bio of project leaders - http://commonercenter.org/nyccas.html

1. Environment & Health Data Portal for NYC
    * Contains downloads, line/map plots, and tables of AQ indicator, health events
    * Provides access to NYCCAS' data
    * Sub-pages for data browsing
        * List of AQ indicator pages - http://a816-dohbesp.nyc.gov/IndicatorPublic/PublicTracking.aspx?theme_code=1,4&subtopic_id=122
        * Neighborhood PM2.5 - http://a816-dohbesp.nyc.gov/IndicatorPublic/VisualizationData.aspx?id=2023,719b87,122,Summarize
        * List of asthma events - http://a816-dohbesp.nyc.gov/IndicatorPublic/PublicTracking.aspx?theme_code=2,3&subtopic_id=11
        * Neighborhood adult asthma ER visits - http://a816-dohbesp.nyc.gov/IndicatorPublic/VisualizationData.aspx?id=2384,4466a0,11,Summarize
    * Sub-pages for report browsing
        * All reports - http://a816-dohbesp.nyc.gov/IndicatorPublic/QuickView.aspx?report_id=77
        * AQ in central Harlem report - updated in 2017 - http://a816-dohbesp.nyc.gov/IndicatorPublic/Report/ServerSideReport.aspx?reportid=77&geotypeid=3&geoentityid=302&boroughid=3
        * Asthma in central Harlem report - updated in 2017 - http://a816-dohbesp.nyc.gov/IndicatorPublic/Report/ServerSideReport.aspx?reportid=78&geotypeid=3&geoentityid=302&boroughid=3
    * Sub-page for data downloading - select dataset that gets grouped in a zip file -    http://a816-dohbesp.nyc.gov/IndicatorPublic/BuildATable.aspx

1. NYC Open Data
    * Also provides download access to NYCCAS
    * Data collected: December 2008 - December 2016
    * https://data.cityofnewyork.us/Environment/NYCCAS-Air-Pollution-Rasters/q68s-8qxv
    * Contains a zip of ArgGIS files - we'll probably need the software to browse it, but the school probably has a subscription

1. DEC
    * AQI (Air Quality Index)
        * Today's forecast - https://www.dec.ny.gov/cfmx/extapps/aqi/aqi_forecast.cfm
        * Yesterday's observations - https://www.dec.ny.gov/cfmx/extapps/aqi/observed.cfm
        * Index ranges from 0-500, 0 no pollution, 500 hazardous to entire population (even without respiratory issues)
        * Update a few times each day
        * Has forecast from today to third day after today
    * Air Monitoring Website - http://www.nyaqinow.net/
        * No API
        * Has "gdynamic tables" with data from 15 NYC/LI locations

1. US EPA AQS (Air Quality System)
    * Explanation of websites - https://www.epa.gov/aqs/obtaining-aqs-data
    * AirData - zipped pre-generated data - https://aqs.epa.gov/aqsweb/airdata/download_files.html
        * Has daily particulate data by county
        * Has daily AQ, not sure what geography
        * Also has yearly summary by county (probably too broad)
        * Also has hourly particulate data, not sure what geography (probably too detailed)
    * RESTful API (account creation needed) - https://aqs.epa.gov/api
    * AirNow - Web API - https://docs.airnowapi.org/
        * Partnership between USA, Canada, Mexico, with 2,000 monitoring stations
        * Realtime observations
        * Historic observations
        * Forecasts