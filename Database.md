## version 1
```sql
CREATE TABLE exercises (id INTEGER PRIMARY KEY, exercise_name TEXT, exercise_video TEXT);
CREATE TABLE workout_templates (id INTEGER PRIMARY KEY, workout_name TEXT);
CREATE TABLE workout_template_exercises (id INTEGER PRIMARY KEY, exercise_id INTEGER, workout_template_id INTEGER, rep_set TEXT, exercise_index INTEGER);
CREATE TABLE workout_session (id INTEGER PRIMARY KEY, workout_template_id INTEGER, start_time TEXT, duration INTEGER);
CREATE TABLE workout_session_exercises (id INTEGER PRIMARY KEY, workout_session_id INTEGER, exercise_id INTEGER, rep_set TEXT, exercise_index INTEGER);
```
![database_v1](https://github.com/my-gym-buddy/my-gym-buddy-flutter/assets/64829298/7eedb5fa-60ad-4eb5-998e-44e668d57eaf)


## version 2

### migrating from v1 to v2

