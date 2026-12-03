# Your Phone Knows Who You're With

Your phone tracks all kinds of data through the tiny sensors it has, and it may know more than you think. This project aims to see if we can accurately model whether a person is with their friends or with co-workers from phone sensor data alone.

---

## Introduction

Inspired by the [ExtraSensory](https://extrasensory.ucsd.edu/) dataset collected by researchers at UCSD in 2015-2016, I wanted to explore how the devices we use and carry around with us every day can be used and modeled to generate (or more accurately, predict) some really interesting insights about us, the people who use these devices! You may not know it, but our phones and watches have a bunch of teeny-tiny sensors that constantly track information like our location, audio, temperature, light, the speed at which we're going at, which direction we're headed, and a bunch more. These devices also track device-specific information, like battery, wifi availability, app statuses, whether a user is on the phone, etc., and this may not be as exciting as the other sensor data listed above but is nonetheless still really important information! 

Now, I was really curious as to **if our phones could know, or somehow predict, whether we were with other people**, which is what this project focuses on, although with a bit of nuance. And why is this interesting to me (or possibly you as well)? If your phone can detect whether you're with others, it can learn social context and adapt to your current social environment. For example, if you're at your friend's party, you probably don't want to be disturbed by your phone's notifications, and a phone can learn that and adapt to give less notifications and only the most important ones. There's practical implications beyond just for the "fun of it", but mostly this project is motivated by the simple question of a phone being able to predict a person's social setting. Now onto the project!

This project's analysis, modeling, and findings are based completely on the `ExtraSensory` dataset that at a macroscopic level, contains data about a user's self-reported context (i.e. labels) and their matching phone and smartwatch sensor data measurements. The dataset contains the data of 60 unique users, each in separate CSV files. 

In total, after combining the data of all 60 users, there are 377,346 rows of data, each representing a minute of collected data for a given user, and there are 279 columns of data, where 51 of the columns are user self-reported labels about what they were doing in the moment (i.e. questions asked by the researcher), 225 of the columns being sensor data collected by phones and watches, and the remaining columns being `timestamp`, `label_source`, and `uuid`, a column which I created when merging the CSVs to keep track of which row observation belonged to which user. There's a lot at hand here, but I will unpack everything one by one. 

The researchers behind this dataset have already done some data preprocessing, so categorical columns are already one-hot encoded and denoted by columns of 1s ("yes") and 0s ("no"). 

Of the 225 columns representing sensor data, there are 11 sensor groups, as listed in the table below.

| Sensor group | # of columns | What it measures |
|---|---|---|
| `raw_acc` | 26 | Phone accelerometer: how the phone is moving and shaking |
| `proc_gyro` | 26 | Phone gyroscope: how the phone is rotating |
| `raw_magnet` | 31 | Phone magnetometer: the magnetic field around the phone |
| `watch_acceleration` | 46 | Smartwatch accelerometer: how the wrist is moving |
| `watch_heading` | 9 | Smartwatch compass: which direction the wrist is facing |
| `location` | 11 | Location features computed by the researchers afterward (speed, area moved, accuracy) |
| `location_quick_features` | 6 | Simple location features computed on the phone itself |
| `audio_naive` | 26 | Microphone summaries: the average and spread of 13 MFCCs |
| `audio_properties` | 2 | Overall audio loudness information |
| `discrete` | 34 | Phone states as 0/1 columns (wifi, battery, ringer mode, app state, on a call) |
| `lf_measurements` | 8 | Low-frequency readings like light, pressure, temperature, humidity, and battery level |

In the dataset, the name of each sensor data column starts with the group it belongs to, with `location:best_horizontal_accuracy` being an example.

For the sake of not boring you as the reader, here is a glimpse of some relevant columns, which are also used later in the modeling portion of this project. There's just too many columns for me to realistically show all of them, so these are some of the more important and useful ones.

| Column | Description |
|---|---|
| `uuid` | Which user the minute belongs to (unique ID per user). |
| `timestamp` | When the minute was recorded, in Unix seconds. Converted to Pacific time to get the hour of day and day of the week. |
| `label:WITH_FRIENDS` | 1 if the user reported being with friends that minute. |
| `label:WITH_CO-WORKERS` | 1 if the user reported being with co-workers that minute.  |
| `audio_naive:mfcc0:mean` … `audio_naive:mfcc12:std` (26 columns) | The average and spread of 13 MFCCs, numbers that summarize what the phone's microphone heard, such as loudness and pitch. |
| `audio_properties:max_abs_value` | The loudest point in the audio recording (log scale). |
| `location:num_valid_updates` | How many location updates the phone received during the recording. |
| `location:best_horizontal_accuracy` | How precise the phone's best location reading was, in meters (smaller = more precise). |
| `location:log_diameter` | Log of the size of the area the user moved around in during the recording. |
| `discrete:wifi_status:is_reachable_via_wifi` | 1 if the phone was connected to wifi. |
| `discrete:battery_state:is_charging` | 1 if the phone was charging. |
| `discrete:battery_state:is_full` | 1 if the battery was fully charged. |
| `discrete:ringer_mode:is_normal` | 1 if the ringer was on. |
| `discrete:ringer_mode:is_silent_no_vibrate` | 1 if the phone was silenced with vibration off. |
| `discrete:ringer_mode:is_silent_with_vibrate` | 1 if the phone was silenced with vibration on. |
| `discrete:app_state:is_active` | 1 if the ExtraSensory app was open on screen. |
| `discrete:on_the_phone:is_True` | 1 if the user was on a phone call. |

Because I'm interested in whether we can use device data to tell if someone is with others, the columns `label:WITH_FRIENDS` and `label:WITH_CO-WORKERS` are exactly what I need and what suits my project. Specifically, with these two labels in mind, this project asks: **using only phone sensor data, can we predict whether someone is with friends or with co-workers in a given minute?**

However, before we can truly answer this, we got some data cleaning and exploring to do.

## Data Cleaning and Exploratory Data Analysis



<iframe
  src="assets/fig1_test.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>