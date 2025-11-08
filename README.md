# Movie Recommender System

## Description  
This is a content-based movie recommender web app built with Python and Streamlit.  
It allows users to pick a movie from a dropdown list, then shows 5 recommended movies along with their posters.

## Requirements  
- Python 3  
- Streamlit (`pip install streamlit`)  
- Requests library (`pip install requests`)  
- Two pickle files placed in `model/` directory:  
  - `movie_list.pkl` — list of movies with metadata  
  - `similarity.pkl` — similarity matrix or distances between movies  
- Valid API key for The Movie Database (TMDb) (TMDb) to fetch movie posters  

## Usage  
1. Clone this repository and navigate into the project folder.  
2. Ensure the `model/movie_list.pkl` and `model/similarity.pkl` files are present.  
3. Set your TMDb API key in the script or environment if needed.  
4. Run the app:  
   ```bash
   streamlit run your_script_name.py


