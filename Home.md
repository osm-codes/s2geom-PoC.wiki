Welcome to the s2geom-PoC wiki!

## Lembretes

1. Integrar com a plataforma de projetos da https://github.com/AddressForAll
2. Revisar com os Natural Codes

-----

Outros

Projecao local para obtencao de area com precisao milimetrica. Mosaico de elevacoes medias suaves. A obtenção do valor mais exato de uma área depende do modelo de elevação. Com métodos de amostagem de área do S2gem (cover polygon) pode-se em seguida subdividir as células maiores conforme demanda: usa a elevação média ou quebra em células menores, conforme precisão.
No PostGIS grid já estão previstas as diversas operações sobre DEM, https://postgis.net/docs/RT_reference.html#Raster_Processing_DEM

Outros links:
* https://gis.stackexchange.com/questions/218207/querying-elevation-data-in-postgis
* http://geologyandpython.com/dem-processing.html
* https://www.hatarilabs.com/ih-en/downloading-a-digital-elevation-model-nasa-from-nasa-earthdata-tutorial


Tarefas para se obter a padronizacao do geocodigo baseado em S2geom:

1. fazer experimentos que demonstrem necessidade de um bit 0 no inicio para alinhar e dar consistência hierárquica na base4
2. decidir se precisa ou não de base16h quando a representação se restringe às grades ordinárias (não-degeneradas).
