# Story Map:
![sm1](https://user-images.githubusercontent.com/77807014/193508763-7a882a99-092c-458e-9ed5-b1d0c3bb9737.png)
![sm2](https://user-images.githubusercontent.com/77807014/193508784-7177cbf6-889a-4d83-8775-d0e3f7f4f162.png)

# Engine Architecture:
## Preface:
The engine architecture of Identisound can be divided into three concrete sections: Frontend, Backend server and database, and Machine Learning methods. We present a full view of the entire engine architecture below before zooming into each section to more clearly see the interactions between components. Some of the provided overarching views are hard to read- however, each portion is discussed in detail and zoomed into below.

## Full view:
![full](https://user-images.githubusercontent.com/77807014/206416932-54e04181-62eb-4570-ba4e-ea4da83522ad.png)

## Frontend:
![frontend](https://user-images.githubusercontent.com/77807014/206391475-390f5b10-a640-4de0-9408-4e3ed1934833.png)

The frontend must be able to record audio and send the recorded data to either:
* ShazamKit (in the case of the Skeletal version)
* Backend `postAudio` endpoint (in the case of the MVP version)

Currently, the ShazamKit version has higher accuracy. However, when proceeding below, it is assumed that the used version is the `postAudio` endpoint.

In order to record audio, the frontend uses AudioRecord to generate a byte array of 16-bit mono PCM audio. See here for the [AudioRecord code](https://github.com/RaefM/M-HACkeRS/blob/main/Frontend/app/src/main/java/edu/umich/chencxy/identisound/AudioPlayer.kt#L96-L140)

After recording audio, the frontend queries the `postAudio` endpoint with a Multipart Form Data request containing a file of the pcm bytes. See here for the [MPFD request code](https://github.com/RaefM/M-HACkeRS/blob/main/Frontend/app/src/main/java/edu/umich/chencxy/identisound/SongStore.kt#L86-L121). After receiving a response from the `postAudio` endpoint containing the label of the song, the frontend endeavors to populate a MovieView.

The MovieView consists of the song name and all movies that the song appeared in within our database. Additionally, each movie is displayed with its director, poster and year. In order to get this data, the frontend sends another request to the backend through the `getsongs` endpoint. Immediately after the `postAudio` endpoint returns a song, the frontend [queries the `getsongs` endpoint ](https://github.com/RaefM/M-HACkeRS/blob/main/Frontend/app/src/main/java/edu/umich/chencxy/identisound/SongStore.kt#L123-L157) with the returned song.

## Backend Structure:
![backend](https://user-images.githubusercontent.com/77807014/206416840-1276e31d-248c-4736-9a88-bfa0bfa7e99f.png)

The backend consists of a PostgreSQL database and a Python-Django server instance. It is hosted on AWS EC2 with an Ubuntu OS. The Songs, Songs_to_movies, and Movies tables all contain data gleaned through an [IMDb webscraper](https://github.com/RaefM/M-HACkeRS/blob/main/MovieData/webScraper.py#L8-L67). The code for the actual data population is linked [here](https://github.com/RaefM/M-HACkeRS/blob/main/identisoundd/populateDB.py#L16-L50).

The `getsongs` endpoint performs a natural join on the three tables and then selects records associated with the requested song name. The code is linked [here](https://github.com/RaefM/M-HACkeRS/blob/main/identisoundd/app/views.py#L117-L150). The `getmovies` endpoint is not used within the app, however, the code is included for reference and utility [here](https://github.com/RaefM/M-HACkeRS/blob/main/identisoundd/app/views.py#L104-L114). The `postAudio` endpoint is a bit more complex and involves concepts linked to the ML system. Thus, the discussion of its mechanics is left to the ML section.


## Full Machine Learning View:
Here is an overarching view of the ML system. Clearly, it is a bit complicated to digest from this vantage, so we split it up into three subsections for easier discussion: Training Data Generation, Machine Learning Model Training, and finally, a discussion of the 1postAudio` endpoint.

![fullml](https://user-images.githubusercontent.com/77807014/206392932-36492e77-deb5-496f-9e0a-6c39acf87910.png)

### Training Data Generation:
Identisound uses a dataset of 12 chroma pitch vectors each associated with a 10 second range from every song as its training set. The method for its generation is outlined in the following diagram and explained below.

![trainZoom](https://user-images.githubusercontent.com/77807014/206393572-8cb9a320-a226-4945-9e03-cbf4a080afb0.png)

In order to generate training data, we used the Spotify Developer API to extract pitch data on all songs in our database. At a glance, our training data consists of 10 second pitch vectors where every song in the database is fully covered by all associated pitch vectors in the training set.

More specifically, we begin generating the dataset by requesting an [OAuth token from Spotify](https://github.com/RaefM/M-HACkeRS/blob/main/ML/makeTrainingData.py#L9-L38) through a POST request to the token endpoint. This will be passed along with all our future requests to the Spotify API for authentication.

Next, for every song in the database, we take the following actions
* Request a [search](https://github.com/RaefM/M-HACkeRS/blob/main/ML/makeTrainingData.py#L40-L67) on the song name in Spotify to get its trackId through the search endpoint.
* Request [audio analysis](https://github.com/RaefM/M-HACkeRS/blob/main/ML/makeTrainingData.py#L69-L98) (which is a super set of the pitch analysis we are after) from the audioAnalysis endpoint.

These calls are orchestrated from the following [code](https://github.com/RaefM/M-HACkeRS/blob/main/ML/makeTrainingData.py#L101-L125) and then written to a file for unnormalized training data.

Before this phase is complete, however, we must [normalize](https://github.com/RaefM/M-HACkeRS/blob/main/ML/normalizeTrainingData.py#L13-L69) the range each pitch vector to be associated with 10 second intervals. Spotify splits ranges by "segments of similar audio content" which generally is anywhere from 0.5-3 seconds and not what we want here. After normalizing the time ranges, we are done generating training data.

### Machine Learning Model Training:
Identisound uses Support Vector Machines (SVMs/SVCs) to classify pitch vectors as some song label. The general process is outlined in the following diagram and walked through below.

![mlZoom](https://user-images.githubusercontent.com/77807014/206394449-4d7fe39f-63aa-42bf-9b62-65fbfd6aa843.png)

To identify the ideal model, we choose to assess approximate RBF kernels, approximate polynomial kernels, and linear kernels. We choose to use approximate kernels in order to decrease computation time by preventing the need for kernel evaluation and allowing the use of one-vs-one multiclass decision shapes for our classifiers.

With this in mind, the main handler must attempt to train each of these models over a range of hyperparameters and write the ideal models to files. We link the driving code for [linear](https://github.com/RaefM/M-HACkeRS/blob/main/ML/train.py#L394-L420), [polynomial](https://github.com/RaefM/M-HACkeRS/blob/main/ML/train.py#L422-L452), and [rbf](https://github.com/RaefM/M-HACkeRS/blob/main/ML/train.py#L454-L466) models here.

These driver blocks of code trigger 5-fold cross validation on the appropriate ranges of hyperparameters for each model and write the highest performing models to pickle files. 

Generally speaking, the flow by which a given model is trained is outlined below (numbers corresponding to the diagram):
1. Request 5 fold cross validation for a given model. This can either be linear, quadratic, cubic, or rbf.
2. Project the model to the appropriate kernel approximation feature space. If rbf (a), this is done through the [Sklearn Nystroem](https://github.com/RaefM/M-HACkeRS/blob/main/ML/train.py#L91-L97) object. If polynomial of any degree (b), this is done through the [Sklearn PolynomialCountSketch](https://github.com/RaefM/M-HACkeRS/blob/main/ML/train.py#L85-L88) object. If linear (c), there is [no projection needed](https://github.com/RaefM/M-HACkeRS/blob/main/ML/train.py#L78-L82). 
3. Partition the projected training data into 5 folds. Among these folds, designate a portion as the training set. The remainder will be our test set on which we will validate the model's performance.
4. For every fold, pass the training set and training labels `(X_train, y_train)` to the model requested
5. After passing the data, fit the model to the training data. 
6. Forward the testing data to the model and have it compute predictions for it `(y_pred)`
7. Calculate the performance of the fitted model by comparing `y_pred` to `y_test`. 
8. Return the average performance across all folds as the final performance. Code for 3-8 is linked [here](https://github.com/RaefM/M-HACkeRS/blob/main/ML/train.py#L138-L152)

Steps 3-8 are repeated for every valid hyperparameters value associated with a model. The method by which these hyperparameters values are swept through is outlined [here](https://github.com/RaefM/M-HACkeRS/blob/main/ML/train.py#L203-L218).

The driver code itself will retrain a model with the ideal parameters identified and write it to a pickle file as outlined in (9).

### A closer look at `postAudio`:

Finally, we have the background to discuss `postAudio`! The diagram below outlines the general flow of the endpoint. We must [convert the pcm file to a pitch vector of 12 chromas](https://github.com/RaefM/M-HACkeRS/blob/main/identisoundd/app/views.py#L50-L71), [normalize it with respect to the mean and standard deviation of the training data](https://github.com/RaefM/M-HACkeRS/blob/main/identisoundd/app/views.py#L73-L86), and then [project it to the Nystroem RBF feature space](https://github.com/RaefM/M-HACkeRS/blob/main/identisoundd/app/views.py#L88-L96). Then, we can [predict its label](https://github.com/RaefM/M-HACkeRS/blob/main/identisoundd/app/views.py#L99-L101)! This can then be returned to the requester.

![postAudio](https://user-images.githubusercontent.com/77807014/206396367-59c453fa-81a5-489a-b813-1f6f127acf0f.png)