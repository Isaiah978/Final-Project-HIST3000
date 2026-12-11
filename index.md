See the [Paradata](paradata.md) page for my methods, choices and problems.
See [Course Exercises](exercises.md) to see the course exercises I interacted with and my experiences with them. 
## 1. Research Question

This project asks whether certain study spaces across campus are respected more by students than others. I became interested in this topic because certain areas of campus feel a little dirtier than others. This seemed interesting to me because certain buildings are used mostly by certain degrees (Mackenzie is mainly engineering, Loeb has a lot of environmental sciences, etc.). My initial question assumed that each study space was used by its intended students, but as I worked through collecting data, it became apparent to me that you cannot judge a space based on who is presumed to be there. So my question switched to whether certain buildings are treated with more respect than others. This idea then changed slightly to whether certain types of study spaces are treated differently.

## 2. Data Collection Strategy & Tool

I built a recording form in KoBoToolbox that asked for the building, the type of study space, the date and time, and how many people were in the area. It then recorded what was left behind, the type of garbage (such as food wrappers, chip bags or drink cans), whether the table was clean, a little messy or very messy, whether the chairs were pushed in, and any writing on the table or whiteboard. Each entry also included a photo and GPS location. I collected data on the weekend and early weekdays. This is because campus is not as busy on the weekends, so it may be harder to catch study spaces the way students leave them. I visited the same areas of these study spaces over multiple days to see if there was a difference in how they were left from day to day, but also because some of these buildings had one or two large main study areas.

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

Garbage was left behind far more often early in the week than on the weekend. On weekday visits (Monday and Tuesday), garbage was found 11 out of 19 times (58%), compared to only 2 out of 29 times (7%) on the weekend visits (Friday afternoon and Saturday morning). I counted Friday afternoon as part of the weekend because campus was already quiet and felt more like a weekend than a school day. The chi-square test shows a difference this large is very unlikely to be due to chance (p < 0.001).

One explanation is how busy campus was. On weekday visits there were about 4 people in each study area on average, compared to about 2 on the weekend, and visits where garbage was left had more people around than visits without it. More students using a space means more chances for something to be left behind. I think this happens for a few reasons, more people simply means more chances for a mess, students rushing between classes may not take the time to clean up after themselves, and many students eat on campus between classes during the week, which adds more food garbage. However, this result has an important limit. My weekday visits were in the evening when I was finished all my classes, while my weekend visits were in the afternoon or morning. This means the difference could be partly about time of day rather than weekday versus weekend, since evening visits come after a full day of use. I also do not know when the cleaning staff come through each building, which could change the results I found.


### Which spaces get messy
![What gets left behind at each type of study space](assets/WhatsFoundAtEachStudySpace.png)

The type of study space made a clear difference to how it was left. Open tables were the messiest with 82% of the visits having the table left at least a little messy, 77% had chairs not pushed in, and 36% had garbage left behind. Open tables were also the only type with whiteboard writing or personal items left behind, although this is partly because the whiteboards are near open tables. Fixed table-chairs, where the seat is attached to the table and floor, were the cleanest, at 20% or less for everything I recorded. Closed-in desks fell in between.

I think open tables get messier because they are usually used by groups, who bring more food and belongings than one person studying alone. Open tables are also shared, so they can feel like nobody's responsibility, while a fixed single seat feels more like your own space for the time you are there. It is also important to be careful with some of these results. I only recorded single tables 4 times and large tables 3 times, so one messy visit changes their percentages a lot. The comparison between open tables (22 visits) and fixed table-chairs (10 visits) is the most reliable. My "marks on table" results are also probably too low, because I filled in that question less often in my later visits.

### How it all connects
![Correlation grid](assets/HeatMapForPDAP.png)

This correlation grid shows which things tended to happen together across all 45 visits with a recorded table condition. Red squares mean two things happened together more often, and blue squares mean they rarely did. The bottom row shows what goes with a messy table. Messiness was most strongly connected to open tables (0.55), chip bags (0.43), soft drinks and food wrappers (0.32), and weekday visits (0.31). It was negatively connected to fixed table-chairs (−0.37), meaning those spaces were usually clean. This supports both of my other findings. The space type and the day of the week both relate to how a space is left. I think respect depends on the type of space, but also on where the space is located on campus. Nicol is a large building right at the front of campus, Mackenzie is more hidden, and Loeb is at the very back for most people. A building's location may change how many people pass through it and how often its study spaces are used, which could affect how they are left. Some squares are not meaningful findings. A building can never correlate positively with another building, because each visit only happened in one place, so those squares are always blue.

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

Each building's audio plays its visits in the order I recorded them, with low notes for clean tables and high notes for messy ones. When I listened, the Nicol building jumped around a lot, switching back and forth between clean and messy visits. Loeb had a good amount of layers and differences, starting high on Friday afternoon, settling down on Saturday morning, and climbing again on Monday. Mackenzie was mostly low sounding with only a couple of high peaks, which came from its Monday evening visits. The Library was fairly noisy throughout, mixing clean and messy visits with its messiest visit on Monday evening. I think the sound adds an aspect of the data that you can feel. It is one thing to read the graphs, but it is another to hear the variability of the sound and know that one building is noisier or busier sounding than another. Hearing the data in order also shows the pattern over time. The jump in messiness on Monday stands out in almost every building, which matches my chi-square result. If I did this again, I would add a question to my form that is designed for the sonification, such as a 1 to 5 messiness rating, so I could create the sound directly from what I recorded instead of building a score afterward.

## Conclusion

Overall, my data suggests that some study spaces are treated with more respect than others, but this depends more on the type of space and how busy it is than on which program uses the building. Open tables, which are shared and often used by groups, were left messy much more often than fixed table-chairs, and spaces were left with more garbage early in the week, when campus is busier. This is interesting to look at and see how study spaces (especially group settings) are left dirtier. I also think a building's location on campus may play a role, since Mackenzie, which is more hidden, was the cleanest, although Loeb, which is at the back of campus, was one of the messiest, so location alone does not explain it. If I did this project again, I would record an ID for each table so the same spot could be tracked across visits, add a "None" option for garbage so a blank answer is never unclear, visit at the same time of day each session, and try to find out when the cleaning staff come through each building. These changes would make it easier to tell whether the patterns I found are about how students treat these spaces, or about when and how they are used and cleaned.
