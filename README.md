# Your Phone Knows Who You're With

**By Jiaqi Jin**
*Last updated 12/04/2026*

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

After cleaning, I was left with 29,207 minutes (I will refer to rows "minutes" now, since that is more accurate to what a row represents) and 85 columns, where 4 columns were created by me (`with_who`, `time`, `hour`, `minute`) and the rest of the columns being sensor data (excluding `uuid` and `label_source`, which are also included in the cleaned dataset). Below are what the first five rows of the cleaned dataset looks like. You may want to scroll across the different columns to see what's in the cleaned dataset; beware there are a lot of columns!

<div style="overflow-x: auto;" markdown="1">

| uuid                                 | with_who   | time                      |   hour |   minute |   location:num_valid_updates |   location:log_latitude_range |   location:log_longitude_range |   location:min_altitude |   location:max_altitude |   location:min_speed |   location:max_speed |   location:best_horizontal_accuracy |   location:best_vertical_accuracy |   location:diameter |   location:log_diameter |   location_quick_features:std_lat |   location_quick_features:std_long |   location_quick_features:lat_change |   location_quick_features:long_change |   location_quick_features:mean_abs_lat_deriv |   location_quick_features:mean_abs_long_deriv |   audio_naive:mfcc0:mean |   audio_naive:mfcc1:mean |   audio_naive:mfcc2:mean |   audio_naive:mfcc3:mean |   audio_naive:mfcc4:mean |   audio_naive:mfcc5:mean |   audio_naive:mfcc6:mean |   audio_naive:mfcc7:mean |   audio_naive:mfcc8:mean |   audio_naive:mfcc9:mean |   audio_naive:mfcc10:mean |   audio_naive:mfcc11:mean |   audio_naive:mfcc12:mean |   audio_naive:mfcc0:std |   audio_naive:mfcc1:std |   audio_naive:mfcc2:std |   audio_naive:mfcc3:std |   audio_naive:mfcc4:std |   audio_naive:mfcc5:std |   audio_naive:mfcc6:std |   audio_naive:mfcc7:std |   audio_naive:mfcc8:std |   audio_naive:mfcc9:std |   audio_naive:mfcc10:std |   audio_naive:mfcc11:std |   audio_naive:mfcc12:std |   audio_properties:max_abs_value |   audio_properties:normalization_multiplier |   discrete:app_state:is_active |   discrete:app_state:is_inactive |   discrete:app_state:is_background |   discrete:app_state:missing |   discrete:battery_plugged:is_ac |   discrete:battery_plugged:is_usb |   discrete:battery_plugged:is_wireless |   discrete:battery_plugged:missing |   discrete:battery_state:is_unknown |   discrete:battery_state:is_unplugged |   discrete:battery_state:is_not_charging |   discrete:battery_state:is_discharging |   discrete:battery_state:is_charging |   discrete:battery_state:is_full |   discrete:battery_state:missing |   discrete:on_the_phone:is_False |   discrete:on_the_phone:is_True |   discrete:on_the_phone:missing |   discrete:ringer_mode:is_normal |   discrete:ringer_mode:is_silent_no_vibrate |   discrete:ringer_mode:is_silent_with_vibrate |   discrete:ringer_mode:missing |   discrete:wifi_status:is_not_reachable |   discrete:wifi_status:is_reachable_via_wifi |   discrete:wifi_status:is_reachable_via_wwan |   discrete:wifi_status:missing |   discrete:time_of_day:between0and6 |   discrete:time_of_day:between3and9 |   discrete:time_of_day:between6and12 |   discrete:time_of_day:between9and15 |   discrete:time_of_day:between12and18 |   discrete:time_of_day:between15and21 |   discrete:time_of_day:between18and24 |   discrete:time_of_day:between21and3 |   label_source |
|:-------------------------------------|:-----------|:--------------------------|-------:|---------:|-----------------------------:|------------------------------:|-------------------------------:|------------------------:|------------------------:|---------------------:|---------------------:|------------------------------------:|----------------------------------:|--------------------:|------------------------:|----------------------------------:|-----------------------------------:|-------------------------------------:|--------------------------------------:|---------------------------------------------:|----------------------------------------------:|-------------------------:|-------------------------:|-------------------------:|-------------------------:|-------------------------:|-------------------------:|-------------------------:|-------------------------:|-------------------------:|-------------------------:|--------------------------:|--------------------------:|--------------------------:|------------------------:|------------------------:|------------------------:|------------------------:|------------------------:|------------------------:|------------------------:|------------------------:|------------------------:|------------------------:|-------------------------:|-------------------------:|-------------------------:|---------------------------------:|--------------------------------------------:|-------------------------------:|---------------------------------:|-----------------------------------:|-----------------------------:|---------------------------------:|----------------------------------:|---------------------------------------:|-----------------------------------:|------------------------------------:|--------------------------------------:|-----------------------------------------:|----------------------------------------:|-------------------------------------:|---------------------------------:|---------------------------------:|---------------------------------:|--------------------------------:|--------------------------------:|---------------------------------:|--------------------------------------------:|----------------------------------------------:|-------------------------------:|----------------------------------------:|---------------------------------------------:|---------------------------------------------:|-------------------------------:|------------------------------------:|------------------------------------:|-------------------------------------:|-------------------------------------:|--------------------------------------:|--------------------------------------:|--------------------------------------:|-------------------------------------:|---------------:|
| 00EABED2-271D-49D8-B599-1D4A09240601 | co-workers | 2015-10-05 14:06:01-07:00 |     14 |        6 |                            4 |                      0.064895 |                       0.070473 |                 108.23  |                 108.24  |                  nan |                  nan |                                  65 |                                10 |           10.103    |                2.31283  |                           2.9e-05 |                            3.2e-05 |                             -6.7e-05 |                              -7.3e-05 |                                     0.000111 |                                       0.00012 |                 -4.21966 |                -0.012806 |                -1.29829  |                 0.094373 |                 -1.22098 |                -0.8513   |                 -1.65652 |                -0.898563 |                -0.503573 |                -0.518072 |                 -0.907876 |                 -0.681724 |                 -0.683515 |                 2.27635 |                 1.27197 |                 1.17748 |                0.670053 |                0.3892   |                0.535904 |                0.468701 |                0.358315 |                0.401412 |                0.408432 |                 0.277176 |                 0.416881 |                 0.263832 |                        -2.60541  |                                    2.60555  |                              0 |                                1 |                                  0 |                            0 |                                0 |                                 0 |                                      0 |                                  1 |                                   0 |                                     0 |                                        0 |                                       0 |                                    1 |                                0 |                                0 |                                1 |                               0 |                               0 |                                0 |                                           0 |                                             0 |                              1 |                                       0 |                                            1 |                                            0 |                              0 |                                   0 |                                   0 |                                    0 |                                    1 |                                     1 |                                     0 |                                     0 |                                    0 |              2 |
| 00EABED2-271D-49D8-B599-1D4A09240601 | co-workers | 2015-10-05 14:07:01-07:00 |     14 |        7 |                            7 |                      0.072793 |                       0.061653 |                 108.219 |                 108.237 |                  nan |                  nan |                                  65 |                                10 |            9.61198  |                2.26301  |                           3e-05   |                            2.5e-05 |                             -2.1e-05 |                               1.3e-05 |                                     4.4e-05  |                                       3.3e-05 |                 -7.50561 |                 1.29437  |                -0.74555  |                -0.052791 |                 -1.22045 |                -0.822848 |                 -1.55954 |                -0.835154 |                -0.665443 |                -0.580521 |                 -0.865482 |                 -0.70395  |                 -0.718397 |                 2.2313  |                 1.23203 |                 1.09895 |                0.669467 |                0.499003 |                0.584068 |                0.5259   |                0.435339 |                0.459064 |                0.391962 |                 0.341445 |                 0.362252 |                 0.298252 |                        -2.53653  |                                    2.53666  |                              1 |                                0 |                                  0 |                            0 |                                0 |                                 0 |                                      0 |                                  1 |                                   0 |                                     0 |                                        0 |                                       0 |                                    1 |                                0 |                                0 |                                1 |                               0 |                               0 |                                0 |                                           0 |                                             0 |                              1 |                                       0 |                                            1 |                                            0 |                              0 |                                   0 |                                   0 |                                    0 |                                    1 |                                     1 |                                     0 |                                     0 |                                    0 |              2 |
| 00EABED2-271D-49D8-B599-1D4A09240601 | co-workers | 2015-10-05 14:08:01-07:00 |     14 |        8 |                            8 |                      0.004599 |                       0.004253 |                 108.277 |                 108.347 |                  nan |                  nan |                                  65 |                                10 |            0.568155 |               -0.56536  |                           2e-06   |                            2e-06   |                             -5e-06   |                               3e-06   |                                   nan        |                                     nan       |                 -7.96677 |                 1.30908  |                -0.770455 |                 0.080046 |                 -1.23849 |                -0.922404 |                 -1.69581 |                -0.864904 |                -0.670674 |                -0.580025 |                 -0.710762 |                 -0.694606 |                 -0.720886 |                 2.53765 |                 1.18697 |                 1.25134 |                0.803958 |                0.546688 |                0.562475 |                0.559488 |                0.445827 |                0.472388 |                0.462703 |                 0.359176 |                 0.430171 |                 0.330055 |                        -2.41918  |                                    2.4193   |                              1 |                                0 |                                  0 |                            0 |                                0 |                                 0 |                                      0 |                                  1 |                                   0 |                                     0 |                                        0 |                                       0 |                                    1 |                                0 |                                0 |                                1 |                               0 |                               0 |                                0 |                                           0 |                                             0 |                              1 |                                       0 |                                            1 |                                            0 |                              0 |                                   0 |                                   0 |                                    0 |                                    1 |                                     1 |                                     0 |                                     0 |                                    0 |              2 |
| 00EABED2-271D-49D8-B599-1D4A09240601 | co-workers | 2015-10-05 14:09:01-07:00 |     14 |        9 |                            8 |                      0.017508 |                       0.010553 |                 108.393 |                 108.451 |                  nan |                  nan |                                  65 |                                10 |            2.09744  |                0.740716 |                           6e-06   |                            3e-06   |                              7e-06   |                               4e-06   |                                   nan        |                                     nan       |                 -5.36793 |                 0.182373 |                -0.891874 |                 0.112003 |                 -1.43774 |                -0.770266 |                 -1.64655 |                -0.922945 |                -0.614741 |                -0.531608 |                 -0.83668  |                 -0.704615 |                 -0.71991  |                 2.17968 |                 1.4107  |                 1.11192 |                0.821571 |                0.519879 |                0.572094 |                0.591143 |                0.467151 |                0.453082 |                0.459266 |                 0.325971 |                 0.379887 |                 0.389737 |                        -2.48648  |                                    2.4866   |                              1 |                                0 |                                  0 |                            0 |                                0 |                                 0 |                                      0 |                                  1 |                                   0 |                                     0 |                                        0 |                                       0 |                                    1 |                                0 |                                0 |                                1 |                               0 |                               0 |                                0 |                                           0 |                                             0 |                              1 |                                       0 |                                            1 |                                            0 |                              0 |                                   0 |                                   0 |                                    0 |                                    1 |                                     1 |                                     0 |                                     0 |                                    0 |              2 |
| 00EABED2-271D-49D8-B599-1D4A09240601 | co-workers | 2015-10-05 14:10:31-07:00 |     14 |       10 |                            8 |                      0.033513 |                       0.037707 |                 108.026 |                 108.355 |                  nan |                  nan |                                  65 |                                10 |            5.01531  |                1.6125   |                           1.1e-05 |                            1.1e-05 |                              2e-06   |                              -8e-06   |                                   nan        |                                     nan       |                -13.4158  |                 0.908387 |                -1.44226  |                -0.294636 |                 -1.76081 |                -1.10419  |                 -1.52396 |                -1.00576  |                -0.577766 |                -0.579184 |                 -0.746564 |                 -0.592549 |                 -0.50665  |                 3.26798 |                 2.14723 |                 1.2517  |                0.902605 |                0.777665 |                0.678277 |                0.652441 |                0.492996 |                0.455644 |                0.466388 |                 0.368922 |                 0.393817 |                 0.331128 |                        -0.546656 |                                    0.546679 |                              0 |                                1 |                                  0 |                            0 |                                0 |                                 0 |                                      0 |                                  1 |                                   0 |                                     1 |                                        0 |                                       0 |                                    0 |                                0 |                                0 |                                1 |                               0 |                               0 |                                0 |                                           0 |                                             0 |                              1 |                                       0 |                                            1 |                                            0 |                              0 |                                   0 |                                   0 |                                    0 |                                    1 |                                     1 |                                     0 |                                     0 |                                    0 |              2 |

