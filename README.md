# Write-a-python-program-to-read-today-s-date-only-date-Part-from-user.
import datetime

# Read today's date from system
now = datetime.datetime.now()

# Get current day and month
day = now.day
month = now.month
year = now.year

# Find total days in the month
if month == 2:
    # Check leap year
    if (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0):
        total_days = 29
    else:
        total_days = 28
elif month in (1, 3, 5, 7, 8, 10, 12):
    total_days = 31
else:
    total_days = 30

remaining_days = total_days - day

print("Today's Date :", day)
print("Remaining days in the current month :", remaining_days)
Output;
Today's Date : 6
Remaining days in the current month : 25
