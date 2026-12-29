# UrbanPulse: Housing and Socioeconomic Data Analysis in Bangladesh

UrbanPulse combines home listings from four cities with the 2022 census of Bangladesh. It uses a small SQL database, charts and a regression model to study how home prices differ and how they compare with local conditions.

Home prices in Bangladesh are very different from city to city. I wanted to see how much of that comes from the size and location of a home, and how it compares with census data.

## Questions

1. How do home prices differ between Dhaka, Chattogram, Cumilla and Gazipur?
2. How do those prices compare with population density, literacy and other census numbers?
3. How much of a home's price can be explained by its size and city?

## Data

- **Home listings:** 3,865 property listings from a real estate website, published on Kaggle.
- **Census 2022:** indicators for all 64 districts from the Bangladesh Bureau of Statistics.

Cleaning steps:

- I removed 934 repeated rows.
- I kept only listings with bedrooms and a floor area. Most of the others were land plots, offices and shops.
- I removed 24 listings with more than 6 bedrooms, because almost all were whole buildings.
- I left out Narayanganj because only 5 homes remained.
- This left 2,071 homes.

**An error in the census file:** six districts (Cumilla, Cox's Bazar, Chapainababganj, Joypurhat, Naogaon and Natore) had each other's population and density in the first columns of the merged table. I found this by comparing two population columns that should be equal, and corrected it.

## Database

The data is stored in SQLite in four linked tables:

| Table | Rows | Contents |
|---|---|---|
| divisions | 8 | division names |
| districts | 64 | district names, linked to a division |
| indicators | 64 | census numbers for each district |
| listings | 2,071 | homes, each linked to a district |

The SQL queries use joins, grouping, a subquery and a window function.

## Results

### Prices by city

| District | Homes | Average price per sq ft (taka) | People per km² | Urban population | Literacy (age 7+) |
|---|---|---|---|---|---|
| Dhaka | 961 | 7,044 | 10,067 | 76.3% | 84.9% |
| Chattogram | 850 | 5,745 | 1,736 | 53.3% | 81.1% |
| Cumilla | 129 | 4,117 | 1,974 | 20.4% | 76.7% |
| Gazipur | 131 | 3,778 | 2,914 | 64.3% | 81.4% |

Dhaka has the highest prices, density and literacy of the four. However, Gazipur is denser, more urban and more literate than Cumilla, and its homes are slightly cheaper. These numbers alone do not explain prices.

![Price by city](price_by_city.png)

### Census patterns in all 64 districts

In more urban districts, fewer households own the home they live in (correlation -0.79). In Dhaka it is only 27.5%.

![Census correlation](census_correlation.png)

### Regression

I used a linear regression of log price on log floor area and city.

- Size and city explain about 80% of the variation in log price (R² = 0.802).
- In the same city, a home that is 10% bigger costs about 16% more.
- For the same size, homes in Dhaka cost about 27% more than in Chattogram. Homes in Cumilla and Gazipur cost about 21% less.

I also trained the model on 80% of the homes and tested it on the other 20%. Its average error was 19.4%, compared with 40.1% for always guessing the median price.

![Price and size](price_vs_size.png)

## Limitations

- The prices are asking prices, not final sale prices.
- Only four cities have enough listings, so the comparison with census numbers cannot prove a relationship.
- The census describes whole districts, while most listings are in city areas.
- The listings come from one website. Some may be the same home posted again with a different title.
- The model does not include the neighbourhood, the age of the building or its condition.

## What I learned

I learned to connect data from different sources in one SQL database. I also learned to check published data carefully, because the census file had population numbers mixed up between six districts. Using log prices in a regression was new for me.

## How to run

```
pip install -r requirements.txt
```

Open `urbanpulse.ipynb` and choose **Run All**. Keep `house_price_bd.csv` and `census_2022.xlsx` in the same folder. The notebook creates `urbanpulse.db`.

## Data sources

- Paul, D. C. *Real Estate & House Price Trends in Bangladesh*. Kaggle. https://www.kaggle.com/datasets/durjoychandrapaul/house-price-bangladesh. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). I cleaned and filtered the data as described above.
- Bangladesh Bureau of Statistics. *Population and Housing Census 2022*, district dataset shared by UN in Bangladesh on the Humanitarian Data Exchange. https://data.humdata.org/dataset/populationa-and-housing-census-dataset. Public domain (CC0). I renamed the file and corrected the error described above.

## Acknowledgement

I built this project with step-by-step guidance from an AI assistant (Claude), which also helped with the code, the data checks and a draft of this README.
