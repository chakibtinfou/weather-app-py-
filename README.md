# Weather App (Python + PyQt5)

Français : Une application météo de bureau développée avec Python, PyQt5 et l'API OpenWeatherMap. Elle permet de rechercher n'importe quelle ville afin d'afficher la température actuelle (`°C` / `°F`), la description du temps et l'émoji correspondant, avec une gestion propre des erreurs HTTP, réseau et de saisie. La clé API est chargée de manière sécurisée depuis un fichier local `.env` grâce à `python-dotenv` et exclue de Git via `.gitignore`. Pour la lancer : installez les dépendances (`pip install PyQt5 requests python-dotenv`), créez un fichier `.env` contenant `OPENWEATHER_API_KEY=votre_cle_api`, puis exécutez `python weatherapp.py`.


English:
 A desktop weather application built with Python, PyQt5, and the OpenWeatherMap API. It allows users to search for any city and view the current temperature (`°C` / `°F`), weather description, and matching weather emoji, with proper handling for HTTP, network, and input errors. API keys are securely loaded from a local `.env` file using `python-dotenv` and excluded from Git via `.gitignore`. To run it: install dependencies (`pip install PyQt5 requests python-dotenv`), create a `.env` file with `OPENWEATHER_API_KEY=your_api_key`, and run `python weatherapp.py`.


