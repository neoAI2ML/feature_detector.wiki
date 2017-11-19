Welcome to the feature_detector wiki!

This is a project using statistical model to detect the independent features from a given text input. The project includes a process of machine learning and a process of feature detection.

The machine learning process will collect the effective keys from the training data which has statistical impact on the feature detection. It will use the following data structure.
{
int keyHashcode;
String key;
Map<String, int> featureCount;
} 