</div>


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

It seems like location features (`location` and `location_quick_features`) have the most missingness out of all the sensor groups. I will perform an assessment of missingness in the next section with relevant analysis, but in terms of this project, we won't be using many location features except for a few. Also note that **I will take care of imputing missing values for columns I use as features in the modeling section**, which is a bit further down the scrollbar. 

Now, let's do some data exploring. I did both univariate EDA and bivariate EDA, and I included an interesting aggregate when analyzing the data.

#### Univariate EDA #1: Class (Im)balance?

I wanted to see the distribution of minutes whose `with_who` column was "friends" compared to "co-workers". I'll refer to such minutes as "friends minutes" and "co-worker minutes" from now on. The purpose of this was to see if there was a major class imbalance that would affect my project's analysis and modeling impact. Below each EDA/aggregate is a graph, and here we see that there seems to be a class imbalance in terms of minutes, favored towards the number of friends minutes. 82% of minutes are friends, the 18% are co-workers. We will have to take this into account from now on and modeling appropriately to this new fact.

<iframe
  src="assets/uni_eda_1.html"
  width="100%"
  height="470"
  frameborder="0"
></iframe>

#### Univariate EDA #2: Audio Peak Levels

Let's take a look at the max/peak audio values for users on a histogram to see if we can notice any interesting trends in the distribution. Observe that we have two distributions on the graph, and they follow a similiar shape. This does not mean the negative audio peaks are invalid data! Different phones store audio differently, so that may explain why there are a lot of negative minutes, but it looks both distributions have a similar shape. Note that the ExtraSensory dataset contains data from iPhone and Android users, so that may explain why we see two similiar but offsetted distributions, but we cannot be definitive in making this statement, so I'll consider them as two groups: "low-range" and "high-range". We will have to account for this by standarizing the values when preprocessing (done later during the modeling stages).


