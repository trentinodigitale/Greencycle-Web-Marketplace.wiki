To import:
copy the url of the spreadsheet (from the browser's address bar).
Then navigate to the father of the node where you want to import. 
For example, to import into "Map Test", navigate to the Media folder:
http://marketplace.greencycle.si/backend/content/view/full/43

Then, click on the icon next to Test Map (1), from the context menu choose "CSV Import" (2) and then "Import objects from CSV" (3).

![](https://github.com/trentinodigitale/Greencycle-Web-Marketplace/blob/master/docs/pics/import_CSV_1.png)


The interface that allows you to upload from csv or spreadsheet opens.
Paste the address of the file in the box under "Import from Google Spreadsheet" and click "Import"
The interface where you choose the mapping opens. From here choose the sheet from which you want to import (1), and the type of object you want to import.
You can launch the import or, what I recommend, click on "update configurator" (3) so that you can check the mapping of the attributes.

![](https://github.com/trentinodigitale/Greencycle-Web-Marketplace/blob/master/docs/pics/import_CSV_2.png)

The next interface you see shows you the mapping that the system manages to deduce between the columns of the sheet and the class attributes:

![](https://github.com/trentinodigitale/Greencycle-Web-Marketplace/blob/master/docs/pics/import_CSV_3.png)

Make sure everything is in order (sometimes automatic mapping confuses if there are more columns), then click on "import".

The system creates an import in a pending state and sends you to the import management interface. Now, on this server it is possible to force the start of imports by clicking on "Start pending imports". Keep in mind that when we move the site to your cluster it will no longer be possible, and you will have to wait for the cron to pass - typically set to pass every 5/10 minutes. But in the meantime we enjoy the opportunity.

![](https://github.com/trentinodigitale/Greencycle-Web-Marketplace/blob/master/docs/pics/import_CSV_4.png)

You will see a linux-like interface that shows you the progress of the import. When you return to the folder where you are importing (Test Map) you should see a number of objects equal to the rows you have in the spreadsheet. Take an object and verify that the remote ID is correct (in this way further imports of the same object are overwritten). The remote ID consists of the class identifier (location) and the string entered in the "remoteId" column.

![Pic 5](https://github.com/trentinodigitale/Greencycle-Web-Marketplace/blob/master/docs/pics/import_CSV_5.png)

Updated: 15 January 2020
