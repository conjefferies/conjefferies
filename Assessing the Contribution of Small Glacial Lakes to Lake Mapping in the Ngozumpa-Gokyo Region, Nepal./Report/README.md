Assessing the Contribution of Small Glacial Lakes to Lake Mapping in the Ngozumpa-Gokyo Region, Nepal
Non academic summary
Glacial lakes are important to mountainous environments due to the variation in their numbers, sizes and distribution throughout the year. As a result of this, inventories of these areas need to understand how the landscape is changing, so they can identify areas where future monitoring may be required. A problem with this however, are that very small glacial lakes are difficult to identify from satellite imagery, leading to them being overlooked. This study investigates the extent of small glacial lake representation, using Sentinel-2 imagery and an existing inventory for the Ngozumpa-Gokyo region, Nepal.
Three research questions were addressed:
-	To what extent are small glacial lakes under-represented in existing inventories?

-	How accurately can satellite spectral index methods detect small glacial lakes, compared with manual validation data?

-	How does including smaller glacial lakes affect the estimates of lake number, total lake area, density, and spatial clustering?

A satellite water index (NDWI) was tested using several thresholds, which would allow the study to remotely sense open water bodies by comparing green and near-infrared (NIR light to highlight rivers and lakes. From this, no single threshold was able to detect all lakes, without the inclusion of false positives. An NDWI threshold of 0.20 gave the best balance for lake area, while 0.15 was used to find potentially missing lakes from the given inventory. As a result of this, six additional smaller lakes were found. This implies that existing datasets can capture most lakes present, but under-represent smaller lakes by roughly 5%.

To predict where lakes are, a CNN model was produced. This had overall better spatial agreements with the given lake data, compared to using the NDWI. On independent data, the model achieved an F1 score of 0.84  (F1 measures the accuracy of a model via the combination of correctly predicted lakes and how many lakes the model found.) and IoU of 0.72 (Intersection over Union measures the overlap between the predicted shape of something over the true boundaries.).

Despite these increased values, the NDWI was able to represent a larger number of individual lakes. This concludes that an improved accuracy doesn’t directly equal improved representation of smaller features.
Including small lakes also radically changed the interpretation of the lake population. Lakes smaller than 50,000m2 represented approximately 79% of lakes, but only accounted for 23% of total lake area. Their inclusion increased the lake count from 30 to 145, while also increasing an estimated lake density from 0.019 to 0.092 lakes per km2. It also revealed stronger clustered spatial patterns.
To conclude, the results from this study indicate that smaller lakes contribute heavily to lake number, density, and spatial distribution. It does this while adding little to the total mapped lake area. As a consequence, inventories that collect data from larger areas may provide accurate estimates of total water area, despite overlooking other important characteristics of the glacial-lake population.
Contents
Non academic summary	2
Contents	3
Introduction	3
Issues with small glacial lakes	4
Spectral detection	4
CNN networks	5
Study area and data	5
Research questions	6
Methodology	7
Datasets	7
Spectral water detection	7
Identification of omitted lakes	8
CNN segmentation	8
Small lake inclusion	9
Results	9
Small glacial lake representation	9
NDWI performance	10
CNN performance	11
The inclusion of smaller lakes	13
Discussion	14
Under representation	14
NDWI performance	14
CNN	15
Do small lakes matter?	16
Limitations and future work	16
Conclusion	17
Bibliography	17

Introduction
Glacial lakes are becoming an increasingly important part of mountainous environments, mostly due to the acceleration of climate change. As glaciers are thinning, depressions that were empty in the past, or full of glacier ice, can become exposed and fill up with meltwater, which results in the formation of glacial lakes. The rate at which these are appearing give a physical indicator of the changes in the cryosphere, potentially altering the storage and routing of meltwater within these areas. In some unfortunate areas, this could lead to flooding, threatening downstream communities and infrastructure. Because of this, accurate information on their numbers, size, area and distribution is important for understanding potential hazards, as well as environmental changes.

Threats from these lakes are particularly relevant within the Himalayas, where larger changes in glaciers to glacial lakes are happening in recent decades. Using multi-temporal satellite observations, Zhang et al. (2023) found that proglacial lakes across the Greater Himalaya increased by rough 47% in number and 33% in area between 2000 and 2020. The authors also presented that lake development has implications for glacier mass loss, as conventional approaches don’t account for ice replaced by lake water. The biggest underestimation occurred in the central Himalayas, where glacial lakes are rapidly growing (Zhang et al. 2023). These findings present the idea that accurate lake inventories are important to understand the broader patterns of glacier and hydrological change.
Issues with small glacial lakes
Remote sensing using satellite imagery is one of the most practical approaches for monitoring glacial lakes, due to their locations often being in higher-altitude regions. Satellite archives such as Landsat have been widely used to produce glacial lake inventories. However, these inventories may be incomplete due to their image resolution, mapping techniques and minimum lake size. These overlooks create a problem for smaller glacial lakes specifically. Small water bodies may only take up a few pixels in satellite imagery, increasing the influence of mixed shoreline pixels and making them even more difficult to reliably find on top of the ice, snow, shadow, and debris. Minimum mapping thresholds can also remove smaller features on purpose. An example being Khadka et al. (2018), which produced an inventory of glacial lakes across the Himalayas using a minimum lake are of 3600m2. It’s appropriate to use these thresholds as they improve the consistency and reduce uncertainty, but it also means that water bodies that are identified to be smaller than 3600m2 are excluded.

The significance of this issue can be demonstrated through studies that use higher resolution imagery. Shukla et al. (2018) notes that moderate resolution imagery can cause large omission of small glacial lakes, and that spectral mixing, mountain shadows, cloud and season snow increase classification errors. Their use of Landsat and 10m Sentinel-2 imagery enables glacial lakes larger than 900m2 to be found. They also found that small lakes dominate the lake population numerically, despite contributing very little to the total lake area. This is an important distinction, as inventory completeness can’t be evaluated purely from water area. An inventory might be able to reproduce a similar lake area, while having a vast difference in the number of lakes. This could further alter density and spatial distribution. A consequence of this is that smaller glacial lakes are systemically under-represented.
Spectral detection
Water can be identified in multispectral satellite imagery since its spectral response is different to most surfaces. One widely used approach is the Normalised Difference Water Index (NDWI). McFeeters (1996) developed NDWI to enhance water features, using differences between reflectance in the green and NIR portions of the electromagnetic spectrum. Water generally absorbs strongly in NIR, allowing it to be distinguished from many surrounding land surfaces using a simple calculation. NDWI is attractive for glacial lake inventory development because it is computationally inexpensive, reproducible and can classify large satellite scenes using a consistent threshold. However, mountainous terrain with glaciers present particularly difficult conditions for NDWI detection. Shadow, ice, snow, wet surfaces and debris can have spectral characteristics that complicate the separation of water and other pixels. Shukla et al. (2018), for example, found that automatic lake mapping needed manual correction because of misclassification associated with shadows, clouds and spectral thresholds. Choosing the NDWI threshold becomes an important task, since a lower threshold would provide too many false positives to be accurate, and a higher threshold would have too many false negatives. This is especially important for smaller lakes since individual classification errors would represent a higher percentage of their total area.
Sentinel-2 provides a useful dataset for investigating this problem because relevant visible and near-infrared bands are available at 10m resolution. Compared with the 30m Landsat imagery, this allows smaller features to be represented by multiple pixels. Previous Himalayan work has specifically demonstrated the advantage of Sentinel-2-scale imagery for finding small supraglacial water bodies (Shukla et al., 2018). This study therefore evaluates several NDWI thresholds, rather than assuming that a single conventional threshold provides an optimal representation of small glacial lakes.
CNN networks
Despite the use of NDWI thresholds providing a simple method to water classification, they are constrained by predefined relationships through spectral bands, and don’t adjust to the environment they’re used in. It doesn’t provide the texture or landscape context of the feature being mapped, leading to possible problems in a glacier mountain terrain, where non-water surfaces may produce similar results to water. Convolutional Neural Networks (CNN) are an alternative approach, since they can learn combinations of spectral and spatial characteristics directly from labelled imagery. For image segmentation, architectures such as U-Net will use an encoder decoder structure to identify features at different spatial scales, while producing a classification of the original image. Skip connections between the contracting and expanding parts of the network help retain spatial information needed for accurate localisation (Ronneberger et al. 2015).

From this, there is good reasoning behind the use of a CNN in the context of glacial lake mapping. Instead of classifying water to a fixed spectral threshold, a CNN could potentially learn the characteristics that separate lakes from glacier surfaces, shadows and terrain. The comparison between the two would test whether a learned segmentation method can be used as an alternative to a simple NDWI approach.

While CNN would predict common pixels, it may still struggle with the detection of smaller glacial lakes. As larger lakes contain more pixels, they contribute heavily to the performance of a CNN model. As a result of this, high precision, recall and IoU can still be made while failing to represent a large amount of smaller lakes. Because of this, both pixel level segmentation performance and the representation of different lake sizes are considered.
Study area and data
This study specifically focuses around the Ngozumpa Gokyo region, Nepal, specifically along the border between China and Nepal. This region is appropriate for the study as it contains an extensive terrain for glaciers and glacial lakes, within a compact area. It’s also environmentally relevant as Zhang et al. (2023) identified the central Himalayas as the area with the greatest underestimation of glacier mass loss associated with lake development, alongside rapid glacial lake growth.
 
Figure 1 shows the AOI and glacial lake dataset used as reference.

Similar to the study area, the existing lake dataset used as a reference point is the 2020 Greater Himalaya glacial lake inventory of Zhang et al. (2023). This dataset provides mapped glacial lakes along the Greater Himalayan area for 1990, 2000, 2010, 2015 and 2020, with Landsat imagery used for lake mapping. For this analysis, only the 2020 inventory is used, as it’s the most recent data and closest to the Sentinel-2 imagery. This comparison is an important aspect of the study, as a regional inventory that was designed for mapping across the entire Himalaya would have different requirements, compared to a 10m resolution focused analysis. The purpose of this study would therefore not to suggest that the existing inventory isn’t accurate, but to find out whether smaller lakes can be found at a finer spatial resolution, and whether the inclusion of these lakes changes any interpretations.
Research questions
The overall aim of this study is to assess the representation and remote sensing detection of small glacial lakes in the Ngozumpa Gokyo region, in order to determine how the inclusion of these methods would influence interpretation of the wider lake population. Three research questions are explored:

-	To what extent are small glacial lakes under-represented in existing inventories?

-	How accurately can satellite spectral index methods detect small glacial lakes, compared with manual validation data?

-	How does including smaller glacial lakes affect the estimates of lake number, total lake area, density, and spatial clustering?

The CNN model will additionally be evaluated alongside the NDWI approach, to find out which has more accurate results and representation of smaller lakes.
Methodology
Datasets
The study used a case-study approach to assess the representation and detection of smaller glacial lakes, within the Ngozumpa-Gokyo region along the China-Nepal border. The analysis used an existing glacial lake inventory, which was combined with a 10m Sentinel-2 multispectral imagery. All spatial datasets were projected using EPSG:32645 to confirm consistent measurements of distance and area.

The reference dataset was the 2020 Greater Himalayas glacial lake inventory, produced by Zhang G et al. (2023). Only the 2020 dataset was used. Within the aoi, 145 lakes were identified ,with a combined vector area of roughly 10.58km2. Sentinel-2 covering the same area was used for spectral water classification, as well as CNN segmentation. The raster had 4,432 x 3,553 pixels at a 10m resolution, covering a study area of approximately 1,575km2.

Three analyses were done, each corresponding to a research question. To address the extent of underrepresentation, smaller lakes missing from the existing dataset were identified and manually validated. The accuracy of spectral and CNN based lake detection was also evaluated, to find a comparison between the two methods. Lake statistics were further evaluated to address smaller lake effects on area, density, clustering and the number of lakes.
Spectral water detection
The NDWI (Normalised Difference Water Index) was calculated using the green and near infrared (NIR) values in Sentinel-2, which followed the approach developed by McFeeters (1996). Instead of assuming a singular threshold, different values of NDWI (0.10, 0.15, 0.20, 0.30) were evaluated to find the best trade off for true positives and false positives.

Each classification was compared at pixel level, using a rasterised version of the Zhang G et al. (2023) lake inventory. Performance was evaluated using precision, recall, F1 score and IoU.
Identification of omitted lakes
In order to investigate the extent of representation in the existing dataset, polygons classified as water at NDWI 0.15 were used as features. From here, a 20m buffer was generated around the existing lakes, corresponding to two pixels in Sentinel-2. NDWI features that intersected this buffer were excluded, so there’s a lower chance of identifying a lake that’s already been identified.

Features that were spatially separate from this buffer were screened, to eliminate small isolated detections. This resulted in 43 features being retained for visual assessment, against Sentinel-2 imagery. Each had the classification of either a lake, non-lake, or uncertain, based on whether the satellite imagery showed a water body instead of clouds, ice, shadows, or similar spectral noise. This also brought the issue of several polygons representing the same lake, which were then assigned an identifier and dissolved into a singular feature. This produced the final set of additional lakes that were used to assess the representation.
CNN segmentation
A U Net style CNN was developed as an alternative approach. Four band Sentinel-2 image chips, 256 x 256 pixel size, were paired with binary reference masks taken from the existing lake inventory. The dataset had 146 image chips and was divided into training (108), validation (22), and test (16) subsets, with background chips balanced within each.

The network was trained for 20 epochs. Classification thresholds were evaluated using the validation subset, which found a probability threshold of 0.85 was best suited. This was due to the F1 and IoU score being the highest. Final model performance was then evaluated on the test subset using precision, recall, F1 and IoU. The trained network was then applied to the complete AOI to assess accuracy with the lake inventory.

In order to find where pixel segmentation actually translated into lake identification, lake areas were also calculated. A referenced lake was considered represented where at least 50% of its area was classified as water. Detection was compared across four lake sizes: <50,000m2, 50-100,000m2, 100-500,000m2, >500,000m2. This was also applied for NDWI 0.20.
Small lake inclusion
The lake inventory was divided using a threshold of 50,000m2. A subset containing only lakes with an area bigger than 50,000m2, was compared with the complete inventory of both large and small lakes.

For each dataset the following were calculated and recorded: lake number, combined surface area and lake density (per km).

To find spatial patterns, a nearest neighbour analysis was undergone. Lake polygons were converted to centroid points, which were then used to find the mean distance to each nearest neighbour. The NNI (Nearest Neighbour Index) compared the observed distribution with that expected under spatial randomness. Values below one would indicate an increased spatial clustering, while positive results indicated vice versa. The NNI and z-score associated were then compared between the large lake subset, and complete inventory. This was done to determine whether the inclusion of smaller lakes changes core characteristics about the lakes in the Gyoko region.
Results
Small glacial lake representation
The 2020 lake inventory has 145 lakes within the AOI, 115 (79.3%) of which being smaller than 50,000m2. While 50,000m2 is a large area, it indicates that smaller lakes form the majority of lake population. To find out if additional lakes were absent, NDWI 0.15 classification was used to identify potential water bodies. This was done outside a 20m buffer surrounding existing inventory lakes, to reduce findings on lakes already recorded. Following this screening, 43 features were found for visual assessment using Sentinel-2 imagery.

Out of these 43 features, 20 were identified as lake water, while the rest were found as non-lake features. None were uncertain. Several of these features however were representing the same glacial lake in different areas. To fix this, the features were grouped by individual lakes through manual verification, which came to the results of 6 additional lakes that weren’t in the inventory. All of these lakes were smaller than 50,000m2. With the original inventory having 115 lakes in the same category, the reference inventory contained 95% of identified small lakes, with the remaining 5% not found. The NDWI with these six lakes additionally had a combined area of 11,809m2. Individual detected areas would range from roughly 200 to 5,604m2, with a median of 1,051m2.
 
Figure 2 shows where each lake is found.
NDWI performance
Performance in NDWI thresholds varied heavily, from the values that were applied. At the lowest threshold 0.10, recall was high at 0.772, indicating a large amount of lake pixels were correctly identified. This is brought down by the precision being only 0.137, with the classification producing roughly 59.47km2 of detected water, compared to the 10.57km2 in the reference inventory.

NDWI	Precision	Recall	F1	IoU	Mapped Area (km2)
0.10	0.1373	0.7722	0.2331	0.1319	59.474
0.15	0.3494	0.6827	0.4622	0.3006	20.660
0.20	0.5208	0.4935	0.5068	0.3394	10.018
0.30	0.8442	0.3109	0.4544	0.2940	3.893
Table 3 are NDWI pixel level performance of different thresholds.

0.20 was found to be the strongest NDWI threshold. Both the precision and recall were balanced at 0.521 and 0.494, while F1 and IoU were 0.507 and 0.339. Furthermore the classified water area was 10.02km2, the closest threshold to the 10.57km2 water area.
CNN performance
The probability threshold for CNN was selected using the validation subset, before evaluation against the test data. Here, 0.85 was found to have produced the strongest performance, with 0.771 precision, 0.754 recall, 0.762 F1 and 0.6161 IoU. When this threshold was applied to the test subset, performance increased to a 0.909 precision, 0.778 recall, 0.838 F1 and 0.722 IoU. The test had 21,976 true positive, 2,189 false positive and 6,289 false negative lake pixels.
 
Figure 4 shows additional threshold results.

Applying this model to the AOI was able to classify 87,647 pixels as lake water, which equals to roughly 8.765km2. Comparison to the rasterised reference inventory, produced 0.851 precision, 0.705 recall, 0.771 F1 and 0.627 IoU. These are lower than the test subset but were still higher than any NDWI values. Since parts of the complete area contributed chips during model development, these area statistics represent spatial agreement, over independent assessment of model generalisation.

Comparison between CNN and NDWI changed when performance was assessed at individual lake levels. Here, a lake was considered represented when at least 50% of its reference area was classified as water. For lakes smaller than 50,000m2, CNN found 41 of 115 lakes (35.7%), while NDWI 0.20 found 63 (54.8%).
  


Figure 5, 6 and 7 show the error map between CNN, NDWI, and DOI, with a key.

CNN’s performance increased with lake size however .The 50% coverage criterion was achieved for 7 of 11 (63.6%) lakes between 50 and 100,000m2, 11 of 14 (78.6%) between 100 and 500,000m2, and all 5 lakes (100%) 500,000m2. Overall, the CNN found 64 of 145 reference lakes (44.1%).
 
Figure 8 shows detection performance from NDWI and CNN, the y axis represents the % of lakes in that lake size that were correctly found.
For NDWI 0.20, the equivalent values were 9 of 11 (81.8%), 11 of 14 (78.6%) and 4 of 5 (80.0%), respectively. Overall, NDWI represented 87 of 145 lakes (60.0%). Therefore, although the CNN achieved higher F1 and IoU, NDWI ≥0.20 represented a greater proportion of individual reference lakes.
The inclusion of smaller lakes
The influence of smaller lakes on existing inventories was analysed by comparing the full 145 lake inventory with a subset containing only larger lakes (Bigger than 50,000m2). This subset contained 30 lakes, adding up to 20.7% of the total number of lakes.

Metric	>50,000m2	All lakes
Number	30	145
Area (km2)	8.183	10.581
Density (lakes km-2)	0.019	0.092
Mean nearest neighbour distance	2992	916
NNI	0.867	0.565
Z-score	-1.394	-10.02
Table 9 shows the differences in metrics between the 50,000m2 subset and full dataset.
Effects on total lake area were considerably smaller than expected, the 30 larger lakes had a combined total of roughly 8.183km2, where all 145 lakes had 10.581km2. The 115 small lakes therefore only had 2.398km2 of area, equivalent to 22.7% of the total water area.

Many other characteristics saw a different outcome however. Lake density increased from roughly 0.019 lakes km2 for the subset, to 0.092 lakes km2 for the entire inventory. This was similarly followed by the NNI and z-score. Here, the subset had an NNI of 0.867 and z-score of -1.39, while the complete inventory had 0.565 and -10.02 respectively.
Discussion
Under representation
From the results, it’s implied that small glacial lakes are under-represented in the existing 2020 Greater Himalayas inventory, although the magnitude of which within the study area was small. Visual validation of NDWI identified six additional lakes that were not represented in the Zhang G et al. (2023) inventory, all of which being under the 50,000m2 size class. When these lakes are considered, with the 115 small lakes already present, roughly 5% of the small lake population is absent from the existing dataset. To conclude, the results support the hypothesis that missing lakes are concentrated among the smallest water bodies.

This pattern is consistent with known difficulties of mapping small glacial lakes from satellite imagery. Khadka et al. (2018), for example, applied a mapping area of minimum 3,600m2 to their Himalayan inventory, while other inventories have also applied a minimum criteria, allowing for consistency. There is reasoning behind these decisions, as very small water bodies are normally near the spatial limits of the image resolution, being difficult to reliably distinguish from shadow, snow, ice and other noisy pixels. It does also indicate that inventory completeness is partly determined by methodological definition, over the existence of a lake. As for this study, the use of 10m Sentinel-2 imagery gave finer spatial information than the Landsat imagery that was used in the regional reference inventory. Shukla et al. (2018) had similar practices, showing higher resolution imagery allows for the identification of smaller water bodies which would otherwise be difficult to find. The additional six lakes found shouldn’t be seen as errors in the Zhang et al. (2023) inventory. They instead show the additional detail that can become available when a regional inventory uses final resolution over a smaller area.

There are still limitations that can be found from the 5% missing lakes. The lakes found were initially seen using 0.15 NDWI. If there were lakes that were under this threshold, they would be missed. This is combined with the fact that NDWI produced a large amount of false positives and false negatives, that were associated with glaciers, shadow and clouds. The NDWI polygon areas also shouldn’t be seen as exact lake areas for this same reason.
NDWI performance
The experimentation of different thresholds shows the difficulty of using a fixed spectral index for glacial lake mapping. Reducing the NDWI value increases recall, but at the expense of a large increase in false positive classifications. This vast difference in accuracy presents the difficulty of applying a universal threshold in a mountainous environment. Shadow, snow and ice, sediment, and general noise can all affect the response to NDWI. Similar problems have been found in Himalayan glacial lake mapping, where classifications often needed additional screening, or manual correction (Shukla et al. 2018). In recent studies, automated mapping find snow, ice, and shadows as common areas of confusion.

Results given also show that the most appropriate threshold depends on the analysis itself. 0.20 was preferred for spatial agreement, while 0.15 was used for manual identification. This was done since a higher sensitivity is preferred for finding missed lakes, and also shows that a single threshold isn’t always optimal for both accurate and sensitive lake detection.
CNN
Using the CNN model, stronger segmentation was found at a pixel level, compared to the NDWI. At the test threshold of 0.85, precision was 0.909, recall 0.778, F1 0.838 and IoU 0.722. When applied to the complete AOI, F1 and IoU were lower at 0.771 and 0.627 respectively, but still outperformed NDWI 0.20 values. This in turn, supports the use of a CNN for this study. Different to a fixed threshold, segmentation can learn both spectral and spatial characteristics from it’s given imagery. Previous Himalayan research has also found this, showing the potential of deep networks for glacial lake mapping. Kaushik et al. (2022), as an example, had an F1 of 0.95 using a deep network supplied with multisource remote sensing information., which did also vary in performance between different test regions. Recent work in Bhutan has also shown strong results from deep learning segmentations.

On the other hand, the CNN didn’t outperform NDWI through the representation of smaller lakes. Using >50% coverage as the criterion, CNN only found 41 of the 115 reference lakes below 50,000m2 (35.7%), compared to 63 (54.8%) for NDWI 0.20. CNN performance improves strongly with lake size however, being able to identify every lake above 500,000m2. The difference shown here provides reasoning behind why using only segmentation metrics aren’t enough, when the analysis is regarding smaller features. Larger lakes contribute a higher number of pixels to precision, recall and IoU over smaller lakes. The model could’ve leaned towards the identification of bigger lakes, simply due to more pixels being correctly identified.

These results should also be interpreted in relation to the smaller training dataset. Only 146 image chips were available, despite lake and background samples being balanced. Studies in other areas have benefitted as a general rule, from using larger training datasets, or multisource inputs. Kaushik et al. (2022) trained their model using hundreds of images across multiple Himalayan sites and sources. Increasing the diversity of training samples that contain smaller lakes, shadows, debris, ice, and snow could improve the sensitivity of smaller objects. The full AOI comparisons should be seen as spatial agreement over independent validation, since portions of the complete area contributed chips during development of the model.
Do small lakes matter?
How important smaller lakes are depends on the surrounding environment. The 115 lakes that are below 50,000m2 represent 79.3% of the 145 lake inventory, yet only added 22.7% to the total lake area. Removing them would take inventory from 145 down to only 30 lakes, while the lake area would only go from 10.581 to 8.183km2. This is consistent with past Himalayan research, which shows strong positively skewed lake size distributions, where several smaller lakes coexist with a much smaller number of large lakes that contribute heavily to the total area (Shukla et al. 2018). Regional work has also found that recent central Himalayan lake expansion has been strongly influenced by smaller glacial lakes. These implications are clearer with the introduction of density and spatial organisation. Including smaller lakes increased the estimated density from 0.019 to 0.092 lakes per km2. The NNI also decreased from 0.867 for the 30 larger lakes, to 0.565 for all 145 lakes. The larger lake subset had a z-score of -1.39, which provides little evidence for a departure from spatial randomness, while the complete inventory had a z-score of -10.02, with a much shorter NNI.

The inclusion of small lakes does change the spatial structure from a weak clustering tendency, to a strongly clustered distribution. This suggests that small lakes aren’t just smaller versions of larger lakes, as they populate the landscape disproportionately. These concentrations may reflect local variables, such as glacier geometry, retreat, topography and availability of depressions. Himalayan research has similarly reported strong regional concentrations of glacial lakes and associations between new lakes, glacier retreats and fragmentation. Overall this produces an important implication, that total lake area alone isn’t a complete indicator of glacial lake change. An inventory that has several smaller lakes could be lacking in total water area, therefore appearing reasonably complete if evaluated only by area. It could also underestimate lake abundance and density, which would further alter conclusions that regard spatial organisation.
Limitations and future work
Several limitations are considered, and directly impact the results found. The Zhang G et al. (2023) inventory was used as reference data for accuracy assessment, but shouldn’t be interpreted as an error free definitive list. Previous results suggest that additional smaller features can be identified using higher resolution imagery. Furthermore, Sentinel-2’s 10m resolution still constrains the identification of very small lakes. Higher resolution could provide a stronger validation and more accurate boundaries, but it also prompts the question of if these very small lakes would impact results, considering they’re too small to be seen in lower resolutions. Additionally, multi-temporal imagery could distinguish persistent lakes from seasonal features. This could also be applied to CNN.

Since the CNN was developed from a relatively small single scene dataset, it’s only limited to just that time of the year. Future work could expand training across multiple Himalayan environments and times, incorporating additional information such as topography, radar imagery, or spectral indices. Multisource deep learning studies have already demonstrated the potential value of combining optical, radar and topographic information for glacial lake mapping.

A final limitation mentioned, NNI statistics are sensitive to the study area, and reduce each lake to a centroid. This can be misleading, as it assumes all lakes are of equal size. The analysis demonstrates that the inclusion of smaller lakes changes the spatial pattern, but doesn’t specify the process that causes said clustering. Further analysis could add glacial positions, elevation, slope and hydrological connectivity to assist for an explanation
Conclusion
This study looked into if small glacial lakes aren’t adequately represented in existing Himalayan inventory, how effectively they can be detected using Sentinel-2 imagery, and whether their inclusion changes interpretations about the area.

Six additional small lakes were visually validated outside the Zhang et al. (2023) inventory. When considered alongside the lakes that’re already mapped, this equals to roughly 5% of lakes missing. On top of this, the difference of the Zhang et al. (2023) dataset being in 2020, while Sentinel-2 data is in 2023, could’ve meant that these lakes simply weren’t here during the time of their recording. The existing inventory therefore captures the large majority of identified lakes, but false negatives were only found among the smallest features.

NDWI gave a simple means of water detection, but also provided a strong trade off between precision and recall. Out of all the values, 0.20 produced the strongest spectral performance. The CNN heavily improved segmentation at a pixel level, achieving a test F1 score of 0.838 and IoU of 0.722. However, NDWI was able to represent a large proportion of lakes, showing that high segmentation accuracy doesn’t directly correlate into the identification of smaller objects.

Small lakes had a disproportionate influence on the interpretation of the total lake population. Lakes below 50,000m2 accounted for 79.3% of the number of lakes, while only 22.7% of the total lake area. Including all lakes almost quintupled the estimated density, and revealed stronger spatial clustering.

Overall, the findings demonstrate that the capacity of importance for small glacial lakes, can’t be seen from area alone. Although individually small, collectively they are responsible for the estimates for abundance, density and spatial organisation. Future glacial lake monitoring should evaluate inventory completeness at an individual lake level, as well as total mapped water area, especially since higher resolutions and automated segmentation methods make smaller features easier to detect.
Bibliography
-	Kaushik, S., Singh, T., Joshi, P.K. and Dietz, A.J. 2022. Automated mapping of glacial lakes using multisource remote sensing data and deep convolutional neural network. International Journal of Applied Earth Observation and Geoinformation. [Online]. 115, 103085. Available from: https://doi.org/10.1016/j.jag.2022.103085.
-	Khadka, N., Zhang, G. and Thakuri, S. 2018. Glacial lakes in the Nepal Himalaya: inventory and decadal dynamics (1977–2017). Remote Sensing. [Online]. 10(12), 1913. Available from: https://doi.org/10.3390/rs10121913
-	McFeeters, S.K. 1996. The use of the Normalized Difference Water Index (NDWI) in the delineation of open water features. International Journal of Remote Sensing. [Online]. 17(7), pp.1425–1432. [Accessed 19 August 2026]. Available from: https://doi.org/10.1080/01431169608948714
-	Ronneberger, O., Fischer, P. and Brox, T. 2015. U-Net: convolutional networks for biomedical image segmentation. In: Navab, N., Hornegger, J., Wells, W.M. and Frangi, A.F. eds. Medical Image Computing and Computer-Assisted Intervention – MICCAI 2015. [Online]. Lecture Notes in Computer Science, 9351. Cham: Springer, pp.234–241. Available from: https://doi.org/10.1007/978-3-319-24574-4_28
-	Shukla, A., Garg, P.K. and Srivastava, S. 2018. Evolution of glacial and high-altitude lakes in the Sikkim, Eastern Himalaya over the past four decades (1975–2017). Frontiers in Environmental Science. [Online]. 6, 81. Available from: https://doi.org/10.3389/fenvs.2018.00081
-	Zhang, G., Bolch, T., Yao, T., Rounce, D.R., Chen, W., Veh, G., King, O., Allen, S.K., Wang, M. and Wang, W. 2023. Underestimated mass loss from lake-terminating glaciers in the greater Himalaya. Nature Geoscience. [Online]. 16, pp.333–338. Available from: https://doi.org/10.1038/s41561-023-01150-1
-	Xu, X., Liu, L., Huang, L. and Hu, Y. 2024. Combined use of multi-source satellite imagery and deep learning for automated mapping of glacial lakes in the Bhutan Himalaya. Science of Remote Sensing. [Online]. 10, 100157. Available from: https://doi.org/10.1016/j.srs.2024.100157.
