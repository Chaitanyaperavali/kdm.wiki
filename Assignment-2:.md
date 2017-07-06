LAB 2

TASK 1: Generate the output manually when the following Spark tasks are applied on the input text. Show your output in details.

Input: The dog saw John in the park.

The little bear saw the fine fat trout in the rocky brook.

Map/FlatMap:



Map: [ ['The','dog','saw','John','in','the','park'],['The','little','bear','saw','the','fine','fat','trout','in','the','rocky','brook'] ]

FlatMap: ['The','dog','saw','John','in','the','park','The','little','bear','saw','the','fine','fat','trout','in','the','rocky','brook']

MapReduce:



WordCount:



TASK 2: Write a simple spark program to read a dataset and group each word by the starting letter of its lemmatized word.

Code:

a) Write a function F in Java using CoreNLP to extract Lemmatized Words



b) Call the function F from a SparkTransformation function



TASK 3: Create a simple question answering system as an extension of the dataset.

Reading data from text file DataSet.

Transactions and Actions are the next thing to do.

Transactions :

Union :	Return a new dataset that contains the union of the elements in the source dataset and the argument.

Intersection : Return a new RDD that contains the intersection of elements in the source dataset and the argument.

Distinct : Return a new dataset that contains the distinct elements of the source dataset.

Actions :

saveAsTextFile : Write the elements of the dataset as a text file (or set of text files) in a given directory in the local filesystem, HDFS or any other Hadoop-supported file system. Spark will call toString on each element to convert it to a line of text in the file.

count: Return the number of elements in the dataset.







Questions:







Process Diagram:

Draw a process diagram for spark methods used (similar to the word count diagram) to guide you through the coding process. Include your diagram in your report.

