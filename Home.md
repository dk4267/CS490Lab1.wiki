Debbie Kirchner

Lab 1 Documentation

3/10/20

**Problem 1**

Objective:

The objective for this program is to find and return all of the possible subsets of an array of integers, excluding the null set. The return value is a 2-dimensional array that contains the subsets from the original array.

Features: 

•	Finds all possible subsets from a starting array
•	Does not return the null set or repeat subsets

Steps:

1.	Create the input list, and an empty list for the subsets to be appended

 ![image](https://user-images.githubusercontent.com/46935624/76379194-77015980-631d-11ea-9bcc-67033595ab46.png)

2.	Loop through the original input list
3.	For each item in step 2, loop through the remainder of the list. For each, make a slice of the original array spanning from i to j (the outer loop variable to the inner loop variable). If the slice is not already in the output array (finalList), add it to the output array.
4.	Print the output array
 ![image](https://user-images.githubusercontent.com/46935624/76379375-e5deb280-631d-11ea-8f87-14244964d274.png)
Output: 
 ![image](https://user-images.githubusercontent.com/46935624/76379446-145c8d80-631e-11ea-97ce-4cbe8206618b.png)

Results:

The output meets the objective – it is an array of all possible subsets of the input array, without repeated subsets or an empty subset.

Limitations:

The program has nested loops, so the time complexity is O(n2). This means that the program does not scale very well, and it would run slowly if this were done for a large array. It also returns an array of arrays, instead of an array of sets, which could arguably be a different format than expected.

**Problem 2**

Objective:

The objective for this program is to concatenate two different dictionaries together. The resulting dictionary will then be sorted by its values. 

Features:

•	Concatenates two distinct dictionaries together
•	Sorts the resulting dictionary by its values
•	Returns a series of tuples that are sorted by their first element

Steps:

1.	Create two distinct dictionaries and concatenate them
 ![image](https://user-images.githubusercontent.com/46935624/76379489-3524e300-631e-11ea-908d-d7deb5a46506.png)
2.	Initialize a list to contain the output
3.	Loop through the items in the combined dictionary.  For each item, create a tuple with its values reversed (value, key), and append it to the output array.
 ![image](https://user-images.githubusercontent.com/46935624/76379531-538ade80-631e-11ea-8936-da2436e53c72.png)
4.	Sort the output list, and print the key and value from each tuple.
 ![image](https://user-images.githubusercontent.com/46935624/76379574-6ac9cc00-631e-11ea-85bc-371fbfb96ae2.png)
Output:
 ![image](https://user-images.githubusercontent.com/46935624/76379606-8208b980-631e-11ea-9917-ef6109485fea.png)

Results:

The program meets its objective, and successfully merges two dictionaries and sorts each entry of the resulting dictionary by value.

Limitations:

Since it is a very simple program, it does not have any obvious limitations besides being a very simple program.

**Problem 3**

Objective:

Create an airline booking reservation system using the concepts of class, overriding methods, and inheritance. 

Features:

•	A Flight class for keeping track of a flight’s number, start and end time, start and end location, and the passengers, flight attendants, and pilots assigned to the flight.
•	A Person class that keeps track of basic information for all people involved in the flight.
•	A Passenger class that inherits from the Person class and adds information about a passenger’s ID and seat number
•	An Employee class that inherits from the Person class and adds information about the employee’s ID and hourly pay.
•	A FlightAttendant class that inherits from the Employee class and overrides the Employee class’s  hourlyPay method to account for cleaning the plane before and after the flight.
•	A Pilot class that inherits from the Employee class and adds a variable for the pilot’s license number.
•	A demonstration of how all of the classes work together

Steps:

1.	The Flight class is defined with variables for flight number, flight start and end times, flight date, starting location and destination, and arrays for the pilots, flight attendants, and passengers on the flight. It also has functions for adding pilots, flight attendants, and passengers to their respective arrays.
 ![image](https://user-images.githubusercontent.com/46935624/76379648-a8c6f000-631e-11ea-81ac-3eee6f73fec9.png)
2.	The Person class has variables for first name, last name, and the flights that the person is associated with. It also has a function for adding a flight to associate with the person.
 ![image](https://user-images.githubusercontent.com/46935624/76379685-c300ce00-631e-11ea-8e13-773e13db5ebd.png)
3.	The Passenger class inherits from the Person class. It contains the variables from the parent class, along with a passenger ID and a seat number.
 ![image](https://user-images.githubusercontent.com/46935624/76379705-dc097f00-631e-11ea-8a40-595ee57560f0.png)
4.	The Employee class inherits from the Person class. It contains the variables from the parent class, along with an employee ID and the employee’s hourly pay. It also adds a function called flightPay(), which calculates the amount that the employee would make for a particular flight.
 ![image](https://user-images.githubusercontent.com/46935624/76379741-f8a5b700-631e-11ea-96e0-9efee31c0303.png)

5.	The FlightAttendant class inherits from the Employee class. It contains the variables from the parent class, and adds an override of the flightPay() function. This function adds 2 hours to the flight duration to account for cleaning before or after the flight.
 ![image](https://user-images.githubusercontent.com/46935624/76379785-16731c00-631f-11ea-9e4b-eb9b5cd2f88e.png)
6.	The Pilot class inherits from the Employee class. It contains the variables from the parent class, and adds a variable for the pilot’s license number. 
 ![image](https://user-images.githubusercontent.com/46935624/76379820-30146380-631f-11ea-91ef-d0b638158656.png)
7.	In this part, two Flight objects (flight1 and flight2) are initialized. Two Pilot objects (pilot1 and pilot2) are also initialized. 
8.	Flight1 is added to pilot1’s flight array via the addFlight() function. Pilot1 is also added to flight1’s pilot array by the addPilot function.
9.	In a similar manner as step 8, flight2 is added to pilot2’s flight array, and pilot2 is added to flight2’s pilot array.
10.	The pay for pilot1 for his flight is calculated using the addFlight() function. This value is printed to the screen.
 ![image](https://user-images.githubusercontent.com/46935624/76379865-4de1c880-631f-11ea-982c-3cb8295dbfa5.png)
Output (steps 7-10):
 ![image](https://user-images.githubusercontent.com/46935624/76379915-694cd380-631f-11ea-9e29-b90f8e65d598.png)
11.	A Flight Attendant object is initialized.
12.	Flight2 is added to flightAttendant’s flight list by the addFlight() function.
13.	FlightAttendant is added to flight2’s flight attendant list by the addFlightAttendant() function.
14.	The pay for pilot1 for his flight is calculated using the addFlight() function. This value is printed to the screen.
 ![image](https://user-images.githubusercontent.com/46935624/76379952-841f4800-631f-11ea-9cca-bdfdbc4d679c.png)

Output (Steps 11-14):
 ![image](https://user-images.githubusercontent.com/46935624/76379993-98fbdb80-631f-11ea-9f0a-80a990ace190.png)
15.	Two Passenger objects are initialized (pass1 and pass2)
16.	Both passengers are added to flight2’s passenger array by the addPassenger() function, and flight2 is added to each passenger’s flight array using the addFlight() function.
![image](https://user-images.githubusercontent.com/46935624/76380077-de200d80-631f-11ea-8c13-dc9e8e441c61.png)
17.	Flight2’s pilot and flight attendant arrays are printed, and each passenger’s first and last name is also printed.
  ![image](https://user-images.githubusercontent.com/46935624/76380019-b03ac900-631f-11ea-9aa7-3430a7acb471.png)

Output (Steps 15-17):
 ![image](https://user-images.githubusercontent.com/46935624/76380108-f7c15500-631f-11ea-8624-a04de80681c4.png)

Results:

This program successfully demonstrates the use of classes, inheritance, and overriding methods. It also succeeds at being a simplified simulation of a airline scheduling and booking system.

Limitations:

The arrays to track the pilots, flight attendants, and passengers in the Flight class and the array to track the person’s flights in the Person class could probably be handled more efficiently in a data structure outside of the classes. There are also many more variables that go into scheduling flights besides what is included here, such as gate number, plane, and baggage details. The salary calculations are also very simplified.

**Problem 4**

Objective:

The name and description of the current course (CS 5590 – Special Topics) will be scraped from the graduate computer science course offerings page on the official UMKC website.

Features:

•	The text from the UMKC graduate computer science course offerings page is read and then parsed using BeautifulSoup.
•	The block containing the target course is found, and the course title and description of the course are printed.

Steps:

1.	Get the HTML text from the target webpage using requests, and parse the text using BeautifulSoup.
 ![image](https://user-images.githubusercontent.com/46935624/76380168-1889aa80-6320-11ea-9a5c-9faba23d8b00.png)

2.	All HTML components of the text that are labelled ‘p’ are looped through
3.	If one of these components has a class attribute called “courseblocktitle”, then the course’s title is checked to see if it is the target title.
4.	If it is the target title, then the course name is printed. The course is also marked as found by the correctCourse variable.
5.	After the correct course has been found, the course’s “courseblockdesc” class element should follow immediately after. This course description is printed, then the loop breaks and the program ends.
 ![image](https://user-images.githubusercontent.com/46935624/76380208-30612e80-6320-11ea-9995-6dc820fafed2.png)
Output:
 ![image](https://user-images.githubusercontent.com/46935624/76380250-4a027600-6320-11ea-869d-910c62cbc20e.png)

Results:

The program meets its objectives in returning the course number, title, and description of the current course from the UMKC graduate CS webpage using Beautiful Soup. Even though the process is a bit shaky, it does what it is supposed to do.

Limitations:
The code is not very intuitive, and it cannot be generalized to any other webpage, or even any oth
er part of this particular webpage.

**Problem 5**

Objective:

A data set will be analyzed using the Naïve Bayes, SVM, and KNN algorithms. Prior to this, the data will be cleaned up using exploratory data analysis techniques.

Features:

•	The data is read from a spreadsheet, and the null values are handled.
•	A quick histogram of the target is plotted.
•	Numeric values are assigned to all non-numeric entries.
•	The five least correlated values are dropped from the data set.
•	A train test split is generated for the data set.
•	A Naïve Bayes algorithm is performed on the data and evaluated.
•	An SVM algorithm is performed on the data and evaluated.
•	A KNN algorithm is performed on the data and evaluated.

Steps:

1.	The data is read in from a csv file by pandas. 
2.	The null values are dropped.
3.	A quick histogram of the target data is plotted.
 ![image](https://user-images.githubusercontent.com/46935624/76380297-6acacb80-6320-11ea-9198-d7d1e71b9d7e.png)

Output (Steps 1-3):
 ![image](https://user-images.githubusercontent.com/46935624/76380341-86ce6d00-6320-11ea-9322-ee409dff5359.png)
4.	Each non-numeric data column is converted into numeric values using a map.
 ![image](https://user-images.githubusercontent.com/46935624/76380394-a796c280-6320-11ea-9bc9-b04e95e130da.png)
![image](https://user-images.githubusercontent.com/46935624/76380438-bed5b000-6320-11ea-994b-f3edf0f71f4f.png)
 
5.	The correlations of each data column with the target were found.
6.	The 5 highest and the 5 lowest correlated columns were found and printed to the screen (the highest correlated is the target with the target).
7.	The 5 lowest correlated columns were dropped from the dataset.
 ![image](https://user-images.githubusercontent.com/46935624/76380468-d44ada00-6320-11ea-88ac-263684b60d55.png)
Output (Steps 5-7):
 ![image](https://user-images.githubusercontent.com/46935624/76380503-f3496c00-6320-11ea-8e6d-5ec7d899a8d4.png)

8.	A train test split was created from the data sets – the columns not including the target column were split into X_train and X_test, and the target column was split into y_train and y_test.
 ![image](https://user-images.githubusercontent.com/46935624/76380539-0eb47700-6321-11ea-8804-695a64240874.png)
9.	The Naïve Bayes algorithm was carried out on the data set, and its score was printed to the screen.
 ![image](https://user-images.githubusercontent.com/46935624/76380583-2a1f8200-6321-11ea-90f4-eec09a37b32c.png)

Output (Step 9):
 ![image](https://user-images.githubusercontent.com/46935624/76380617-3efc1580-6321-11ea-8c15-3a9f09684807.png)
10.	The SVM algorithm was carried out on the data set, and its score was printed to the screen.
 ![image](https://user-images.githubusercontent.com/46935624/76380651-59ce8a00-6321-11ea-89e8-94d28e08f360.png)
Output (Step 10):
 ![image](https://user-images.githubusercontent.com/46935624/76380683-72d73b00-6321-11ea-8fe1-a292d577075a.png)
11.	The KNN algorithm was carried out on the data set, and its score was printed to the screen (theoretically).
 ![image](https://user-images.githubusercontent.com/46935624/76380724-8a162880-6321-11ea-9403-84852722e1cf.png)
Output (Step 11):
 ![image](https://user-images.githubusercontent.com/46935624/76380761-a3b77000-6321-11ea-89e8-cfafe8276be5.png)

Results:
Almost all of the objectives were met except for a successful KNN test. The NB test
 preformed slightly better than the SVM test. Obviously, the KNN test gave an error that could not be resolved in the time before submission of the results.

Limitations:

As mentioned before, the KNN test gave an error that couldn’t be resolved in time. This is a serious limitation, and this program does not meet all of its objectives. 

**Problem 6**

Objective:

The K-means test is performed on a dataset, and the number of clusters used for this test is found using the elbow method.  EDA is performed to clean up the data. The result is evaluated by its silhouette score.

Features:

•	The data is read from a csv file, and the null values are dealt with. Non-numeric data is transformed into numeric data.
•	The elbow method is applied to the data to determine the optimum number of clusters to use for the K-means test.
•	The K-means test is run on the data and evaluated using a silhouette score.
•	A PCA test is run on the data, and this is also evaluated using a silhouette score.

Steps:
1.	The data is imported from a csv file and the null values are dropped.
 ![image](https://user-images.githubusercontent.com/46935624/76380793-c184d500-6321-11ea-93ae-a8a2f91324a2.png)

2.	The non-numeric values in the dataset were assigned to numeric values.
 ![image](https://user-images.githubusercontent.com/46935624/76380821-da8d8600-6321-11ea-8be4-c34d530ca61f.png)
 ![image](https://user-images.githubusercontent.com/46935624/76380855-eda05600-6321-11ea-8ff8-1070ae33fad6.png)
 ![image](https://user-images.githubusercontent.com/46935624/76380885-0577da00-6322-11ea-8f3f-e7f7825f72a9.png)
3.	The xdata set is created from all columns in the data set minus the target column.
4.	The elbow method is run and plotted on the xdata. 
 ![image](https://user-images.githubusercontent.com/46935624/76380926-1c1e3100-6322-11ea-8023-1c0b735284d4.png)
Output (Step 4):
 ![image](https://user-images.githubusercontent.com/46935624/76380953-3526e200-6322-11ea-8abd-42fcbdd44dbc.png)
5.	The K-means test is run on the data, using the optimal value of 5 clusters obtained from the elbow method. The silhouette score for this is printed (shown later).
 ![image](https://user-images.githubusercontent.com/46935624/76380986-4e2f9300-6322-11ea-9fe3-3bb81e495c95.png)
6.	The correlation between the G2 and G3 columns were plotted in a scatter plot.
Output (Step 6):
 ![image](https://user-images.githubusercontent.com/46935624/76381029-64d5ea00-6322-11ea-8f1a-d618b2ea2391.png)
7.	The data was scaled so that a PCA test could be run.
8.	After the PCA test, K-means was done again, and a new silhouette test was done on the resulting K-means data.
 ![image](https://user-images.githubusercontent.com/46935624/76381069-7dde9b00-6322-11ea-9cd0-1db1656ce4f9.png)
Output (final):
 ![image](https://user-images.githubusercontent.com/46935624/76381091-8f27a780-6322-11ea-9e87-817b60889d17.png)

Results:

The variable with the highest correlation to the target (G3) was G2, which was plotted. The PCA test increased the silhouette score by quite a bit. Overall, the objectives of this problem were met.

Limitations:

The least correlated values were not thrown out in this program because doing so actually significantly decreased the silhouette score. The reason for this is unknown, but the portion of the code that did this was removed to optimize the silhouette score.

**Problem 7**

Objective:

Data will be read from a provided text file, and the data will be tokenized into words. Each word will then be lemmatized. The trigrams of each of these words will then be found, and the 10 most common trigrams in the file will be found. Each sentence in the original text file that contains one of these top 10 trigrams will be concatenated together and then printed to the screen.

Features:

•	The text file is read into the program and tokenized into words.
•	Each word token is lemmatized. 
•	Trigrams are found and added to a dictionary, which keeps track of how many times each appears in the text.
•	The ten most common trigrams in the text are found and compared to the sentences in the original text.
•	Each sentence containing one of the ten most common trigrams is printed to the screen.

Steps:

1.	The given text file is opened and read into the program.
2.	A version of the text with the punctuation stripped out is also made.
3.	The text without punctuation is tokenized into words.
 ![image](https://user-images.githubusercontent.com/46935624/76381154-abc3df80-6322-11ea-92f2-015cc6c43edf.png)
4.	Each tokenized word is lemmatized and appended to an array.
5.	The lemmatized word array is made into trigrams.
 ![image](https://user-images.githubusercontent.com/46935624/76381187-be3e1900-6322-11ea-8f7d-c21211777842.png)
6.	A dictionary is initialized.
7.	For each trigram, the trigram is either added to the dictionary if it isn’t there already, or its count is incremented.
8.	Each item in the dictionary is made into (value, key) tuples, similar to in problem 2.
 ![image](https://user-images.githubusercontent.com/46935624/76381233-db72e780-6322-11ea-9d3c-8074e07edffe.png)
9.	A list of the 10 most common trigrams is made from the tuple list.
10.	Each top 10 trigram is converted into a string.
 ![image](https://user-images.githubusercontent.com/46935624/76381268-f3e30200-6322-11ea-9d5d-b34022817f4c.png)

11.	The original text (with punctuation) is tokenized into sentences.
12.	For each of the tokenized sentences, the list of trigram strings is iterated through, and the sentence is added to the output string if it contains one of these trigram strings.
13.	The output sentence is printed.
 ![image](https://user-images.githubusercontent.com/46935624/76381306-08bf9580-6323-11ea-85ad-ef9833b687fd.png)
Output: 
 ![image](https://user-images.githubusercontent.com/46935624/76381318-19700b80-6323-11ea-8d6d-a0e15ac0470c.png)

Results:

The lemmatizer didn’t seem to work very well – I noticed some words that lost an ‘s’ at the end, but that’s about it. Besides that, everything seemed to meet the objective.

Limitations:
As mentioned before, the lemmatizer didn’t seem to 
work to its full extent. Also, having separate text files with and without punctuation seemed to lead to a couple of the sentences in the output being chopped off.

**Problem 8**

Objective:

Multiple regression will be run on a data set and evaluated by RSME and R2. EDA will also be applied, and the data will be evaluated again by the same means.

Features:

•	The data is read from a csv file, and the null values are dealt with. Non-numeric data is transformed into numeric data.
•	A train test split is made from the data, and a multiple regression is run.
•	Preliminary RMSE and R2 values are found.
•	The 5 least correlated features are removed, and RMSE and R2 values are found for the new data set.

Steps:

1.	The data is imported from a csv file and the null values are dropped.
 ![image](https://user-images.githubusercontent.com/46935624/76381338-360c4380-6323-11ea-82cd-b1974b64dc37.png)
2.	The non-numeric values in the dataset were assigned to numeric values.
 ![image](https://user-images.githubusercontent.com/46935624/76381356-4cb29a80-6323-11ea-90e8-d3670a4c7052.png)
 ![image](https://user-images.githubusercontent.com/46935624/76381399-62c05b00-6323-11ea-8e59-40f558758a55.png)
 ![image](https://user-images.githubusercontent.com/46935624/76381424-74a1fe00-6323-11ea-9932-59725a2eda80.png)
3.	A train test split is done on the data.
4.	A linear regression is done on the training data from the previous step.
 ![image](https://user-images.githubusercontent.com/46935624/76381461-8e434580-6323-11ea-94a5-9422bcf37411.png)
5.	An RMSE test is run on the linear regression model.
6.	An R2 test is run on the linear regression model.
 ![image](https://user-images.githubusercontent.com/46935624/76381505-a6b36000-6323-11ea-9d70-540c65a4b34b.png)

7.	The five least and most correlated values to the target are found.
8.	The five least correlated values are dropped from the data set.
 ![image](https://user-images.githubusercontent.com/46935624/76381549-c34f9800-6323-11ea-810b-10856ee847cc.png)
9.	A new train test split is made from the data without the least correlated values.
10.	A linear regression model is made using the new train test split.
11.	The new RMSE and R2 tests are run, and values are printed to the screen.
 ![image](https://user-images.githubusercontent.com/46935624/76381588-d7939500-6323-11ea-89fe-f3e85e7ac556.png)
Output:
 ![image](https://user-images.githubusercontent.com/46935624/76381629-ebd79200-6323-11ea-9580-1ed1a8ff81a7.png)

Results:

The RMSE value did not increase after the least correlated values were removed, but the R2 value increased slightly. The objectives were met, for the most part.

Limitations:

The results seem a little strange, because one would expect both values to go up after less relevant data is removed from the data set. Something may have gone wrong.

References:

Student Performance Data Set. UCI Machine Learning Repository. http://archive.ics.uci.edu/ml/datasets/Student+Performance#

Adult Data Set. UCK Machine Learning Repository. http://archive.ics.uci.edu/ml/datasets/Adult

NLP Input. UMKC. https://umkc.app.box.com/s/7by0f4540cdbdp3pm60h5fxxffefsvrw