<iframe
  src="assets/uni_eda_2.html"
  width="100%"
  height="470"
  frameborder="0"
></iframe>

Alright, cool. Onto Bivariate EDAs!

#### Bivariate EDA #1: Friend vs. Co-worker minutes over the course of a day (by the hour)

In doing this bivariate EDA comparing the hour-by-hour distribution of minutes for friends and co-workers friends, I wanted to answer the question: *do friend minutes happen more frequently at a certain time than co-worker minutes?* Indeed, friend and co-worker minute hour-by-hour distributions vary and exhibit different shapes. Co-worker minutes are concentrated from hour 6 to hour 20. Friend minutes happen at every single hour of the day, but are more concentrated from hour 11 to hour 0, towards the later half of the day. This can be explained by the work day, which usually ranges from early in the morning to the evening, hence the normally-shaped co-worker minute distribution. People that are with friends hang out throughout the day, but it's more likely that people are with friends near the end of the day when they are free from obligations like work and other tasks, so they have free time.

<iframe
  src="assets/bi_eda_1.html"
  width="100%"
  height="470"
  frameborder="0"
></iframe>


#### Bivariate EDA #2: Audio loudness with Friends vs. Co-workers

What do the audio levels look like when people are with friends or with co-workers? Below are two paired box plots of audio peak levels for friends vs. co-worker minutes. There are two plots because in the second univariate EDA, we saw in the distribution of audio peak levels that there were two similarly shaped distributions, one on the positive side and one on the negative side. In noticing this, I created a separate paired box plot for each of the two audio peak level distributions, but we see that both are in similiar in terms of the summary statistics relative to the numerical audio levels (e.g. mean, max, min), but the negative audio level paired box had quartiles which had a slightly bigger range. As to the actual question that I was attempting to answer in doing this bivariate EDA, there seems to be slight differences in summary statistics of the peak audio level between co-workers and friends, but not drastic ones. This however, can still be used as a feature in the modeling phase of this project.

