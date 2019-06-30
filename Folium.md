[Folium general](https://www.kaggle.com/daveianhickey/how-to-folium-for-maps-heatmaps-time-data)


1. Style

2. Markers 

`folium.Marker([51.5079, 0.0877], popup='London Bridge').add_to(map_hooray)`


3. Heatmaps

`from folium import plugins`

`from folium.plugins import HeatMap`

![Final folium heat map with marker](https://github.com/dearleiii/data_science_101/blob/master/predict_house_value/figures/heat_folium.png)

4. Change with time