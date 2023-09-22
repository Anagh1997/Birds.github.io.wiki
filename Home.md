# Mapping dynamic morphology of the rivers and its impact on bird species using GEE.

## Description
Rivers are one of the most dynamic ecosystems with monsoons shaping up local geography along the river courses. This changing river morphology destroys existing habitats and creates new ones. Birds that primarily depend on rivers (e.g. Sandbanks, river islands or chapouris, gravely areas) for their lifecycle have adapted to these changing conditions – responding annually by colonizing fresh habitats. The method focuses on the identification of habitats for endangered species viz, Indian Skimmer, Black-bellied Tern and Swamp Grass Babbler. The rivers Chambal, Godavari, Mahanadi, Kaveri, Ganga, Brahmaputra and Kosi are given importance here.
## Need of the study
State of India's Birds 2023 report highlighted three key habitats for engendered bird species, namely 
1. Open Ecosystems
2. Rivers
3. Coasts
Here, Rivers are of second-most importance after open ecosystems such as s grasslands, semi-arid landscapes, and deserts, but also human-created ecosystems like croplands, grazing lands, fallow lands, etc. 
The Bird species under consideration are the Indian Skimmer, Black-bellied Tern, and Swamp Grass Babbler.  

Remote river sandbars, rocks, and islets host breeding sites for the Indian Skimmer and black-bellied Tern,  posing monitoring challenges due to site isolation and breeding timing during hot summers. The SoIB 2023 report also enlisted eight major threats to the birds in India. five of them are shown in the image below.
![image](https://github.com/Anagh1997/Birds.github.io/assets/127617162/ee47402d-029c-4f9e-9f4c-67f99ea6f6a0)


The swamp grass babbler is a very shy bird that inhabits undisturbed grasslands(elephant grass) in the Brahmaputra River, found mainly in riverine islands. however, the grass is harvested often by locals and then birds move to another undisturbed grassy area. The main Idea is to find new habitats that they might have occupied and then manage those habitats from over-harvesting.  

There are five rivers under consideration namely, Brahmaputra, Chambal, Kaveri, Kosi, and Mahanadi. Where main focus is on the Sandbars of the Chambal, Kaveri and Mahanadi rivers while the grass islands of Kosi and Brahmaputra Morphology of the river Brahmaputra is highly dynamic so it is a challenge to find the breeding colonies of this bird.

## DATASET USED
Dynamic world v1 dataset is used to extract the specific land cover type, leveraging deep learning on 10m sentinel-2 imagery.
it is a near-real-time (NRT) Land Use/Land Cover (LULC) dataset with nine classes, including Water, Trees, Grass, Flooded Vegetation, Crops, Shrub and Scrub, Built, Bare, and Snow and Ice. These predictions cover Sentinel-2 L1C imagery from June 27, 2015, to the present, with Sentinel-2 revisiting locations every 2-5 days, depending on latitude. To ensure accuracy, the predictions are generated for images with a CLOUDY_PIXEL_PERCENTAGE of 35% or lower, and cloud and cloud shadow areas are masked using various techniques like S2 Cloud Probability, Cloud Displacement Index, and Directional Distance Transform. 

It's important to note that due to the nature of the dataset, certain land cover classes like crops, which change over time, may have lower top-1 "probabilities" in the absence of clear distinguishing features. Additionally, surfaces like sand or areas with sunglint in arid climates may also exhibit this phenomenon. To confidently select pixels belonging to a specific Dynamic World-class, it's advisable to apply a threshold to the estimated "probability" of the top-1 prediction. This thresholding process helps ensure accurate class identification. 
 
## Methodology  


![image](https://github.com/Anagh1997/Birds.github.io/assets/127617162/c658fd15-8be8-4d6d-88e9-e9209672e47b)

