See the [Paradata](paradata.md) page for my methods, choices and problems.

## 1. Research Question

This project asks whether certain study spaces across campus are respected more by students than others. I became interested in this topic because certain areas of campus feel a little dirtier than others. This seemed interesting to me because certain buildings are used mostly by certain degrees (Mackenzie is mainly engineering, Loeb has a lot of environmental sciences, etc.). My initial question assumed that each study space was used by its intended students, but as I worked through collecting data, it became apparent to me that you cannot judge a space based on who is presumed to be there. So my question switched to whether certain buildings are treated with more respect than others. This idea then changed slightly to whether certain types of study spaces are treated differently.

## 2. Data Collection Strategy & Tool

I built a recording form in KoBoToolbox that asked for the building, the type of study space, the date and time, and how many people were in the area. It then recorded what was left behind: the type of garbage (such as food wrappers, chip bags or drink cans), whether the table was clean, a little messy or very messy, whether the chairs were pushed in, and any writing on the table or whiteboard. Each entry also included a photo and GPS location. I collected data on the weekend (Friday afternoon and Saturday morning) and early in the week (Monday evening and Tuesday) to add variety to my data. This is because campus is not as busy on the weekends, so it may be harder to catch study spaces the way students leave them. I visited the same areas of these study spaces over multiple days to see if there was a difference in the way they were day to day, but also because some of these buildings had one or two large main study areas.

![A study space as I recorded it]<img width="1536" height="2048" alt="image" src="https://github.com/user-attachments/assets/bf298517-830c-4da6-bef2-8d199e77b122" />


## 3. Data Collection & Transformation

In total, I recorded 50 submissions. To compare weekends and weekdays, I used the date each of each visit to determine weekday or weekend and marked whether any garbage was left behind. I then calculated the percentage of visits with garbage for each, and used a chi-square test to check whether the difference was likely real or just chance. For the sonification, I gave each visit a mess score based on the table condition (Clean = 1, A Little Messy = 3, Very Messy = 4). I cleaned the data in Excel and did the analysis in R using Google Colab. I originally planned to use space syntax, which measures how deep or tucked away each study space is, and I also tried several network graphs linking buildings, study spaces and what was left behind. However, I did not like the way these represented my data, since the networks showed how often I visited each space more than how messy it was. I switched to heat maps instead, which show the share of visits where each kind of mess was found and how strongly different things are correlated. These also gave a clearer and more visually appealing way to see the patterns.

Data: [pdap_data.csv](pdap_data.csv) · Code: [analysis notebook](pdap_analysis.ipynb)

## 4. Findings


### When spaces get messy
![Garbage left: weekend vs weekday](weekday_weekend.png)

| | Garbage left | No garbage | Total |
|---|---|---|---|
| Weekday visits | 11 (58%) | 8 | 19 |
| Weekend visits | 2 (7%) | 27 | 29 |

> Chi-square test (with Yates' correction): χ²(1, N = 48) = 12.65, p < 0.001

[what it means, 1–2 paragraphs]

### Which spaces get messy
![What gets left behind at each type of study space](left_behind.png)

[1–2 paragraphs]

![A messy open table](photo_messy.jpg)

### How it all connects
![Correlation grid](correlation_grid.png)

[1 paragraph]

### Listen to the data
Low notes = clean tables, high notes = messy ones.

**Library**
<audio controls src="library.mp3.mp3"></audio>

**Loeb**
<audio controls src="loeb.mp3"></audio>

**Mackenzie**
<audio controls src="mackenzie.mp3"></audio>

**Nicol**
<audio controls src="nicol.mp3"></audio>

[1 paragraph: what you hear, what sound shows that charts don't]

## Conclusion
[your writing]
