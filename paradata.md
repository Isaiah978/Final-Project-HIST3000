---
layout: default
title: Paradata
---

[← Back to the project](index.md)

# Paradata: Choices, Issues, and Implications

## 1. Defining the Question

**Choices made:** My question changed three times. At first, I wanted to compare how different levels of study (undergraduate, graduate and PhD) and different programs respect their campus spaces, for example the Loeb Building compared to Mackenzie and Canal. I narrowed this to public study spaces, then to whether certain buildings are treated with more respect than others, and finally to whether certain types of study spaces are treated differently, because that is where my data showed the clearest patterns.

**Issues encountered:** I could not get into graduate student spaces, so I could not compare levels of study. After my first visits, I also realized that public study spaces are open to anyone, so I could not know who actually used a space just from which building it was in. A Mackenzie study space is not only used by engineering students. 'Respect' was hard to define and measure, since I could only see what people left behind. I also never saw any cleaning happen, so I could not answer whether cleaning staff treat some buildings differently.

**Implications:** My project can say how spaces were left, but not who left them. It cannot make claims about specific programs or levels of study. "Respect" is also measured indirectly, through garbage, table condition and chairs, so a messy space might reflect how busy it is or when it was cleaned rather than a lack of respect.

## 2. Designing & Building the Collection Strategy / Tool

**Choices made:** I built my recording form in KoBoToolbox because we learned it in class and it works on a phone, records GPS, and lets me attach a photo to each entry. I tested it in November. It records the building, type of study space, date and time, number of people, garbage by type, table condition, chairs pushed in, writing on the table, whiteboard writing, personal items, and lights or screens left on. I chose four buildings (MacOdrum Library, Mackenzie, Nicol and Loeb) because they are high-traffic and have different kinds of study areas. I changed my original locations on a roommate's advice, because there were very few study spaces where I first looked. In each building I tried to record spots near the entrance and spots that were more tucked away, and I visited the same areas over several days.

**Issues encountered:** My form had no "None" option for garbage, so a blank answer could mean "no garbage" or "forgot to answer." I did not include a question for a spot ID, and the GPS was only accurate to about 10 to 30 metres, which is not precise enough to tell tables apart. I also filled in the "writing on the table" question mostly on my first two days. For privacy, I only used photos with no people, faces, screens or ID cards in them. I changed my form during collection, so my export includes more than one form version, and my study space question was still named 'New Question,' the default KoBo label. The 'number of people' question also let me pick more than one answer by mistake.

**Implications:** Because I could not track the same table across visits, I could not measure when a space was cleaned, and I dropped my plan to use space syntax. Some library spots were picked partly because they were easier to photograph, so my spots were not chosen at random. My own idea of "a little messy" versus "very messy" also shaped the data, since another person might judge the same table differently.

## 3. Collecting & Transforming the Data

**Choices made:** I recorded 52 submissions and cleaned them in Excel: I removed two empty submissions sent by accident and set aside my first two visits (Nov 11 and Dec 1) as a pilot, leaving 48 visits. I treated blank garbage answers as no garbage. Three visits were missing information, so I filled them in from the trend at the same spots and marked them in a "filled_in" column: two Mackenzie visits had no table condition, so I used "Clean" because every other weekend Mackenzie visit was clean, and one Monday evening visit had no building, so I set it to Mackenzie because it was recorded right after my Mackenzie visits. I added columns for weekday or weekend and for whether any garbage was left. For the sonification, I scored each visit as Clean = 1, A Little Messy = 3 and Very Messy = 4, starting at 1 so clean visits still make a sound and skipping 2 so the jump to messy is easy to hear.

**Issues encountered:** The chairs question had three answers (all, some, none), so for some analyses I had to combine them. In Google Colab, my CSV upload kept failing, so I loaded the data directly in the code instead. I also got errors when columns were missing, which I fixed by reloading the data. Two visits had two answers for the number of people.

**Implications:** The three filled-in values are estimates, not observations, and they slightly change the Mackenzie counts. Counting Friday as weekend, and having most weekday visits on Monday evening, means my weekday result could partly be about time of day instead. The number of visits was uneven between buildings (Library 14, Loeb 14, Mackenzie 11, Nicol 9) and between space types (only 4 single tables and 3 large tables), so some percentages are based on very few visits. My "marks on table" results are probably too low.

## 4. Communicating Findings on a One-Page Website

**Choices made:** I organized the findings around three questions: when spaces get messy, which spaces get messy, and how it all connects. I tried several network graphs based on the Week 7 exercises (a three-column network, a force-layout network, a network weighted by average mess, and a correlation network), but they mostly showed how often I visited a space instead of how messy it was, so I switched to a bar chart, a grid of what was left behind at each type of study space, and a correlation grid. I added a table of counts next to the chi-square result so readers can see the real numbers, and three photos to show what clean, a little messy and very messy look like. I made one sound file per building so each one can be heard on its own, with a short note explaining that low notes mean clean and high notes mean messy. Every image has a short text description for accessibility. I organized my repository into folders for raw data, cleaned data, scripts, tools and assets.

**Issues encountered:** In Colab, my correlation grid displayed too small and the numbers overlapped, so I had to make the plot bigger and save it as a separate image. TwoTone is no longer being developed, so it was a bit glitchy. I was not sure whether a value of 0 would make a sound, which is why I started my scale at 1. TwoTone plays every column at the same time, so my first file played four unrelated visits at once. I switched to one file per building. I wanted a second "dirt" track that only plays on messy visits, but I could not get it working, so I relied on pitch and a written note. My exported audio files ended up with doubled names (like library_mp3.mp3), and I had to match those exactly in my page. I first pasted an image as a GitHub upload link instead of a file in my folder, which broke it on the website. While looking for a website template, I found some (like a Next.js setup and the Jekyll Serif theme) that needed far more setup than I had time for, so I chose a simpler option.
I was new to GitHub, so things like finding the edit button and making folders took time to figure out.

**Implications:** Percentages and colour scales make differences look clear, but some are based on very few visits. The correlation grid shows what happens together, not what causes what. The sound files are an interpretation of my data: choosing which notes mean "messy" shapes how the buildings sound. By focusing on the clearest patterns, the website may make the results look more certain than a 48-visit sample can support.

## Help and Credit

- Dr. Graham gave me advice that changed my recording methods and approved my extension. My analysis is based on the R and network exercises from class.
- My roommate suggested better locations for collecting data.
- I used Claude (an AI assistant) to help clean my data, write the R code for my charts and test, and help edit and draft my writing from my own notes and ideas. I collected all the data, ran the code in Colab, fixed errors, chose which visuals to keep, and decided on my interpretations.
- Tools: KoBoToolbox, Excel, R in Google Colab, TwoTone, GitHub Pages.



