#  Book Recommender System

![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen.svg)
![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Framework](https://img.shields.io/badge/Framework-Flask-red.svg)

A Machine Learning-based web application that recommends books to users. The application features a clean, intuitive interface where users can discover the top 50 most popular books or get personalized book recommendations based on their favorite reads.

**Live Demo:** [Book Recommender App](https://book-recommender-psc6.onrender.com)

---

##  Features

*   **Top 50 Popular Books:** The home page displays a curated list of the top 50 most popular books based on user ratings and total votes. Includes cover images, book names and average ratings.
    <img width="1773" height="854" alt="image" src="https://github.com/user-attachments/assets/68a397c9-c6c4-42ad-b1d0-9c943cf82bb0" />

*   **Personalized Recommendations:** Navigate to the `/recommend` page to enter a book name and receive top related book recommendations based on collaborative filtering algorithms.
    <img width="1305" height="505" alt="image" src="https://github.com/user-attachments/assets/96993bd8-e23c-4dae-841f-50606ca34c1b" />
<img width="1830" height="674" alt="image" src="https://github.com/user-attachments/assets/3e60b2bd-5058-4060-95e8-1281397b87f3" />


*   **Visual UI:** Fetches and displays high-quality book covers dynamically.
*   **Responsive Design:** Clean layout built to work smoothly across different screen sizes.

---

## Tech Stack

*   **Backend:** Python, Flask
*   **Frontend:** HTML, CSS
*   **Machine Learning & Data Processing:** Pandas, NumPy, Scikit-learn (Cosine Similarity)
*   **Deployment:** Render
*   **Environment & Tooling:** Jupyter Notebook for model training

---

##  Project Structure

```text
├── .vscode/                 # VS Code configuration files
├── templates/               # HTML templates for the Flask app
├── venv/                    # Virtual environment folder
├── .gitignore               # Files and directories ignored by Git
├── Procfile                 # Commands to run the app on Render
├── app.py                   # Main Flask application file
├── book-recommender.ipynb   # Jupyter Notebook with data exploration and model training
├── books.pkl                # Pickled dataframe containing book details
├── popular.pkl              # Pickled dataframe for top 50 books
├── pt.pkl                   # Pickled pivot table for recommendations
├── requirements.txt         # Python dependencies
├── runtime.txt              # Specifies the Python version for deployment
└── similarity_scores.pkl    # Pickled similarity matrix
```
How to Run Locally
If you want to run this project on your local machine, follow these steps:

1. Clone the repository
```
git clone [https://github.com/your-username/book-recommender.git](https://github.com/your-username/book-recommender.git)
cd book-recommender
```
2. Activate the Virtual Environment
```
# If using the existing venv (Windows):
venv\Scripts\activate

# Or on macOS/Linux:
source venv/bin/activate
```
3. Install the dependencies
```
pip install -r requirements.txt
```
4. Run the application
```
python app.py
```
5. Open in Browser
Visit http://127.0.0.1:5000 in your web browser to view the application locally.

👤 Author
Punit Chaurasia

Website/App: Book Recommender
