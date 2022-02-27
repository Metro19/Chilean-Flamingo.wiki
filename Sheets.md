## About the sheet file

***



The command /pull_discordids_from_sheets will execute the sheets_import.py and that will call the sheet.py.  
This file opens and reads through the specified column within the sheet.

Things to change in sheet.py:

COL_CHAR: the letter of the column where IDs are located  
open_file = pygsheets_authorize.open_by_key(sheet id)  
> sheet id can be found here:  

![Screenshot 2022-02-27 051719](https://user-images.githubusercontent.com/98333647/155878498-38feeda2-7d5e-4110-ad8c-b620169b46d0.png)

