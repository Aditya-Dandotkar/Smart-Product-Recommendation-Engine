# AI-Powered Fashion Product Discovery System

## Overview

This project was developed as part of the **Gen AI Bootcamp – Day 2** to explore how Artificial Intelligence and Natural Language Processing can improve product discovery in e-commerce platforms.

The system combines recommendation techniques, semantic search, and duplicate detection to enhance the shopping experience. It allows users to discover similar products, identify duplicate listings, and search for products using natural language queries instead of traditional keyword matching.

---

## Features

### Task 1 – Smart Product Recommendation
Developed a recommendation engine that suggests similar fashion products based on product attributes and semantic similarity. The system generates recommendation scores and displays visually relevant products to improve product discovery.

### Task 2 – Unique Product Catalog Creation
Implemented an embedding-based duplicate detection pipeline that groups similar products using semantic similarity and DBSCAN clustering. The system creates a clean catalog by removing duplicate or near-duplicate product listings.

### Task 3 – Reverse Product Search
Built a text-based semantic search system that enables users to search for products using natural language descriptions. The search engine retrieves the most relevant products by comparing text embeddings using cosine similarity.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Sentence Transformers
- Scikit-learn
- Cosine Similarity
- DBSCAN Clustering
- Matplotlib
- Pillow (PIL)

---

## Dataset

The project uses the **Fashion Product Images Dataset**, which contains product metadata and images, including:

- Product Name
- Product Image
- Category
- Article Type
- Base Colour
- Gender
- Usage
- Season

---

## Project Workflow

## Project Workflow

The project follows a simple workflow that transforms raw fashion product data into an intelligent product discovery system.

1. **Data Collection**
   - Load the Fashion Product Images Dataset, including product metadata and images.

2. **Data Preprocessing**
   - Clean the dataset by handling missing values and selecting the relevant product attributes.
   - Create descriptive text for each product by combining attributes such as category, article type, colour, and product name.

3. **Embedding Generation**
   - Generate semantic text embeddings using the **Sentence Transformer** model to capture the meaning of each product description.

4. **Task 1 – Smart Product Recommendation**
   - Recommend products that belong to the same category and share similar characteristics.
   - Display recommendation scores along with product images.

5. **Task 2 – Unique Product Catalog Creation**
   - Calculate semantic similarity between products.
   - Cluster similar products using **DBSCAN**.
   - Remove duplicate and near-duplicate items to create a clean product catalog.

6. **Task 3 – Reverse Product Search**
   - Accept a natural language query from the user.
   - Convert the query into an embedding.
   - Compare it with product embeddings using **Cosine Similarity**.
   - Retrieve and display the most relevant matching products.

7. **Final Output**
   - Generate product recommendations.
   - Create a unique product catalog.
   - Enable semantic product search using natural language.

---

## Project Outcomes

- Developed a smart recommendation engine for similar fashion products.
- Created a unique product catalog by identifying duplicate products using semantic embeddings.
- Implemented a reverse product search system using natural language queries.
- Applied semantic similarity techniques to improve product retrieval and discovery.

---

## Future Enhancements

- CLIP-based multimodal search (image + text)
- FAISS for large-scale semantic search
- Personalized recommendation system
- Streamlit web application
- Hybrid recommendation engine
- Real-time product indexing

---

## Author

**Aditya Ram Dandotkar**

B.Tech – Computer Science Engineering (Artificial Intelligence & Machine Learning)

ACE Engineering College

---

## License

This project was developed for educational and learning purposes as part of the Gen AI Bootcamp.
