## 9.10.21
This week I worked on the web scraper. That required researching and seeing whether it would output the data in a format that would work for us. Once I had found a data output format that worked for us I worked on the scraper and it is now fully operational outputting the data to be used directly into a SQL database. 

## 9.17.21
This week we met and discussed the structure of the database based on the data returned from our web scraper. We also discussed technologies to build the web app that would make development flow much easier. I worked on tweaking the web scraper to present the data in a database friendly way and fix some minor issues with text parsing. 

## 9.24.21
This week we worked on the implementation of the database using the data structures in the web scraper. I worked on fixing some of the double counting of ingredients based on the feedback given last class. 

## 9.31.21

(There is no 31st of September :) - jdob)

This week I continued to work on the double counting in the ingredients. These are the issues I found: trailing spaces and commas in the ingredient name led to them being put in quotations in the CSV, some ingredients had asterisks, some had parentheses with instructions, and some had "for garnish" etc. at the end that isn't really important. The last two issues are still being dealt with to make sure the removal of them isn't getting rid of important information, but the size of the data returned has shrunk a good amount. 

## 9.38.21 (10.08.21)

This week I spent a lot of time looking over the newly shrunken data and determining whether I was losing any pertinent information or if the data still needed to be altered. The answer was yes on both fronts, so I worked on making some of the removals more careful as well as getting out a lot of filler words that was leading to duplicates. This is still very much a work in progress, but I'm seeing a lot of improvements. 

## 10.29.21

This week I worked on the finishing touches of the web scraper as I think it is time to move on and assist with the front end and database. I opted for shrinking the data as much as possible and potentially losing some minor details that may be important to certain recipes. With a shrunken data set being the end goal I believe we can live with the minor data loss.

## 11.05.21

This week everyone's greatest fear became a reality, the format of the site changed and the scraper broke. I spent my time altering the code to make it work again without changing the webscraper a large degree. From this point on we plan on working on the usage of the scraper in conjunction with the other parts of the project. 

## 11.12.21

This week we got to work on linking all of the parts of the project to create on cohesive product. We rebuilt the app using asp.net and had a basic functioning app only to realize that it was built using a vb.net code behind, so we took what we could use from the original app and rebuilt it using a c# code behind instead. I then worked on making the individual recipe pages and ensuring that data persisted between pages. The next step is to create a working grocery list. 

## 11.19.21

This week I worked on some minor changes to the individual recipe page to make it more appealing as well as a fix to the code of the recipe list page that caused a bug. I also put some thought into how I'm going to handle the grocery list page and storing that data between pages. 

## 11.26.21

This week I created the grocery list page with buttons to add items from the recipe page to your individual grocery list. 

## 12.3.21

This week I added an add all button to the recipe page so that it automatically adds all the ingredients to the grocery list. I also added a total that showed the total cost of your grocery list that updated as it was changed using the remove buttons that I also added this week. 