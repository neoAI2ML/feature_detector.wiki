This is a project using statistical model to detect the independent features from a given text input. The project includes a process of machine learning and a process of feature detection.

The machine learning process will collect the effective keys from the training data which has statistical impact on the feature detection. It will use the following data structure.

    {
      int keyHashcode;
      String key;
      int sizeInWords;
      int sequence;
      Map<String, int> featureCount;
    }

* key - a word or a list of consecutive words. 
* keyHashcode - the hash code of the key. The sizeInWords.
* sizeInWords - the number of words in the key.
* sequence - the sequence number of the last training sample which updates the key data.
* featureCount - the number of times that the key appears in the training data related to the feature.
