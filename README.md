# Your Phone Knows Who You're With

Your phone tracks all kinds of data through the tiny sensors it has, and it may know more than you think. This project aims to see if we can accurately model whether a person is with their friends or with co-workers from phone sensor data alone.

---

## Introduction

Inspired by the [ExtraSensory](https://extrasensory.ucsd.edu/) dataset collected by researchers at UCSD in 2015-2016, I wanted to explore how the devices we use and carry around with us every day can be used and modeled to generate (or more accurately, predict) some really interesting insights about us, the people who use these devices! You may not know it, but our phones and watches have a bunch of teeny-tiny sensors that constantly track information like our location, audio, temperature, light, the speed at which we're going at, which direction we're headed, and a bunch more. These devices also track device-specific information, like battery, wifi availability, app statuses, whether a user is on the phone, etc., and this may not be as exciting as the other sensor data listed above but is nonetheless still really important information! 

Now, I was really curious as to **if our phones could know, or somehow predict, whether we were with other people**, which is what this project focuses on, although with a bit of nuance. And why is this interesting to me (or possibly to you as well)? If your phone can detect whether you're with others, it can learn social context and adapt to your current social environment. For example, if you're at your friend's party, you probably don't want to be disturbed by your phone's notifications, and a phone can learn that and adapt to give less notifications and only the most important ones. There's practical implications beyond just for the "fun of it", but mostly this project is motivated by the simple question of a phone being able to predict a person's social setting. Now onto the project!

This project's analysis, modeling, and findings are based completely on the `ExtraSensory` dataset that at a macroscopic level, contains data about a user's self-reported context (i.e. labels) and their matching phone and smartwatch sensor data measurements. The dataset contains the data of 60 unique users, each in separate CSV files. 

In total, after combining the data of all 60 users, there are 377,346 rows of data, each representing a minute of collected data for a given user, and there are 279 columns of data, where 51 of the columns are user self-reported labels about what they were doing in the moment (i.e. questions asked by the researcher), 225 of the columns being sensor data collected by phones and watches, and the remaining columns being `timestamp`, `label_source`, and `uuid`, a column which I created when merging the CSVs to keep track of which row observation belonged to which user. There's a lot at hand here, but I will unpack everything one by one. Note that although each row of data corresponds to a 'minute', in reality it's about ~20 seconds of captured sensor data within that given minute, along with the labels.

The researchers behind this dataset have already done some data preprocessing, so categorical columns are already one-hot encoded and denoted by columns of 1s ("yes") and 0s ("no"). 

Here are some of the labels, denoted by `label:<context>` columns. There are 51 in total, so I'm only showing a few, but I've grouped them by general categories for ease of viewing.

| Category | Example labels | What the user reported |
|---|---|---|
| Body posture | `label:SITTING`, `label:LYING_DOWN`, `label:OR_standing` | How they were positioned |
| Movement | `label:FIX_walking`, `label:FIX_running`, `label:BICYCLING` | How they were moving |
| Transportation | `label:IN_A_CAR`, `label:ON_A_BUS`, `label:DRIVE_-_I_M_THE_DRIVER` | How they were getting around |
| Location | `label:LOC_home`, `label:LOC_main_workplace`, `label:AT_SCHOOL` | Where they were |
| Daily activities | `label:EATING`, `label:COOKING`, `label:SLEEPING` | What they were doing |
| Work and school | `label:COMPUTER_WORK`, `label:IN_A_MEETING`, `label:IN_CLASS` | Work or study activities |
| Social settings | `label:AT_A_PARTY`, `label:AT_A_BAR`, `label:TALKING` | Social activities |
| Phone position | `label:PHONE_IN_POCKET`, `label:PHONE_IN_HAND`, `label:PHONE_ON_TABLE` | Where the phone was |
| **Social Context** | **`label:WITH_FRIENDS`**, **`label:WITH_CO-WORKERS`** | **Who they were with** |

Of the 225 columns representing sensor data, there are 11 sensor groups, as listed in the table below. 
In the dataset, the name of each sensor data column starts with the group it belongs to, with `location:best_horizontal_accuracy` being an example.

| Sensor group | # of columns | What it measures |
|---|---|---|
| `raw_acc` | 26 | Phone accelerometer: how the phone is moving and shaking |
| `proc_gyro` | 26 | Phone gyroscope: how the phone is rotating |
| `raw_magnet` | 31 | Phone magnetometer: the magnetic field around the phone |
| `watch_acceleration` | 46 | Smartwatch accelerometer: how the wrist is moving |
| `watch_heading` | 9 | Smartwatch compass: which direction the wrist is facing |
| `location` | 11 | Location features computed by the researchers afterward (speed, area moved, accuracy) |
| `location_quick_features` | 6 | Location features computed on the phone itself |
| `audio_naive` | 26 | Microphone summaries: the average and spread of 13 MFCCs |
| `audio_properties` | 2 | Overall audio loudness information |
| `discrete` | 34 | Phone states as 0/1 columns (wifi, battery, ringer mode, app state, on a call) |
| `lf_measurements` | 8 | Low-frequency readings like light, pressure, temperature, humidity, and battery level |

There's just too many columns for me to realistically show all of them, so these are some of the more important and useful ones. Hopefully all of this data isn't too overwhelming, I do promise to try my best to be as clear and straightforward in describing this project! For the sake of not boring you as the reader, here is a glimpse of some relevant columns, which are also used later in the modeling portion of this project. 

| Column | Description |
|---|---|
| `uuid` | Which user the minute belongs to (unique ID per user). |
| `timestamp` | When the minute was recorded, in Unix seconds. Converted to Pacific time to get the hour of day and day of the week. |
| `label:WITH_FRIENDS` | 1 if the user reported being with friends that minute |
| `label:WITH_CO-WORKERS` | 1 if the user reported being with co-workers that minute  |
| `audio_naive:mfcc0:mean` … `audio_naive:mfcc12:std` (26 columns) | The average and spread of 13 MFCCs, numbers that summarize what the phone's microphone heard (e.g. loudness and pitch) |
| `audio_properties:max_abs_value` | The loudest point in the audio recording (log scale) |
| `location:num_valid_updates` | How many location updates the phone received during the recording |
| `location:best_horizontal_accuracy` | How precise the phone's best location reading was, in meters (smaller = more precise) |
| `location:log_diameter` | Log of the size of the area the user moved around in during the recording |
| `discrete:wifi_status:is_reachable_via_wifi` | 1 if the phone was connected to wifi |
| `discrete:battery_state:is_charging` | 1 if the phone was charging |
| `discrete:battery_state:is_full` | 1 if the battery was fully charged |
| `discrete:ringer_mode:is_normal` | 1 if the ringer was on |
| `discrete:ringer_mode:is_silent_no_vibrate` | 1 if the phone was silenced with vibration off |
| `discrete:ringer_mode:is_silent_with_vibrate` | 1 if the phone was silenced with vibration on |
| `discrete:app_state:is_active` | 1 if the ExtraSensory app was open on screen |
| `discrete:on_the_phone:is_True` | 1 if the user was on a phone call |

Because I'm interested in whether we can use device data to tell if someone is with others, the columns `label:WITH_FRIENDS` and `label:WITH_CO-WORKERS` are exactly what I need and what suits my project. Specifically, with these two labels in mind, this project asks: **using only phone sensor data, can we predict whether someone is with friends or with co-workers in a given minute?** 

However, before we can truly answer this, we got some data cleaning and exploring to do before we do the exciting stuff which is making a model!

---

## Data Cleaning and Exploratory Data Analysis

To clean my dataset to appropriately align with my project's aim of predicting whether a user is with friends or co-workers, I took the following steps.

1. Kept only rows where exactly one of WITH_FRIENDS or WITH_COWORKERS is 1 (i.e. user exclusively with one or the other). Observations with neither labels suggest that user was alone, with other people, or unreported. And rows with both were ambiguous and did not give useful information, so those were dropped as well.
2. Created a column `with_who` instead of relying on the above two columns.
3. Converted `timestamp` from seconds to PDT/PST dates in new `time` column
4. Created a column for `hour` and `minute` 
5. Dropped `WITH_FRIENDS`, `WITH_COWORKERS`, and `timestamp` as those columns are now redundant.

After cleaning, I was left with 29,207 minutes (I will refer to rows "minutes" now, since that is more accurate to what a row represents) and 85 columns, where 4 columns were created by me (`with_who`, `time`, `hour`, `minute`) and the rest of the columns being sensor data. Below are what the first five rows of the cleaned dataset looks like. I've selected a couple columns, since it's impossible to fit all 85 columns into a viewable table.

rows: 29207
| uuid                                 | time                      |   hour |   location:num_valid_updates |   audio_naive:mfcc0:mean |   discrete:wifi_status:is_reachable_via_wifi | with_who   |
|:-------------------------------------|:--------------------------|-------:|-----------------------------:|-------------------------:|---------------------------------------------:|:-----------|
| 00EABED2-271D-49D8-B599-1D4A09240601 | 2015-10-05 14:06:01-07:00 |     14 |                            4 |                 -4.21966 |                                            1 | co-workers |
| 00EABED2-271D-49D8-B599-1D4A09240601 | 2015-10-05 14:07:01-07:00 |     14 |                            7 |                 -7.50561 |                                            1 | co-workers |
| 00EABED2-271D-49D8-B599-1D4A09240601 | 2015-10-05 14:08:01-07:00 |     14 |                            8 |                 -7.96677 |                                            1 | co-workers |
| 00EABED2-271D-49D8-B599-1D4A09240601 | 2015-10-05 14:09:01-07:00 |     14 |                            8 |                 -5.36793 |                                            1 | co-workers |
| 00EABED2-271D-49D8-B599-1D4A09240601 | 2015-10-05 14:10:31-07:00 |     14 |                            8 |                -13.4158  |                                            1 | co-workers |

#### A Peek at Missingness

I then took a look at the missingness of each column. Below is a table of most  proportion of missing columns, sorted in descending order. I've included a few for demonstration purposes, as most columns (in fact, all except for location sensor data) have less than 3% missing data.

| Column | Proportion missing |
|---|---|
| `location:min_speed` | 0.69 |
| `location:max_speed` | 0.69 |
| `location:min_altitude` | 0.39 |
| `location:max_altitude` | 0.39 |
| `location:best_vertical_accuracy` | 0.39 |
| `location:log_longitude_range` | 0.23 |
| `location:log_latitude_range` | 0.23 |
| `location:best_horizontal_accuracy` | 0.22 |
| `location_quick_features:mean_abs_lat_deriv` | 0.22 |
| `location_quick_features:mean_abs_long_deriv` | 0.22 |
| `location_quick_features:std_long` | 0.21 |
| `location_quick_features:std_lat` | 0.21 |
| `location_quick_features:long_change` | 0.21 |
| `location_quick_features:lat_change` | 0.21 |
| `location:num_valid_updates` | 0.19 |
| `location:log_diameter` | 0.19 |
| `location:diameter` | 0.19 |
| `audio_naive:mfcc0:std` | 0.03 |

It seems like location features (`location` and `location_quick_features`) have the most missingness out of all the sensor groups. I will perform an assessment of missingness in the next section with relevant analysis, but in terms of this project, we won't be using many location features except for a few.

Now, let's do some data exploring. I did both univariate EDA and bivariate EDA, and I included an interesting aggregate when analyzing the data.

#### Univariate EDA #1: Class (Im)balance?

I wanted to see the distribution of minutes whose `with_who` column was "friends" compared to "co-workers". I'll refer to such minutes as "friends minutes" and "co-worker minutes" from now on. The purpose of this was to see if there was a major class imbalance that would affect my project's analysis and modeling impact. Below each EDA/aggregate is a graph, and here we see that there seems to be a class imbalance in terms of minutes, favored towards the number of friends minutes. 82% of minutes are friends, the 18% are co-workers. We will have to take this into account from now on and modeling appropriately to this new fact.

<iframe
  src="assets/uni_eda_1.html"
  width="100%"
  height="600"
  frameborder="0"
></iframe>

#### Univariate EDA #2: Audio Peak Levels

Let's take a look at the max/peak audio values for users on a histogram to see if we can notice any interesting trends in the distribution. Observe that we have two distributions on the graph, and they follow a similiar shape. This does not mean the negative audio peaks are invalid data! Different phones store audio differently, so that may explain why there are a lot of negative minutes, but it looks both distributions have a similar shape. Note that the ExtraSensory dataset contains data from iPhone and Android users, so that may explain why we see two similiar but offsetted distributions, but we cannot be definitive in making this statement, so I'll consider them as two groups: "low-range" and "high-range". We will have to account for this by standarizing the values when preprocessing (done later during the modeling stages).


<iframe
  src="assets/uni_eda_2.html"
  width="100%"
  height="600"
  frameborder="0"
></iframe>

Alright, cool. Onto Bivariate EDAs!

#### Bivariate EDA #1: Friend vs. Co-worker minutes over the course of a day (by the hour)

In doing this bivariate EDA comparing the hour-by-hour distribution of minutes for friends and co-workers friends, I wanted to answer the question: *do friend minutes happen more frequently at a certain time than co-worker minutes?* Indeed, friend and co-worker minute hour-by-hour distributions vary and exhibit different shapes. Co-worker minutes are concentrated from hour 6 to hour 20. Friend minutes happen at every single hour of the day, but are more concentrated from hour 11 to hour 0, towards the later half of the day. This can be explained by the work day, which usually ranges from early in the morning to the evening, hence the normally-shaped co-worker minute distribution. People that are with friends hang out throughout the day, but it's more likely that people are with friends near the end of the day when they are free from obligations like work and other tasks, so they have free time.

<iframe
  src="assets/bi_eda_1.html"
  width="100%"
  height="600"
  frameborder="0"
></iframe>