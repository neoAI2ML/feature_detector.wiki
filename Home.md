# Feature Detection

This is a project using statistical model to detect the disjoint features from a given text input. The project includes a process of machine learning and a process of feature detection.


## Machine Learning Process

The machine learning process will collect the **effective keys** from the training data which has **statistical impact** on the feature detection. It will use the following data structure.

    {
      int keyHashcode;
      String key;
      int sizeInWords;
      int sequence;
      Map<String, int> featureCount;
    }

* key - a word or a list of consecutive words. 
* keyHashcode - the hash code of the key.
* sizeInWords - the number of words in the key.
* sequence - the sequence number of the last training sample which updates the key data.
* featureCount - the number of times that the key appears in the training sample for each feature.

There is a global data structure for training data.

    {
      int currentSequence;
      int currentSampleCount;
      Map<String, int> currentFeatureCount;
    }

* currentSequence - the sequence number of the current training sample.
* currentSampleCount - the current training sample count.
* currentFeatureCount - the current training sample count for each feature.

The machine learning process has four global constants, **valid sample sequence range**, **rare limit**, **knowledge limit** and **minimum statistical impact**. 

A key is in the **valid sample sequence range** if the difference between its sequence and the currentSequence is less than the valid sample sequence range. 

A key is called **rare** if it is out of the valid sample sequence range and the sum of its featureCount is less than the rare limit.

The **knowledge limit** is the learning limit of the machine learning process. The process can not remember a key if the difference between the key's sequence and the currentSequence with a proper adjustment is greater than the knowledge limit.

A key has no **statistical impacts** on features if its present does not contribute in the process of feature detection.

The functions of the machine learning process is to collect all feature related statistics about the keys, and remove the **rare** keys, the keys without **statistical impacts** on features and the keys out of the **knowledge limit**.

## Feature Detection Process

The feature detection process first creates a collection of keys as same as what the machine learning process does when it receives a feature detection request. Then the process evaluates the request based on the **keys'** size and statistical data collected during the training session.

The non-existed keys will be evaluated as it does not have **statistical impacts** on the feature detection.

## Storage For Knowledge

The project uses the Elasticsearch 6.0 to store the training result or knowledge. The data structure of the feature detection in the Elasticsearch index:

    {
      "global": {
        "mappings": {
          "GLOBAL": {
            "properties": {
             "UPDATE_SEQ": {
                "type": "integer"
              },
              "FEATURE_1": {
                "type": "integer"
              },
              "FEATURE_2": {
                "type": "integer"
              },
              ...
              ...
              ...
              "FEATURE_N": {
                "type": "integer"
              }
            }
          }
        }
      },
      "keys": {
        "mappings": {
          "KEYS": {
            "properties": {
              "KEY": {
                "type": "text"
              },
              "KEY_HASHCODE": {
                "type": "integer"
              },
              "KEY_SIZE": {
                "type": "integer"
              },
              "UPDATE_SEQ": {
                "type": "integer"
              },
              "FEATURE_1": {
                "type": "integer"
              },
              "FEATURE_2": {
                "type": "integer"
              },
              ...
              ...
              ...
              "FEATURE_N": {
                "type": "integer"
              }
            }
          }
        }
      }
    }

## Questions

There are some questions raised in the phase one of this feature detector project.

* How to handle the multiple features in the training sample which could overlap each other? This means that one training data could include multiple features.

* What is the relationship between the features and training sample?

* How is the context of a feature which is implicitly included in the context of training sample?

* In terms of machine learning, where is the hypothesis representation of the features?

* In terms of machine learning, what is the function approximation algorithm?