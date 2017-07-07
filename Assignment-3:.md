# Lab 3:

## TASK 1: Generate the output (changes or transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.

### Input:

Doc#1: The dog saw John in the park

Doc#2: The little bear saw the fine fat trout in the rocky brook.

Doc#3: The dog started chasing John.

Doc#4: The little bear caught a fish in the rocky brook.

## Tasks

### a.Find out the top TF-IDF words for the above input.

(park.,0.9162907318741551) (fine,0.9162907318741551) (started,0.9162907318741551) (John.,0.9162907318741551) (fat,0.9162907318741551) (caught,0.9162907318741551) (chasing,0.9162907318741551) (fish,0.9162907318741551) (a,0.9162907318741551) (trout,0.9162907318741551) (John,0.9162907318741551) (rocky,0.5108256237659907) (little,0.5108256237659907) (saw,0.5108256237659907) (brook.,0.5108256237659907) (bear,0.5108256237659907) (dog,0.5108256237659907) (in,0.22314355131420976) (the,0.22314355131420976) (The,0.0)

### b.Find out the top TF-IDF words for the lemmatized input

(fine,0.9162907318741551) (park,0.9162907318741551) (fat,0.9162907318741551) (catch,0.9162907318741551) (fish,0.9162907318741551) (chase,0.9162907318741551) (start,0.9162907318741551) (a,0.9162907318741551) (trout,0.9162907318741551) (see,0.5108256237659907) (rocky,0.5108256237659907) (little,0.5108256237659907) (brook,0.5108256237659907) (John,0.5108256237659907) (bear,0.5108256237659907) (dog,0.5108256237659907) (in,0.22314355131420976) (the,0.0) (.,0.0)

### c.Find out the top TF-IDF words for the n-gram based input.

(fat,2.512305623976115) (a,2.512305623976115) (fish,2.512305623976115) (John,2.512305623976115) (John.,2.512305623976115) (chasing,2.512305623976115) (caught,2.512305623976115) (started,2.512305623976115) (park,2.512305623976115) (trout,2.512305623976115) (fine,2.512305623976115) (brook.,2.224623551524334) (saw,2.0014800002101243) (dog,2.0014800002101243) (bear,2.0014800002101243) (little,2.0014800002101243) (rocky,2.0014800002101243) (in,1.6650077635889111) (The,1.5314763709643886) (the,1.413693335308005)

### Map Reduce Diagrams

![](https://github.com/Chaitanyaperavali/kdm/blob/master/Assignments/Assignment3/documentation/mapreduce1.jpeg)


![](https://github.com/Chaitanyaperavali/kdm/blob/master/Assignments/Assignment3/documentation/mapreduce2.jpeg)

### W2V mapreduce


![](https://github.com/Chaitanyaperavali/kdm/blob/master/Assignments/Assignment3/documentation/mapreduce3.jpeg)

## TASK 2: Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words

Step 1: Generating the TF-IDF , TF-IDF Lemma and N-gram output to be given as input for word2vec Step 2: Word to vector

![](https://github.com/kalyankilaru/CS5560-kalyan-LabSubmission/raw/master/Lab3/Documentation/pc1.JPG)

![](https://github.com/Chaitanyaperavali/kdm/blob/master/Assignments/Assignment3/documentation/pc2.jpeg)

![](https://github.com/Chaitanyaperavali/kdm/blob/master/Assignments/Assignment3/documentation/pic3.jpeg)

![](https://github.com/Chaitanyaperavali/kdm/blob/master/Assignments/Assignment3/documentation/pc5.jpeg)

![](https://github.com/Chaitanyaperavali/kdm/blob/master/Assignments/Assignment3/documentation/pc6.jpeg)


## TASK 3: Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 2. Question Answering system should be able to enrich the questionsand answers based TF-IDF, W2V and N-Gram approaches. Use the diagram to guide you.

### Process:

Here for the question answer system, we are making use of the extracted output from spark TF-TDF, N-gram approach. TF-IDF Use: TF is used to generate the term frquency words in the text. This information can be used for answering the general questions. TF-IDF can also be used for Topic Discovery.

