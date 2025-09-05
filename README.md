# BIDM Project Dataset

This dataset contains synthetic but realistic records for a public system ML use case.

## Files
1. citizens.csv
   - citizen_id: unique citizen identifier
   - name: Indian full name (first + last)
   - age: 18–80 years
   - gender: Male/Female
   - region: North/South/East/West

2. requests_closed.csv (20,536 rows)
   - request_id: unique request identifier
   - citizen_id: foreign key to citizens.csv
   - scheme_type: Pension / Healthcare / Education / Housing
   - priority_level: Low / Medium / High
   - request_date: date of request (2023–2024)
   - resolution_time_days: 1–60 days
   - resolved: always 1 (closed)

3. requests_open.csv (1,456 rows)
   - request_id: unique request identifier
   - citizen_id: foreign key to citizens.csv
   - scheme_type: Pension / Healthcare / Education / Housing
   - priority_level: Low / Medium / High
   - request_date: date of request (late 2024 – early 2025)
   - resolution_time_days: NULL (pending)
   - resolved: always 0 (open)

## Usage
- Use requests_closed.csv as **training data** for machine learning (predicting resolution time).
- Use requests_open.csv as **prediction input**. Trained models can estimate likely resolution times for these open requests.
