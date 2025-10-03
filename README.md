# Amsterdam AirBnB Data Science Project

## Motivation
This project explores the AirBnB listings in Amsterdam to uncover insights about pricing, property types, amenities, and neighborhood trends through a data science approach. The goal is to answer the following key business questions:

1. How do property type and neighbourhood affect the price of AirBnB listings in Amsterdam?
2. How do listing types vary across different neighbourhoods in Amsterdam?
3. Which ammenities are most commonly present in high price listings?

## Libraries Used
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- IPython.display

## Repository Files
- `listings.csv.gz`: Raw dataset containing AirBnB listing information for Amsterdam.
- `Notebook_Ams_AirBnB.ipynb`: Main analysis notebook. Contains data cleaning, exploration, modeling, and visualization steps to answer business questions.

## Summary of Analysis & Results
1. Found that the Buitenveldert - Zuidas and IJburg - Zeeburgereiland neighbourhoods were overall the most expensive. For property types these were hotel rooms and (house)boats. 
2. For de Baarsjes - Oud-West, De Pijp - Rivierenbuurt and Zuid the listings were mostly an entire rental unit or an entire condo. For Centrum - Oost and Centrum - West there were more private room listings compared to the other neighbourhoods.
3. The ammenities that were most commonly present in listings with higher prices are: a lockbox (or self check-in), high quality kitchen appliances, fast WIFI, a gym and game consoles (Wii & PS4).

## Acknowledgments
- Data sourced from AirBnB via InsideAirBnB (https://insideairbnb.com/get-the-data/)
- Udacity Data Science Nanodegree for project inspiration and structure
- Open-source Python libraries and the Jupyter community