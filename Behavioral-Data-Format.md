# Formatting Behavioral Data

Behavioral data can be saved in any reasonable format, though human-readable formats like json and yaml are preferred.

However, each member of the lab is responsible for converting his or her behavioral data to the following json format for storage on AWS:

The final data file:

1. Should be a single json object (i.e., not one object per trial)
1. Should contain an object `meta` with fields
  1. `subject`: unique subject number
  1. `start_time`: wall (clock) start time for experiment 
    - This time should be parseable as a time format (e.g., "9:35:01:898848" for 9:35 a.m.)
    - (**TODO**: other restrictions on wall time)
  1. `stop_time`: wall (clock) stop time for experiment 
  1. `experiment`: name of experiment
  1. `day`: day within experiment (for multi-day experiments)
    - = 0 for single-day experiments or day of surgery
    - = days post surgery for surgical cases
  1. Other suggested `meta` fields:
    - PsychoPy start and stop times from global clock
    - time dilation factor if task is slowed/sped up
    - task version number
1. Should contain an object `data` containing all other experimental data
  - It is strongly suggested that this be a list of objects, one per trial