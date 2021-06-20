## How to edit translations in Dynamo DB
### Summary
In this document you will find instructions on how to edit translations in Dynamo DB tables in staging and in production.
### Prerequisites
You will need to have access to https://console.aws.amazon.com/ 
### Steps
Adding translations in staging:
1. Go to Services, Database, Dynamo DB.
2. Choose the region, for staging XXX.
3. Select “Tables” and “Ghost-dictionary-cache".
4. Go to the tab “Items”
5. Bellow, click on “Add filter” and on Filter write “text” and type the string you are searching for
6. Then go to the translation, click on the pensil icon and on "Translation map", edit the translation.

Editing translations in production:

1. Do steps 1 and 2 from the list above.
2. Choose the region for production XXX.
3. Select "tables" and “dictionary-cache”.
4. Go to items
5. Select “Query” and generate an hash of the sentence/word you are looking for. (You can generate the hash here: https://www.xorbin.com/tools/sha256-hash-calculator) 
6. Copy it to String = and write def_ before the hash
7. Then go to the translation, click on the pensil icon and on Translation map, edit the translation.
    7. If when you search, you can’t find the string, try the sentence in the dictionary in production with the language of the app set to japanese and vietnamese or run the script run_sentencelist_dictionary.py (the input of this file is a file named sentence_list.txt that has the phrases/words for which you need to add manual translations). Make sure the url used in the script is URL = 'pool.elsanow.io' #PRODUCTION
    8. In the end, you need to test, in the app in production if the changes were made 

### Result
Once you have followed the above steps, you can test in the staging and in the production app if the correct changes were made.
