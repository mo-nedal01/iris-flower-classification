# Iris flower classification

Predict the species of an iris from four measurements in centimeters. The training script evaluates a small PyTorch neural network using five shuffled folds before fitting the full scikit-learn Iris dataset.

## Run locally

From the repository root, activate a fresh Python 3.11 virtual environment and run:

```sh
python -m pip install -r requirements.txt
python train_model.py
python app.py
```

Check [server health](http://localhost:8080/health). Keep the development server local.

## Try it

Open `web.html` or `web1.html`. Try `[5.1, 3.5, 1.4, 0.2]` in sepal length, sepal width, petal length, petal width order. The API accepts `{"features":[5.1,3.5,1.4,0.2]}` at `POST /predict`. Class indices 0, 1 and 2 correspond to setosa, versicolor and virginica. Training creates `iris_weights.pth` locally.
