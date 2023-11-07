### Our aim 

We aim to develop a Python web scraper designed to extract recipe data from the 'Chefkoch' website. Specifically, this web scraper will gather information such as ingredients, nutritional values, preparation time, and other pertinent factors to compile a list. The extracted data will make it easier for users to find recipes that meet specific criteria e.g. of ingredients or nutritional values. This business idea stems from the realization that in daily life, one often has various ingredients in the refrigerator but may not always know how to use them effectively. By leveraging the extracted data from Chefkoch, we can empower users to quickly find recipes that align with their specific criteria. Currently, on the Chefkoch website, users can only filter recipes based on broad criteria such as recipe category, preparation method, or cuisine type. However, our solution offers a more detailed and user-friendly listing of the recipe data. 

### Target website

https://www.chefkoch.de/

Relevant criteria that needs to be web scraped:
* Ingredients 
* Nutritional values (Python indicator if this data is available or not since some recipes don't display this information) 
<img width="681" alt="Bildschirmfoto 2023-11-07 um 16 55 29" src="https://github.com/GabrielePfennig/Python-Scraper/assets/115075361/f4c8314f-dae9-4ee4-99ef-fa2c361ee00a">
* Time (Scrape the "Gesamtzeit") 
* Difficulty level 
* Review Rating (Python code that only the recipes with high ranking will be listet)

* Optional (Nice to have): Comments (Scrape comments to do a sentiment analysis); cooking utensils (oven, stove) 

CAUTION: 

* ADDS
* SERVINGS (maybe use Python Selenium to program types of serving)
* SUBSCRIPTION (some recipes require subscription)
* WE DO NOT SCRAPE THE INSTRUCTIONS 
* NUTRITIONAL VALUES are sometimes only given in the text description of the recipe

<img width="639" alt="Bildschirmfoto 2023-11-07 um 16 59 46" src="https://github.com/GabrielePfennig/Python-Scraper/assets/115075361/6a047dfb-59e1-4ef2-b462-42e2ca2a35b1">


First steps: 
* Start with scraping the landing/homepage and if it works you may proceed with scraping "Rezepte > Beliebte Rezepte heute" 
* Programm on our own first and then discuss progress/questions with peers in follow-up 
* Take notes while programming (for report) 
