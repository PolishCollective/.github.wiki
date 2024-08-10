Python Writing Style Guideline

1. Follow PEP 8
You can write in any style you like, but autoformat it to PEP 8 before
submitting.
2. Use single responsibility principle

Not this:   
```py
def train_and_test(train_set, test_set):
    # code for training on train set
    # code for testing on test_set
```
But this
```py
def train(train_set):
    # code for training on train set

def test(test_set):
    # code for testing on test_set  
```

