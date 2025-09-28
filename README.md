# Django ML App

A web application built with Django that integrates machine learning models for data analysis and prediction.

## Features

- User-friendly web interface
- Upload and process datasets
- Run predictions using integrated ML models
- View and export results

## Installation

1. Clone the repository:
    ```bash
    git clone https://github.com/yourusername/django-ml-app.git
    cd django-ml-app
    ```
2. Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3. Train the machine learning model:
    ```bash
    python train.py
    ```
4. Apply migrations:
    ```bash
    python manage.py migrate
    ```
5. Start the development server:
    ```bash
    python manage.py runserver
    ```

## Usage

- Access the app at `http://localhost:8000/`
- Upload your dataset and select a model for prediction
- View results and download outputs

## Summary

You have successfully created a complete machine learning application using the Django framework, bringing all components together into a functional system.

Starting with training and saving a model, you integrated it into Django services for making predictions. You also built a clean web form for user input and exposed a JSON API for programmatic access. Additionally, you implemented automated tests to ensure the application runs reliably.

While this project focused on the Iris dataset, the same structure can be extended to accommodate more complex models, larger datasets, or even production-ready APIs, making it a solid foundation for real-world machine learning applications.

## Acknowledgements

Special thanks to [KDnuggets](https://www.kdnuggets.com/building-machine-learning-application-with-django) for their excellent tutorial, which greatly helped in building this Django machine learning application.

## Contributing

Contributions are welcome! Please submit issues or pull requests for improvements.

## License

This project is licensed under the MIT License.