<iframe
  src="assets/bi_eda_2_pt1.html"
  width="100%"
  height="470"
  frameborder="0"
></iframe>

<iframe
  src="assets/bi_eda_2_pt2.html"
  width="100%"
  height="470"
  frameborder="0"
></iframe>

#### Other Interesting Aggregates

I wanted to see if phone states differed amongst minutes where users where with friends or with co-workers. Below is an aggregate table comparing the proportion of friends and co-worker minutes with true phone features (denoted by 1s in the dataset) like whether a phone is reachable via wifi, a phone's battery charging status, whether the ExtraSensory app was open (`app_state:is_active`), if the phone was set to silent with vibration on, and whether the user was on a phone call with others. We see that there are noticeable differences in most of the columns, except for `on_the_phone:is_True`, and specifically there is a higher proportion of minutes in all of the discrete states (except the last) for individuals that are with co-workers than friends; as a result of these noticed differences, many of these sensor columns can be turned into features when it's time to model. 

| Phone state | Co-workers | Friends |
|---|---:|---:|
| `discrete:wifi_status:is_reachable_via_wifi` | 0.847 | 0.615 |
| `discrete:wifi_status:is_reachable_via_wwan` | 0.000 | 0.000 |
| `discrete:battery_state:is_charging` | 0.262 | 0.136 |
| `discrete:app_state:is_active` | 0.057 | 0.016 |
| `discrete:ringer_mode:is_silent_with_vibrate` | 0.188 | 0.130 |
| `discrete:on_the_phone:is_True` | 0.003 | 0.004 |

*Note: Since the `discrete:wifi_status:is_reachable_via_wwan` is 0 for both co-workers and friends, I dropped this column from our dataset as it does not provide any meaningful information.*

---

## Assessment of Missingness

In considering the missingness of the dataset, I wanted to consider two things: whether any columns are not missing at random (NMAR), and whether the missingness of some columns depended on other columns, which in other words are columns that are missing at random (MAR).

#### NMAR: `location:min_speed` and `location:max_speed`

In considering columns whose data are NMAR, I found two: `location:min_speed` and `location:max_speed`. Both columns have 69% missingness.

When a user isn't moving, like when they're sitting or stationary, a phone likely does not report a min/max speed because there is no meaningful speed to record (i.e. speed would be close to zero), thus the missingness is determined by the value itself, which is why these two columns are likely **NMAR**. The missingness of these two columns is part of the data generating process in this dataset, thus I believe `location:min_speed` and `location:max_speed` are likely NMAR because missingness depends on the value itself. 

To explain the missingness concretly, which would make these two columns MAR, I would want to collect additional information how many steps the user took in that minute (0 would explain why the data is missing) and specific GPS information like whether the GPS was on and the quality of the signal, since that's how phones compute speeds. Knowing this information would greatly explain the missingness in `location:min_speed` and `location:max_speed` and thereby make these two columns likely MAR dependent instead of NMAR.

#### Missingness Dependency (MAR)

Some columns may be missing at random (MAR), dependent on some other column, or multiple columns. A natural one to look at in the dataset would be audio and whether its missingness is dependent on phone data or specific sensor data. The column we'll be exploring is `audio_naive:mfcc0:mean`, which is the average 'energy'/loudness of an audio clip (avg loudness of a user's recorded 20 seconds for our project). Without any testing, we can already begin to (somewhat) infer that this column may be MAR dependent on feature columns like phone states, i.e. whether someone's on the phone with another person! But we won't know if `audio_naive:mfcc0:mean` is MAR until we run a couple permutation tests!

