* Calories (values): always N/A doesn't find any values <br> 

        calories = soup_recipe.find('span', class_='recipe-kcalories rds-recipe-meta_badge')
        calories_value = calories.text.strip() if calories else 'N/A'



<img width="699" alt="Bildschirmfoto 2023-11-21 um 14 10 00" src="https://github.com/GabrielePfennig/Python-Scraper/assets/115075361/8d3a8ebb-bbd8-4b6b-9fb0-33144ac20fb6">

<br>
<br>

* Difficulties (values): always N/A doesn't find any values <br> 

        difficulty = soup_recipe.find('span', class_='recipe-difficulty rds-recipe-meta_badge')
        difficulty_value = difficulty.text.strip() if difficulty else 'N/A'
<img width="703" alt="Bildschirmfoto 2023-11-21 um 14 14 06" src="https://github.com/GabrielePfennig/Python-Scraper/assets/115075361/3da5e120-4536-409e-8716-8a499951cf29">

* Nutrition values (values): always N/A doesn't find any values <br> 

        nutrition_values = soup_recipe.find('div', class_='ds-col-3')
        nutrition_values_text = nutrition_values.text.strip() if nutrition_values else 'N/A' <br>
<img width="703" alt="Bildschirmfoto 2023-11-21 um 14 15 39" src="https://github.com/GabrielePfennig/Python-Scraper/assets/115075361/3ea1cace-ffc0-493f-92dc-ce26680387c5"> <br>

Problem: kcal, Eiweiße etc. all have the same class how can we differentiate them?

* Preptime values: always N/A doesn't find any values <br> 

<img width="708" alt="Bildschirmfoto 2023-11-21 um 14 18 23" src="https://github.com/GabrielePfennig/Python-Scraper/assets/115075361/e00c9c18-3885-4375-8c66-aa90d749d557">


* Quantities: Numbers and text <br>
Question: many quantities is this even necessary? Can we leave it out? 
<img width="701" alt="Bildschirmfoto 2023-11-21 um 14 21 27" src="https://github.com/GabrielePfennig/Python-Scraper/assets/115075361/966435e8-2db9-4290-9f74-f6fc281e01e9">

* Rating average : how can delete the text "Durschnittliche Bewertung"? <br>
<img width="716" alt="Bildschirmfoto 2023-11-21 um 14 26 47" src="https://github.com/GabrielePfennig/Python-Scraper/assets/115075361/15a96195-0fd4-415e-af2c-cc6906212809">

* Rating count: I think we need the rating count if we show the rating average so the user sees it in relation to. How can we delete "Bewertung"
<img width="703" alt="Bildschirmfoto 2023-11-21 um 14 27 37" src="https://github.com/GabrielePfennig/Python-Scraper/assets/115075361/d7e9e4f8-7136-494d-af2f-659ce376c6c0">


