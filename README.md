# IMDb Movies & TV Trends Analysis

Exploratory data analysis of how title volume, genres, ratings and audience engagement have changed over time.

## Business Questions
- How has the number of released titles changed year over year?
- How do movie and TV show volumes compare?
- How has the genre mix changed?
- Which genres have the highest ratings and votes?
- How do Kids, Family and Adult content compare?

## Dataset
[IMDb Movies Dataset on Kaggle](https://www.kaggle.com/datasets/ashishjangra27/imdb-movies-dataset), about 2.59 million records. The notebook downloads it with `kagglehub`.

## Tools
Python, Pandas, NumPy, Plotly, Matplotlib, Seaborn, ipywidgets, Google Colab

## Process
1. Cleaned ID, name, duration, votes and rating fields
2. Replaced ratings outside 1 to 10 with the mean of valid ratings
3. Extracted start and end years
4. Grouped certificates into Kids, Family and Adult
5. Visualized trends with line, bar and donut charts

Under 1 million records remain after cleaning, mainly because records without a runtime were dropped.

## Key Insights
- Annual titles grew from about 11.5K (2000) to 45.5K (2017)
- Single-year titles peaked at 40.7K (2018); multi-year titles at 6.7K (2005)
- Short, Music and Drama were the leading genres in 2021
- Crime had the highest median votes (27) among genres with 1,000+ titles
- The top five genres by average rating were within 0.07 points, at about 7.0
- In 2021, adult-rated titles were 40% of certified releases and received 48% of votes

## Visualizations
![Movies vs TV Shows](images/movies_vs_tv.png)
![Median Votes by Genre](images/median_votes.png)
![Certificate Breakdown 2021](images/certificate_2021.png)
![Votes by Certificate 2021](images/votes_2021.png)

## How to Run
1. Clone or download this repository
2. Install the libraries: `pip install -r requirements.txt`
3. Open `imdb.ipynb` in Jupyter or Google Colab and run all cells

## Limitations
- Recent years appear incomplete
- Movie and TV formats are approximated from start and end years
- Mean imputation pulls rating averages closer together
- Certificate results exclude uncertified titles
- Votes measure IMDb activity, not viewership

## Author
**Your Name** | [LinkedIn](your-linkedin-url)