Let's run a permutation test to see if the missingness of `audio_naive:mfcc0:mean` is likely MAR dependent on `discrete:on_the_phone:is_True` (whether a user was on a phone call or not). Using total variation distance (TVD) as our test statistic because we have two categorical variables (missingness and `on_the_phone`). Below is the setup and results.

- **Null hypothesis:** The distribution of `on_the_phone` is the same whether or not `audio_naive:mfcc0:mean` is missing
- **Alternative hypothesis:** The distribution of `on_the_phone` is different when `audio_naive:mfcc0:mean` is missing vs. not missing
- **Test Statistic:**: TVD between missingness and `on_the_phone`
- **Significance Level:**: 0.05

To simulate the null, we shuffle the missingness column 2,000 times, and compute the TVD each time. We then compare our observed TVD to these shuffled TVDs, at the 0.05 significance level.

The observed TVD was **0.055**, and none of the 2,000 shuffled TVDs were that large (p=0.000), so we **reject the null hypothesis**. The missingness of `audio_naive:mfcc0:mean` does depend on `on_the_phone`. Thinking about it in the larger picture, a phone likely can't record audio for the app while the microphone is in use for the call, and this permutation supports that `audio_naive:mfcc0:mean` is likely MAR dependent on `discrete:on_the_phone:is_True`.

Below is a plot describing the results of the permutation test, with the observed TVD.

<iframe
  src="assets/mar_permutation_test.html"
  width="100%"
  height="470"
  frameborder="0"
></iframe>

#### Same column, but missingness non-dependent

I wanted to find a column which the missingness of `audio_naive:mfcc0:mean` did not depend on. I chose `app_state:is_active` (whether the ExtraSensory app was open on the phone) as the other column to run a permutation test against. Below is the setup and findings.

- **Null hypothesis:** The distribution of `app_state:is_active` is the same whether or not `audio_naive:mfcc0:mean` is missing
- **Alternative hypothesis:** The distribution of `app_state:is_active` is different when `audio_naive:mfcc0:mean` is missing vs. not missing
- **Test Statistic:** TVD between missingness and `app_state:is_active`
- **Significance Level:** 0.05

The observed TVD was **0.009**, with a p-value of **0.117**, so we **fail to reject the null hypothesis**. Said similarly, we don't have any evidence that the missingness of `audio_naive:mfcc0:mean` depends on whether the app was open (`app_state:is_active`). Having an app open, the ExtraSensory app in the context, should not affect if audio gets recorded or not, and this permutation test supports that the missingness of `audio_naive:mfcc0:mean` is not dependent on `discrete:app_state:is_active`. Below is a graph of the permutation test with the observed TVD.

<iframe
  src="assets/not_mar_permutation_test.html"
  width="100%"
  height="470"
  frameborder="0"
></iframe>

Cool! Now we've identified some columns which are likely NMAR and some which are likely MAR (or not). One last thing to do, which is to perform a hypothesis test that let's us explore and frame our project purpose just a bit more.

---

## Hypothesis Testing

Inspired by the first bivariate analysis we did where we looked at the hour-by-hour distribution of friends and co-worker minutes throughout the day, I wanted to see if this was a fluke or if they truly happened at different times of the day. Here's the setup of the hypothesis test, which more precisely is a permutation test since we do not know the underlying population distribution. To be as precise as possible, I'll be calling this "hypothesis test" as a permutation test from now on.

### Question: Do friend minutes and co-worker minutes happen at different times of the day?
- **Null Hypothesis**: Friend minutes and co-worker minutes have the same distribution of hour of day; any observed difference is due to chance.
- **Alternative Hypothesis**: Friend minutes and co-worker minutes have different distributions of hour of day.
- **Test Statistic**: TVD between friend and co-worker hour of day distributions ; hour of day will be treated as a categorical variable 
- **Significance Level**: 0.05

We performed 10,000 simulations under the null distribution in this permutation test. Here's a visual of the permutation test.

<iframe
  src="assets/hypothesis_test.html"
  width="100%"
  height="470"
  frameborder="0"
></iframe>

#### Conclusion of the Hypothesis (Permutation) Test

At the 0.05 significance level, **we reject the null hypothesis that friend and co-worker minutes follow the same hour-of-day distributions**. Our hypothesis testing resulted in our observed TVD (~0.458) being statistically significant with a p-value of 0.000; under the null distribution, none of the shuffled TVDs came close, with the largest being ~0.05.

The data is consistent with friend and co-worker minutes following different hour-of-day distributions. Plotting friend and co-worker minute distributions (we did this in the EDA process, I also included it above), we see that co-worker minutes are concentrated from hour 6 to 20, while friend minutes are distributed throughout the day and cover all possible hours. Put another way, co-worker minutes are clustered during the working day, but friend minutes peak in the evening.

One note of caution: to do our hypothesis test, we assumed that minutes were independent and shuffled them in a permutation test under this assumption, but in reality, minutes are not necessarily independent; a user being with friends/co-workers for one minute is correlated (strongly predicts) and has an effect with whether they are still with that group the following minute. Additionally, people are usually with a group for 'blocks' at a time, not for one minute in, one minute out, and the third minute back in. Shuffling minutes breaks these 'blocks', making shuffled TVDs smaller than what they would be. However, even with this, our observed TVD is roughly ten times larger than any shuffled TVD, so the difference is very unlikely to be due to chance (which explains why our p-value is 0.000).

