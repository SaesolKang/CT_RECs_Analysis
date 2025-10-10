# Connecticut
Term: Spring 2020
- The `CT` folder contains all the files necessary for scraping from https://www.energizect.com/compare-energy-suppliers.
- Running `python3 main.py` once inside the `CT` folder will scrape all current plan data and past variable rate data for both EverSource and UI service territories and stores them as CSVs within the data folder.
- You will need `smtplib, ssl, selenium, difflib, time, bs4, os, csv_diff, datetime, csv, json, and a chrome webdriver`.  A majority should come preinstalled with python, but you can install any that you're missing by running `pip install -r requirements.txt` when inside the `urap-scrape` folder.
- The var_parse and var_scrape function should be run at a frequency around once per week in order to get the most updated version of data.


Below is added by Sol on July-29-2025

1. Use the files that start with TDU
2. folder data and data_8_3_22 contain the same kind of dataset for different time periods
3. Use data after January 5th 2021; The first few months data are not reliable.
4. run w/ or wo/ supplier fixed effects for robustness checks
5. Hedonic regression for each day/month: price ~ renewable percentages
6. when did connecticut mandate a 12 month minimum contract term for electricity?
7. meta data:
date_downloaded: the date and time when the data was pulled. 
                 Use it to join with run_history.txt.
                 left_join(run_history, by="date and time") # keep the time unit daily
                 Unmatched rows indicate there were no changes.
                 Use the hours outside of the business hours (9am or midnight).
                 Separate into chunks by year or quarter to reduce computing burden

TDU_service_territory: either Eversource or UI
supplier_name: suppliers that receive electricity from TDU_service_territory
plan_id: id variable distinguishing different plans; 
         Check whether the plan id remains the same even when details such as the price change 
incumbent flag: TRUE indicates whether the price was capped by a regulation. 
                Drop plans if TRUE as it does not reflect the market demands.
plan_order: The order of plans when plan id are pulled. 
            It is organized by (likely) price, but not meaningful since in the case 
            when they have the same price rate, 
            they are still ordered such as by their name or other factors.
            You can construct the same ordering system by yourself.
contract_term1: Most plans have only one contract term, 
                but if there is a condition that changes the price after certain periods, 
                there are contract_term_2.
early_termination_fee: Usually 50. At some point, this fee was banned in CT. 
                       This ban became effective on July 1, 2021.
                       Connecticut no longer allows suppliers to enroll residential customers into contracts with early termination fees. 
                       Business customers may incur a fee.
enrollment_fee: should be zero.
percent_renewable: Our variable of interest. In 2021, it is 30.5% in 2021. 
                   September 14 2021 is the treatment date
                   Anything below is not allowed. 
                   But if you see 30, that means 30.5%. 
                   The decimal points are precise.
                   The minimum changes (increases) every year? Check this.
rate_type: usually fixed. Check how many are variable.
variable_rate_1: the unit price of electricity. 
                 variable_rate_2 exists if contract_term_2 exists.
fixed_charge: No matter how much customers use, the charge is fixed! Very rare.
              Check how many plans have a fixed charge.
additional_incentives:relatively minor info.
                      restriction: Offer for customers with 49% Load Factor energy consumption or better.
                      incentive: $25 Gift Card Offer upon completion of plans 5th billing cycle.
                      accounted for by supplier fixed effects?
                      Check if add_incent varies at the plan level or at the supplier level.
enroll_online: Whether you can enroll online or not. 
               Part of plan characteristics.
new_customer_only: Whether only new customers can join this plan or not.
                   Part of plan characteristics.
estimated_monthly_cost & estimated_savings: Ignore these. No additional info.
                                            Simply values multiplied with a number to the unit price.
               
