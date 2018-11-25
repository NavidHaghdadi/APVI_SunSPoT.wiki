### Files:
- `bill_calculator.py`
**inputs**: load profile (net) and tariff , **output**: annual bill information (including components, etc)

- `load_profile_estimator.py` **inputs**: load profile (optional), demographic and previous usage (all in a single json file) as described later **output**:  load profile for “typical year”. It may call the temperature data. 

- `saving_estimator.py` **inputs**: estimated load profile, PV profile, **output** the saving and other numbers for the graphs. 

## Workflow of the SunSPoT:
When user selects the PV area and the PV annual hourly profile is created, a list of tariffs is shown in the dropdown list. To populate the list, get the list of tariffs from the API ([https://energytariff.herokuapp.com/Tariffs/AllTariffs](https://energytariff.herokuapp.com/Tariffs/AllTariffs)). NB: we have put the API on the free version of the heroku server which sleeps when no one uses it and takes 15s to wake up. But we will change it to the paid version to increase the speed). We will also add more tariffs later to this list. [We may want to filter the list of tariffs to the user's State when showing in the dropdown list]. The name of tariffs are stored in key: `Name`. 
So to show the list in the dropdown list you should find this When user selects a tariff, a new json file is saved with just this tariff) some of the items of this tariffs should be shown to the user and user should be able to edit them. These items are `Name`, `Discount (%)`, `FiT` (Solar Feed-in tariff), `Daily` and `Energy` (`Energy` in `Flat_rate` has one `Value`, but in `TOU` (Time of use), it has three values: `Peak`, `off peak`, `shoulder`). So first the type of selected tariff should be checked (stored in key:`type`) and then the appropriate panel should be shown (flat rate or ToU). When user selects a tariff (and optionally change the parameters) a new json file should be created which only has one tariff (which is a subset of original full list of tariffs got from the API, with potential changes to some parameters).

### Bill calculator: 
This tariff json file together with the net load profile are the inputs for `bill_calculator.py`. The python file can be found here and the full description of the tariff file can be found here.

### Load estimation:
When user selects the PV area and PV profile is generated, by default the average load profile is considered for the user. But user has the option to provide more information to get a better estimation (with a button to expand field, something like: Provide more info to get a better estimation of your saving). So the user may or may not provide the information. 

- First ask the user if they have and want to upload their historical load profile:

- And then the following questions should be asked (inspired by Energymadeeasy.gov.au and SGSC dataset):

1. Family size (options: '1', '2-3', '4+')
2. Do you have pool ('yes', 'no')
3. Do you have controlled load ('yes', 'no')
4. Do you have air conditioner ('yes', 'no')
5. Dwelling type ('house', 'unit')
6. Do you have smart meter ('yes', 'no')
7. Do you have previous electricity usage from a recent bill ('yes', 'no')
8. if 'yes' to Q7 expand the filed and ask two questions:
9. Do you have time of use usage (peak, off peak, shoulder) or flat rate (total usage)?
10. Bill start date: 
11. Bill end date:
12.1. If said ToU in Q9: get the input for peak, offpeak , and shoulder (if any)
12.2. If said Flat rate in Q9: get the inputs for total usage (kWh)

**These questions are not finalised yet and could be changed**, but the format will be similar, i.e. we may want you to get more inputs from user and store it in the json file and we will update the `load_profile_estimator` function later. Currently this function is not ready and only a sample function is provided which returns a same load profile for any input. 
The load profile is stored in a csv file and further processing will be made on it using `user_input_load_profile_process.py` to ensure the quality has been met.  All other inputs from user is stored in a json file which will be then used as an input for `Load_profile_estimator.py`. An example of the json file called (`user_inputs.json`) for a user is as follow:
`{'postcode': 2033, load_profile_provided':'yes', 'family_size': '2', 'pool': 'yes', 'controlled_load': 'yes', 'AC', 'yes', 'dwell': 'house', 'smart_meter': 'yes', 'previous_usage': {'total': '','peak' : '100', 'offpeak': '100', 'shoulder': '100', 'start_date': '2018-02-01', 'end_date': '2018-05-01'}} `

When user is happy with the information and hit `apply`, the `load_profile_estimator` runs and estimates the load profile for this user. Then the function `saving_estimator.py` should be called. This function first runs the `bill_calculator` using the `estimated_load_profile` and then combine the load profile and PV profile to create the `net_load_profile`, and apply the `bill_calculator` again to estimate the new bill. The output of this function is total saving of the customer and any possible other insights (such as monthly saving, the percentage of self consumption, different components of bill, etc). 
 