*Another note: 25 of the 38 users have only friends or co-worker minutes, and not both.  This will be important in our analyis later on (especially when we get to modeling, which is a few sections below). Because of this, part of the difference in hour-of-day distributions amongst friend vs. co-worker minutes may be between users and not between social contexts.*

---

## Framing the Prediction Problem

#### Now, the exciting stuff: articulating this project's goal. Hopefully you already had a good sense of what all of this was leading up to.

##### **From phone sensor data alone, can we predict whether someone is with friends or with co-workers in a given minute?**

**What**: This is a binary classification problem that predicts `with_who` (either "friends" or "co-workers"), given that the person is with one of the two options. 

**Why**: I chose `with_who` as the response variable because there are potential implications which may allow a phone to adapt given that they know who the user is with (friends or co-workers). If a person is with co-workers, a phone may see this and give the user less notifications and only the important ones. This is also a reasonable response variable because my EDA and hypothesis test showed how the two groups differed by time of day (e.g. `hour`) and phone states (e.g. wifi), which indicates that sensor data are valid features to be used for modeling. Additionally, there is enough data with 29,207 observations, of which 23,860 are "friends" minutes and the remaining 5,347 are "co-worker" minutes. There is an noticeable class imbalance, but since the observations are in the thousands there is enough data for both classes to work with.

**Metric**: F1. 
- Why? Let's consider the other metrics of accuracy, precision, and recall. 
- Accuracy can hide whether a model is truly making a correct prediction or whether it's guessing. There is potential for guessing to result in a high accuracy score, which means our model is bad but our evaluation metric says otherwise. Since majority (~82%) of the minutes are "friends" minutes, our model would get a pretty high accuracy if it simply guessed "friends" for every minute. Thus, accuracy is not a good metric for model evaluation.
- Precision measures out of how many predictions the model marked as "positive", how many of them were true positives? That is, out of how many minutes the model predicted as "co-workers" (we'll use this as our positive here, since it's the smaller class), how many of them were actually co-workers (true positive).
- Recall is similar to precision; out of how many minutes were actually co-workers (true positive and false negative), what fraction of them did the model correctly predict as co-worker (true positive)?
    - using just precision or recall is not a good measure of a model's performance. Precision would fail to account for false negatives (minutes that it misses) and recall does not consider false alarms. 
- F1 combines and balances both precision and recall in one metric, making up for the blind spot of each one. F1 is only high when both precision and recall are high, and also accounts for missed minutes and false alarms, which would drag down precision and/or recall and thus lower the F1 score as well. Therefore it is the best and most well-rounded metric out of the four metrics for this project as both kinds of wrong predictions/mistakes matter equally to us: missing a co-worker minute (false negative) and falsely labeling a friend minute as a co-worker minute (false positive). 

**Information known at the time of prediction**: Since we only use phone sensor data as features, our model would only need what a phone knows in a given minute, such as time, phone states (e.g. wifi, charging), and audio captured by the phone.No other information is needed to be known at the time of prediction; no labels, because they are self-reported by the user about what they're doing and a phone would not know that, hence why our model aims to predict the label `with_who`.

---

## Baseline Model

