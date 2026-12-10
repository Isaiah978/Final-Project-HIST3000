See the [Paradata](paradata.md) page for my methods, choices and problems.

## 1. Research Question

This project asks whether certain study spaces across campus are respected more by students than others. I became interested in this topic because certain areas of campus feel a little dirtier than others. This seemed interesting to me because certain buildings are used mostly by certain degrees (Mackenzie is mainly engineering, Loeb has a lot of environmental sciences, etc.). My initial question assumed that each study space was used by its intended students, but as I worked through collecting data, it became apparent to me that you cannot judge a space based on who is presumed to be there. So my question switched to whether certain buildings are treated with more respect than others. This idea then changed slightly to whether certain types of study spaces are treated differently.

## 2. Data Collection Strategy & Tool

I built a recording form in KoBoToolbox that asked for the building, the type of study space, the date and time, and how many people were in the area. It then recorded what was left behind: the type of garbage (such as food wrappers, chip bags or drink cans), whether the table was clean, a little messy or very messy, whether the chairs were pushed in, and any writing on the table or whiteboard. Each entry also included a photo and GPS location. I collected data on the weekend and early weekdays. This is because campus is not as busy on the weekends, so it may be harder to catch study spaces the way students leave them. I visited the same areas of these study spaces over multiple days to see if there was a difference in how they were left from day to day, but also because some of these buildings had one or two large main study areas.

## 3. Data Collection & Transformation

In total, I recorded 52 submissions. Before analyzing them, I removed two empty entries that were submitted by accident and two test entries from before my main data collection, which left 48 visits. To compare weekends and weekdays, I used the date of each visit to label it as weekday or weekend and marked whether any garbage was left behind. I then calculated the percentage of visits with garbage for each, and used a chi-square test to check whether the difference was likely real or just chance. For the sonification, I gave each visit a mess score based on the table condition (Clean = 1, A Little Messy = 3, Very Messy = 4):

| Clean | A little messy | Very messy |
|---|---|---|
| ![Clean table](assets/CleanStudySpace.jpg) | ![A little messy table](assets/ALittleMessyStudySpace.jpg) | ![Very messy table](assets/VeryMessyStudySpace.jpg) |

I cleaned the data in Excel and did the analysis in R using Google Colab. I originally planned to use space syntax, which measures how deep or tucked away each study space is, and I also tried several network graphs linking buildings, study spaces and what was left behind. However, I did not like the way these represented my data, since the networks showed how often I visited each space more than how messy it was. I switched to heat maps instead, which show the share of visits where each kind of mess was found and how strongly different things are correlated. These also gave a clearer and more visually appealing way to see the patterns.

Data: [raw](data/raw/) · [cleaned](data/clean/pdap_data.csv) · Code: [analysis notebook](https://github.com/Isaiah978/Final-Project-HIST3000/blob/main/scripts/pdap_analysis.ipynb) · Tool: [KoBo form](tools/)


## 4. Findings

### When spaces get messy
![Garbage left: weekend vs weekday](assets/weekday.vs.weekend.png)

| | Garbage left | No garbage | Total |
|---|---|---|---|
| Weekday visits | 11 (58%) | 8 | 19 |
| Weekend visits | 2 (7%) | 27 | 29 |

> Chi-square test (with Yates' correction): χ²(1, N = 48) = 12.65, p < 0.001

[what it means, 1–2 paragraphs]

### Which spaces get messy
![What gets left behind at each type of study space](assets/WhatsFoundAtEachStudySpace.png)

[1–2 paragraphs]

### How it all connects
![Correlation grid](assets/HeatMapForPDAP.png)

[1 paragraph]

### Listen to the data
Low notes = clean tables, high notes = messy ones.

**Library**
<audio controls src="assets/library_mp3.mp3"></audio>

**Loeb**
<audio controls src="assets/loeb_mp3.mp3"></audio>

**Mackenzie**
<audio controls src="assets/mackenzie_mp3.mp3"></audio>

**Nicol**
<audio controls src="assets/nicol_mp3.mp3"></audio>

[1 paragraph: what you hear, what sound shows that charts don't]

## Conclusion
[your writing]
