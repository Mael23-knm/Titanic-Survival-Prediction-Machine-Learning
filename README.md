# Titanic Survival Prediction 

Dieses Projekt beschäftigt sich mit der berühmten **Titanic Kaggle Challenge**.  
Ziel ist es, mithilfe von **Machine Learning** vorherzusagen, ob ein Passagier überlebt hätte oder nicht.  

## Projektbeschreibung
Das Projekt nutzt verschiedene **ML-Modelle** (u. a. Random Forest, Gaussian Process Classifier), um Muster in den Titanic-Daten zu erkennen.  
Es wird untersucht, welchen Einfluss Faktoren wie **Geschlecht, Alter, Ticketklasse oder Familienangehörige** auf die Überlebenschance hatten.

### Verwendete Schritte:
1. **Daten laden & erste Analyse**  
   - Überblick über die Daten (`head()`, `tail()`)  
   - Analyse von Überlebensraten nach Geschlecht und Alter  

2. **Feature Engineering**  
   - Auswahl relevanter Features (`Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Fare`, `Embarked`)  
   - One-Hot-Encoding für kategoriale Variablen  
   - Umgang mit fehlenden Werten durch Imputation  

3. **Modelltraining & Evaluation**  
   - **RandomForestClassifier** für erste Vorhersagen  
   - Erweiterte Features für bessere Genauigkeit  
   - **Gaussian Process Classifier** als alternatives Modell  
   - Evaluation mit **Classification Report** & **Confusion Matrix**  

4. **Erstellung von Submission-Dateien**  
   - Ergebnisse werden im Kaggle-Format (`submission.csv`) exportiert  