Before I even explain my baseline model and its performance, I want to point out how I split my dataset and the rationale behind it. Recall that in the hypothesis test conclusion, I noted that 25 of the 38 users have only friends or co-worker minutes, and not both. If I blindly split the dataset by minutes (rows), it would be problematic because that would encourage a model to learn to recognize individual users and their respective phones (the model could only generalize to minutes for people that it'd already seen in the training dataset). This is not what we want! 

We want the model to learn patterns from the sensor data within a given minute, or in other words, to learn what a social context looks like  (not what a user looks like!) and carry that over to new unseen data to ultimately make a good prediction. Hence, I split my dataset by unique users into respective training and test sets, and NOT rows! 

*NOTE: also, another reason why is because minutes are not independent to each other; splitting by user would prevent correlated minutes from being split across the training and test sets (e.g. if we were to split by minutes on 45 minutes where user is with co-workers, minutes would go both to the train and test sets. The model would then see these highly correlated minutes during training, which would inflate test score (F1 score in our case).*

With this in mind, I chose a test set of size 0.25, i.e. there will ~10 unique users' worth of data in the test set, and ~28 unique users' worth of data in the training set. I made sure too that the number of minutes in each split was roughly proportional to the split ratio; the training set has 23,425 minutes and the test set has 5,782 minutes (~80/20 split in terms of minutes).

Now that how I split my training and test sets is clear, let's talk about the actual model and the procedures I took.

Since this is a binary classification problem, I chose to train a **balanced decision tree classifier with max depth of 5** with the following 7 features:
- `hour`
- `discrete:wifi_status:is_reachable_via_wifi`
- `discrete:battery_state:is_charging`
- `discrete:ringer_mode:is_normal`
- `discrete:ringer_mode:is_silent_no_vibrate`
- `discrete:ringer_mode:is_silent_with_vibrate`
- `discrete:app_state:is_active`

*NOTE: since columns already come as features (i.e. categorical phone states already one-hot encoded as 1/0 columns), thanks to the researchers behind the ExtraSensory dataset, we don't need to transform any categorical variables. Each feature is already one-hot encoded if it's categorical, as denoted by 1s and 0s*

*NOTE2: I briefly mentioned this in the data cleaning section, but imputation was not needed for this baseline model because all of these columns do not have any missing data. I will impute in the next section, when I create a better model, but this is just a starting point*

Of the 7 features, one was quantitative discrete (`hour`), and the remaining six were categorical and (I will say this again) already one-hot encoded to be 1/0s in the original ExtraSensory dataset by the researchers. Thus, I had no need to do any encoding as that was already done for me, how neat!

#### Performance of my Baseline Model

On the test set of 10 users (5,782 minutes of data), my baseline tree performed as follows:

| Class | Precision | Recall | F1 |
|---|---:|---:|---:|
| co-workers (positive class) | 0.48 | 0.73 | **0.58** |
| friends | 0.90 | 0.76 | 0.82 |

Overall accuracy: 0.75

Recall that my evaluation metric is the **F1 score for co-workers**, which is **0.58**. For comparison, a model that always predicts "friends" would get an F1 of 0 for co-workers, since it will never predict a single co-worker minute. Thus, the baseline model is learning something from the data, though it does not seem like much right now.

The baseline model's **recall score of 0.73** is alright; in simple terms, it correctly predicts about three out of four co-worker minutes. The **precision score of 0.48** is not so great though; fewer than half of the minutes it labels as "co-workers" actually are. In other words, the model is quick to predict "co-workers" , but many of those predictions are actually friends minutes (that could "look" like a user is at work or a work-related setting although they're with friends). Additionally, my baseline model's **accuracy of 0.75** is exactly why I did not use it as my evaluation metric; it's actually lower than the accuracy of a model that always gusses "friends" on the test set, which would be about 0.765. 

So! The final verdict is that our baseline model is ... meh. But this is alright though since it's a baseline model after all without many features. Below, we're going to create an even better model. Let's go!

--- 

## Final Model

To make an model which improves upon my baseline model, which I will call the "final model", I first considered adding more features because my baseline only used 7. To do this, I took a careful look at each of the sensor groups and the specific columns of sensor data belonging to each group. 

Here's a table of what the new features I added and why.

| Sensor group | Features added | Why (my reasoning) |
|---|---|---|
| `audio_naive` | All 26 MFCC columns | They describe the *character* of the sound around the phone (e.g. an office and a restaurant should sound different) |
| `audio_properties` | `max_abs_value` | The loudest moment in the recording (same as above, audio peaks should be different when in a friends vs. co-workers setting) |
| `location` | `log_diameter`, `num_valid_updates`, `best_horizontal_accuracy` | `log_diameter` numerically captures how much the user moved around, which may differ between a day at work and time out with friends. The last two have to do with GPS quality, which can be weaker/stronger depending on whether a user is indoors or outdoors |
| `discrete` | `battery_state:is_full` | Whether the phone was fully charged, which could reflect being plugged in at a desk for a long time. |

*NOTE: I chose not to include the sensor group `location_quick_features` since it contains similar measurements to `location` but computed on the phone itself, while `location` was computed more carefully by the researchers. I also left out the remaining `location` columns because they either capture the features above or do not relate to differentiating between a friends vs. co-workers settings (e.g. altitude, vertical accuracy)*

I also engineered two new features + one existing feature.

1. `day_type`: this is a new column I created to specify whether a minute happened on a weekday or weekend, which gives potential insight to who users are with. Users are more likely to be with co-workers during weekdays and very rarely on weekends. And vice versa, users are more likely to be with friends on weekends than with weekdays.
2. `hour_sin` and `hour_cos`: by transforming `hour` into a cyclical clock, times are now related to each other, just like an arrow on a clock. Without this, 11PM (hour 23) and 12AM (hour 0) would be treated as 23 hours apart. Do note that this is not a big problem with decision trees and by extension, random forests, by nature of splitting feature ranges. Sin/cos makes it easier to group hour into the same range, however.
3. `Standarizing audio and location features by user`: why do we care to standarize? As we saw in some of the EDAs, the audio sensor data can have differently scaled distributions, and we strongly believe that it has to do with a user's phone type recording audio on a different scale, thus we would want to standarize on a user-to-user basis. If we standarized all minutes irrespective of user, it would completely ignore the bi-distributed audio features.

This brings the count to 40 total features, 31 of which I added, 3 of which I engineered, and 6 from the baseline (excluding `hour` as it transformed into `hour_sin` and `hour_cos`)

*NOTE: I imputed missing audio and location values with the median of each column since it is a common/typical value that is not skewed by outliers (as opposed to the mean). Audio columns only have about 3% missingness, whereas the location features I chose have ~19-22% missingness. I can impute this since missingness isn't high, and I am not attempting to measure the columns themselves but as data for the model (though imputed minutes carry less location information and would have to depend on audio/phone states). Additionally, dropping minutes with missing data would throw many minutes of useable data away plus remove these features which are arguably some really strong ones (as seen earlier).*

With these newly added and engineered features, I trained (on the same training set as my baseline model) a **random forest classifier** which I tuned using **GridSearchCV** with **5-Fold GroupKFold** (folds also split by user, just like the train and test split for the same reason) to have the hyperparameters of a `max depth` of 3, `miniminum samples per leaf` of 15, and 250 `estimators`. *I searched over `max_depth` [3, 5, 10, 15], `min_samples_leaf` [10, 15, 20], and `n_estimators` [100, 200, 250, 300].*

#### Performance of the Final Model

On the same test set, here's how my final model compares to the baseline model:

| Model | Precision (co-workers) | Recall (co-workers) | **F1 (co-workers)** | Accuracy |
|---|---:|---:|---:|---:|
| Baseline (decision tree, 7 features) | 0.48 | 0.73 | 0.58 | 0.75 |
| Final (random forest, 40 features) | 0.66 | 0.67 | **0.67** | 0.84 |

Our final model's F1 score for co-workers improved from **0.58 to 0.67** from the baseline model, which is a ~0.09 improvement!

The biggest improvement, however, was a precision increase for co-worker classification from 0.48 in the baseline to 0.66 in the final model, which means that it's correct about two thirds of the time instead of less than half of the time. Recall decreased slightly from 0.73 to 0.67, which means that our model is now a little more careful in predicting "co-workers" (it trades missed co-worker minutes, i.e. recall, for fewer false alarms, i.e. precision), but accuracy rose from 0.75 to 0.84, which beats the accuracy score from always guessing "friends", which the baseline model failed to beat. All of this explains the increase in the F1 score, as that is a combination of the precision and recall score, of which precision increased much more relative to the small decrease in recall.

Below is a confusion matrix for the curious reader.

<iframe
  src="assets/final_model_confusion_matrix.html"
  width="100%"
  height="470"
  frameborder="0"
></iframe>

One last thing for this project! Is my model "fair"? Let's see below.

---

## Fairness Analysis

Is my final model fair for different groups of people? 

Recall that earlier that we saw two different`audio_properties:max_abs_value` distributions that are offset from each other, which we think could be due to different phones recording audio on different scales? I'll call the left distribution with mostly negative values "lower-range" phones and the right distribution with mostly positive values "upper-range" phones. I.e. each user is labeled by where most of their audio peak levels fall.

Let's conduct a fairness test on my model to see whether it performs equally between users with "lower-range" phones and "upper-range" phones. To do this, we'll do a permutation test for model fairness, using model precision as the evaluation metric. Here's the setup:

- **Null Hypothesis**: My final model is fair. Its precision for users with "lower-range" phones and "upper-range" phones are roughly the same, and any differences are due to random chance.
- **Alternative Hypothesis**: My final model is unfair. Its precision for "upper-range" phones differs from its precision for "lower-range" phones.
- **Test Statistic**: absolute precision difference between "upper-range" and "lower-range" phone users.
- **Significance Level**: 0.05

5,000 simulations under the null were performed for this permutation test. Here's a graph below with those simulated precision gaps.

<iframe
  src="assets/fairness_test.html"
  width="100%"
  height="470"
  frameborder="0"
></iframe>

From the 5,000 shuffled precision gaps (largest being ~0.09) which were simulated under the null, none of them were as large as the observed precision gap of 0.227. The model's precision when predicting "co-workers" is 0.73 for "upper-range" phones and 0.50 for "lower-range" phones, so predictions for "upper-range" phone users are correct more often than for "lower range" phones. 

This resulted in a p-value of 0.000 and thus the observed precision gap is statistically significant, so we **reject the null hypothesis**.

However, there are some limitations to this permutation test and analysis. Namely, ~49% of "upper-range" phone minutes are co-workers compared to ~12% for "lower-range" phone minutes. Precision is usually higher when the positive class (co-workers) is more common, which may explain why the model is more precise for "upper-range" phone users partly because there is a larger share of co-worker minutes in that group compared to the "lower-range" phone group.

So, in conclusion, because my final model exhibits a statistically significant precision gap between the two phone types, it would serve "lower-range" phones worse with far more false alarms for co-workers (gets half of "co-worker" predictions wrong, compared to a quarter for "upper-range" phones). A better and fairer model would need more training data for each phone type (and have a fairness test conducted thereafter as well).

---

## Final remarks + reflection

The process of doing this project was ... messy and along the way there were lots of nuances that I had to consider (which was hopefully conveyed well to you) when working with the ExtraSensory dataset. I estimate I spent around ~14-16 hours on the project itself, plus an additional ~6-8 hours on the website that you see here. 

Perhaps I was a little too ambitious in my project's aim to detect whether someone is with friends or with co-workers, but I think this is a great starting point and can be a reference for any future work related to this subject matter. I'm happy with the analysis and modeling I did in this project, and I am definitely satisfied that I exercised some of the skills of a data scientist, from start to finish.

Anyways, these are just my thoughts before I part. Catch you next time.