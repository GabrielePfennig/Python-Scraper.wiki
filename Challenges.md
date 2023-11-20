### 1. Identifying subpages/2. Downloading HTML script <br>

- the specific links to the recipes are currently saved in a string <br>
Problem: <br>
* There are only the last 50 links saved in the string 
* Rather save it in a list or in a folder such as html_files ?
* Problems with the URLs as string (format __ instead of //) --> CANT CONTINUE WITH 3. EXTRACTION BECAUSE I CANNOT ACCESS URLS <br>
I tried to modify the code to correct the format of the URLS but now we only have 48 recipes left ! <br>

Update: If the data is saved in a list it works!






### 3. Extracting data

* not all ingredients follow the same HTML logic 

Majority:
<img width="233" alt="Bildschirmfoto 2023-11-13 um 17 15 08" src="https://github.com/GabrielePfennig/Python-Scraper/assets/115075361/1a15c9c8-1ed7-4d8f-b80e-24fbec812403">

Special cases:
<img width="590" alt="Bildschirmfoto 2023-11-13 um 17 18 04" src="https://github.com/GabrielePfennig/Python-Scraper/assets/115075361/f9a963d4-92d2-46ee-bfe4-ad0877559727">


* Nutrition information is sometimes included in the recipe description rather than in a separate box. Also, sometimes the nutritional values are calculated for one serving, but the amount of ingredients is for 4 servings.  QUESTION: LEAVE OUT NUTRITION VALUES OR ONLY INCLUDE THEM IF THERE ARE SHOWN IN A SEPARATE BOX AND IF NOT "0". Maybe we can try to put a test like test=soup.find_all(class_="recipe-nutrition_content ds-box ds-grid), and if the test isn't successfull (like test=null, no data have been found) then we ask him if he finds any nutritional value in the recipe (test2=soup.find_all(class="ds-box", "???kcal", "???g")), and then we can make him print them. That's the principle, I have to test it within Python and see if it works

* Nutrition values (calories, proteins etc.) have the same class. How can we distinguish them? (class)






