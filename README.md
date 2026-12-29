# VariCAT: Embedding Categorical Objects in Visual Scenes Using Generative AI

VariCAT is a database of 1,728 photographs of everyday scenes into which objects were inserted with generative AI. The objects vary systematically in category, color, scene, location, and exemplar, so the images can be used in visual search and scene-perception experiments that require controlled variation of these properties.

This repository includes data and analysis files for the *Frontiers in Psychology: Cognition* article by Ariel M. Alvarez and Arryn Robbins. [AUTHORS: add full citation and DOI once published]

**Download the image database and experiment scripts:** https://drive.google.com/drive/folders/1K1tPBMbczNQ8qUiFVFzLtYNSb1m4D6GX?usp=sharing

## The image set

The database is organized as 12 object categories × 2 colors × 2 scenes = 48 object–color–scene combinations. Each combination appears at 6 locations within the scene, with 6 exemplars (different instances of the object) at each location: 48 × 6 × 6 = 1,728 images. Images are 1,024 × 683 pixels.

| Object | Colors | Scenes |
|---|---|---|
| Bottle | pink, purple | Hall, Street |
| Bracelet | green, pink | Bathroom, Living room |
| Candle | pink, purple | Bedroom, Shop |
| Car key | purple, yellow | Garage, Kitchen |
| Clock | green, red | Bakery, Office |
| Flip-chart marker | green, red | Bakery, Office |
| Glasses | green, pink | Bathroom, Living room |
| Scissors | purple, yellow | Garage, Kitchen |
| Shoes | pink, purple | Hall, Street |
| Tie | pink, purple | Bedroom, Shop |
| Toy digger | blue, yellow | Garden, Park |
| Watering can | blue, yellow | Garden, Park |

Image files are named `Object_Color_Scene_Location_Exemplar.jpg`, for example `Bottle_Pink_Hall_1_6.jpg` is the pink bottle in the hall scene at location 1, exemplar 6.

## Image ratings

To help users choose images, we collected ratings of 288 of the 1,728 images from 73 online participants (Prolific). From each object–color–scene combination we rated six images, covering every location once and every exemplar once. On each trial, participants searched for the named object, named its color, and rated the object on three 7-point scales:

- **Realism:** "How REALISTIC does the circled object look in this photo?" (1 = *not at all realistic*, 7 = *completely realistic*)
- **Typicality:** "How TYPICAL is the circled object as an example of: [category]?" (1 = *not at all typical*, 7 = *very typical*)
- **Plausibility:** "How PLAUSIBLE is it that this object could be in this place?" (1 = *not at all plausible*, 7 = *completely plausible*)

Each image was rated by 14–20 participants (median 18). Image means were reliable (ICC = .80 for realism, .79 for typicality, .89 for plausibility). Full methods and results are reported in the article.

**Notes for users**

- Most combinations were rated favorably. The clear exceptions are the **purple and yellow car keys in the garage**, which received the lowest realism and typicality ratings and were often hard to find. We recommend excluding these images or using them with caution.
- Ratings exist for 288 images. For the other 1,440, the combination means (`ratings_by_object_color_scene.csv`) are the best available estimates.
- Color naming was least accurate for pink, purple, and red objects, which were often confused with one another. Check the `color_named_as_intended` column if precise color identity matters for your study.
- Realism and typicality are highly correlated (*r* = .80 across images); plausibility mainly reflects the object–scene pairing.

## Files in this repository

| File | Contents |
|---|---|
| `ratings_by_image.csv` | One row per rated image: the 288 edited images (`source` = `AI`) and 12 unedited photographs from the BOiS database (`source` = `Real`), included only as a general reference point for the scales. |
| `ratings_by_object_color_scene.csv` | One row per object–color–scene combination (48 rows), pooled over its six rated images. |
| `ratings_by_object_color.csv` | One row per object–color pairing (24 rows), pooled over both scenes. |
| `VariCat Results.xlsx` | Trial-level data from the visual search experiment reported in the article. |
| `Instructions to Research Assistants for Generating Scene Stimuli.docx` | The procedure used to create the images with generative AI. |

### Columns in the ratings files

| Column | Meaning |
|---|---|
| `file` | Image file name (image-level file only) |
| `source` | `AI` = edited VariCAT image; `Real` = unedited BOiS photograph (image-level file only) |
| `cat`, `color`, `scene` | Object category, intended color, and scene |
| `loc`, `ex` | Location (1–6) and exemplar (1–6) (image-level file only) |
| `n_raters` | Number of participants who rated the image(s) |
| `realism_mean`, `realism_sd` | Mean and SD of the realism ratings (1–7) |
| `typicality_mean`, `typicality_sd` | Mean and SD of the typicality ratings (1–7) |
| `plausibility_mean`, `plausibility_sd` | Mean and SD of the plausibility ratings (1–7) |
| `color_named_as_intended` | Proportion (0–1) of trials on which the object's color was named as the intended color (excludes participants who reported difficulty seeing colors) |
| `most_common_color_named` | The color name participants chose most often |
| `found_pct` | Proportion (0–1) of trials on which participants found the object within 10 s |
| `cannot_find_or_timeout_pct` | Proportion (0–1) of trials on which participants reported they could not find the object or ran out of time |
| `find_rt_median_ms` | Median time (ms) to find the object, on trials where it was found |
| `n_images` | Number of rated images pooled (combination file only) |
| `realism_rank` | Rank of the combination by mean realism, 1 = most realistic (combination file only) |
| `realism_rank_in_category` | Rank of the image by mean realism among edited images of the same object, 1 = most realistic (image-level file only) |

## Citation

If you use VariCAT, please cite: [AUTHORS: add citation]

## License

[AUTHORS: add license, e.g., CC BY 4.0 for images and data]

## Contact

[AUTHORS: add contact]
