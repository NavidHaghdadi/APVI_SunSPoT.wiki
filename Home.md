### Files:
- `bill_calculator.py` **inputs**: load profile (net) and tariff , **output**: annual bill information (including components, etc) (note: it should be customised to reflect what we are supposed to show on the results)

- `Load_profile_estimator.py` **inputs**: load profile, demographic, previous usage (all in a single json file)
**output**:  load profile for “typical year”

## Workflow of the SunSPoT:
When user selects the PV area and the PV annual hourly profile is created, a list of tariff is shown in the dropdown list. To populate the list get the list of tariffs from the API ([https://energytariff.herokuapp.com/Tariffs/AllTariffs](https://energytariff.herokuapp.com/Tariffs/AllTariffs))  

