
### Function

here is a function that we wrote.

```python
def parallel(R1, R2, R3):
  '''
  params:

  return: equivalent resistance for parallel resistors
  '''
  Rinv = 1/R1 + 1/R2 + 1/R3
  # take the inverse to get Rtotal
  Rtotal = 1/Rinv

  return Rtotal
```