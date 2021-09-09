Welcome to the Feature-Engineering wiki!

Steps Taken: 
The original code was followed, and changes were made to the directory to conform to the running system. Missing packages were installed, and errors were resolved by search.
Original article: https://towardsdatascience.com/text-classification-in-python-dd95d264c802  
A new dataset was made for autonomous vehicles, and this was modified into a usable data file.
The previous codes were run in a like fashion as found in the original code.
Additions were made to account for the additional classifier; total: 6.

The Process the code outline follows:
First the raw data is processed to get rid of formatting details and neutral words that are not likely to help with classification. 
Then the data is analyzed to check for uniformity. This helps control the model’s learning –so that the factors it considers as determining the probability of a class is reduced to those of interest (words).
Feature engineering follows to hone in one the characteristics to be considered in training and testing. The dataset is also split into training and testing sets at this time.
A variety of models—6 total— are fed the training data and they are each tested for accuracy (+other parameters) thereafter to find the best model.



