### Our aim 

We aim to develop a Python web scraper designed to extract recipe data from the 'Chefkoch' website. Specifically, this web scraper will gather information such as ingredients, nutritional values, preparation time, and other pertinent factors to compile a list. The extracted data will make it easier for users to find recipes that meet specific criteria e.g. of ingredients or nutritional values. This business idea stems from the realization that in daily life, one often has various ingredients in the refrigerator but may not always know how to use them effectively. By leveraging the extracted data from Chefkoch, we can empower users to quickly find recipes that align with their specific criteria. Currently, on the Chefkoch website, users can only filter recipes based on broad criteria such as recipe category, preparation method, or cuisine type. However, our solution offers a more detailed and user-friendly listing of the recipe data. 

### Target website

https://www.chefkoch.de/

Relevant criteria that needs to be web scraped:
* Ingredients 
* Nutritional values (Python indicator if this data is available or not since some recipes don't display this information) 
![Bildschirmfoto 2023-11-07 um 15.00.22.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/fcfe6c46-b8e5-4c92-a5ab-727aca6c6855/5eb94536-de70-4a31-9e2f-091092069854/Bildschirmfoto_2023-11-07_um_15.00.22.png)
* Time (Scrape the "Gesamtzeit") 
* Difficulty level 
* Review Rating (Python code that only the recipes with high ranking will be listet)

* Optional (Nice to have): Comments (Scrape comments to do a sentiment analysis); cooking utensils (oven, stove) 

CAUTION: 

* ADDS
* SERVINGS (maybe use Python Selenium to program types of serving)
* SUBSCRIPTION (some recipes require subscription)
* WE DO NOT SCRAPE THE INSTRUCTIONS 

First steps: 

