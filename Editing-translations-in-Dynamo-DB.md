## How to edit translations in Dynamo DB
### Summary
In this document you will find instructions on how to edit translations in Dynamo DB tables in staging and in production.
### Prerequisites
You will need to have access to https://console.aws.amazon.com/ Make sure you have an account ID or an account alias. You also need an IAM user name and the corresponding password.
### Steps
Editing translations in staging:

1. Go to Services -> Database -> Dynamo DB.
2. Choose the region, for staging XXX.
3. Select “Tables” and “Ghost-dictionary-cache".
4. Go to the tab “Items”.
5. Bellow, click on “Add filter” and on Filter write “text” and type the string you are searching for.
6. Then go to the translation, click on the pensil icon and on "Translation map", edit the translation.
7. Save after you have completed the changes.

Editing translations in production:

1. Do steps 1 and 2 from the list above.
2. Choose the region for production XXX.
3. Select "tables" and “dictionary-cache”.
4. Go to items.
5. Select “Query” and generate an hash of the sentence/word for which you want to edit the translation. (You can generate the hash here: https://www.xorbin.com/tools/sha256-hash-calculator) 
6. Copy it to String = and write def_ before the hash
7. Then go to the translation, click on the pensil icon and on Translation map, edit the translation.
8. Save after you have completed the changes.

### Result
Once you have followed the above steps, you can test in the staging and in the production app if the correct changes were made.
