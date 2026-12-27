
# Hybrid E-Commerce Recommendation System

A hybrid, personalized product recommendation system developed as a senior software engineering project using the **RetailRocket e-commerce dataset**.

Online stores offer thousands of products, making it difficult for users to discover items relevant to their interests. Traditional recommendation approaches may struggle when users have limited interaction history or when new users join the platform.

This project addresses these challenges by combining multiple recommendation strategies to deliver personalized, relevant, and diverse product suggestions while supporting both experienced and new users.

## Features

- **Hybrid Recommendations:** Combines user-preferred categories, recent interactions, and globally popular products to generate personalized recommendations.
- **Collaborative Filtering:** Uses an Alternating Least Squares (ALS) model trained on user interaction data to discover behavioral patterns and recommend relevant products.
- **Similar Products:** Recommends products belonging to the same category as a selected item.
- **Cold-Start Handling:** Provides popular product recommendations for users with no interaction history.
- **Web and Mobile Integration:** Delivers recommendations through a shared ASP.NET Core API consumed by Blazor and Flutter applications.

## Recommendation Logic

User interactions are assigned different weights based on their strength as an indicator of interest.

| User Action | Weight |
|-------------|--------|
| View | 1 |
| Add to Cart | 3 |
| Purchase | 6 |

These weighted interactions help the recommendation model distinguish between casual browsing and stronger purchase intent.

## System Architecture

The system follows a multi-service architecture that separates recommendation logic, backend operations, data storage, and client applications.

| Component | Technology |
|-----------|------------|
| Recommendation Service | Python, Flask |
| Machine Learning | implicit, pandas, NumPy, SciPy |
| Backend API | ASP.NET Core |
| Database | Microsoft SQL Server |
| Web Application | Blazor |
| Mobile Application | Flutter |

### How It Works

1. The Blazor or Flutter application sends a recommendation request to the ASP.NET Core API.
2. The API forwards the request to the Flask-based recommendation service.
3. The recommendation service generates product IDs using the hybrid recommendation logic or the trained ALS model.
4. The ASP.NET Core API retrieves the corresponding product information from SQL Server.
5. The API combines the recommendation results with product details and returns them to the client application.
6. The client displays personalized recommendations to the user.

## Architecture Diagram

![System Architecture](https://github.com/user-attachments/assets/6f9cb280-af6b-4489-9cc8-d1b53503103e)

## Application Screenshots

![Application Screenshot](https://github.com/user-attachments/assets/f5fe2f0a-616c-4c65-a7b1-f5c016afd84a)

## Machine Learning Service Setup

### Prerequisites

- Python 3.x
- Required dataset CSV files
- Pre-trained ALS model artifacts

### 1. Install Dependencies

```bash
pip install flask pandas numpy scipy implicit
```

### 2. Prepare Data Files

Place the RetailRocket dataset files and item property files inside the `data/` directory.

```text
data/
├── events.csv
└── item_properties.csv
```

Ensure the required dataset files are available in the expected locations.

### 3. Prepare Model Artifacts

Place the pre-trained ALS model and mapping files inside the `artifacts/` directory.

```text
artifacts/
├── als_model.npz
└── als_mappings.json
```

### 4. Start the Recommendation Service

```bash
python app.py
```

The Flask service will be available at:

`http://localhost:5000`

## API Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /health` | Checks the recommendation service status |
| `GET /recommend/user/{userId}?k=10` | Returns hybrid and ALS recommendations for a user |
| `GET /recommend/item/{itemId}?k=10` | Returns products similar to the selected item |
| `GET /users/random` | Returns a random user ID for testing |

## Dataset and Prototype Notes

- The recommendation engine is built using the RetailRocket e-commerce dataset.
- Product names, prices, and images are synthetic and intended for demonstration purposes.
- The project is a prototype designed to run in a local development environment.
- The machine learning service requires the dataset and pre-trained model artifacts to be provided separately.

## License

This project is licensed under the [MIT License](LICENSE).
